# ⚡ Smart Energy Meter with Theft Detection

An ESP32-based smart energy meter that measures AC voltage and current for **two loads plus the main supply**, calculates power, energy (kWh) and cost, and **detects electricity theft** by comparing the main-line current with the sum of the metered load currents. Readings are pushed to a Flask + MySQL server and shown on a live web dashboard. Loads can be switched from the dashboard, from an IR remote, or from a manual two-way switch.

---

## Table of Contents

1. [Features](#features)
2. [How theft detection works](#how-theft-detection-works)
3. [System architecture](#system-architecture)
4. [Hardware components](#hardware-components)
5. [Mains power wiring](#mains-power-wiring)
6. [ESP32 pin connections](#esp32-pin-connections)
7. [Firmware flowcharts](#firmware-flowcharts)
8. [Communication flow](#communication-flow)
9. [Repository structure](#repository-structure)
10. [Firmware setup](#firmware-setup)
11. [Server setup](#server-setup)
12. [Calibration](#calibration)
13. [IR remote control](#ir-remote-control)
14. [API reference](#api-reference)
15. [Database schema](#database-schema)
16. [Testing checklist](#testing-checklist)
17. [Known limitations](#known-limitations)
18. [Safety](#safety)

---

## Features

- Real-time **voltage, current, power, energy and cost** monitoring
- Separate metering of **Load 1** and **Load 2**, plus a **main-line current sensor** used for theft detection
- **Theft detection** with a 15-second confirmation window to avoid false alarms
- On confirmed theft: **buzzer alarm**, **main relay cut-off**, and alert pushed to the dashboard
- **Three control paths** for the loads: web dashboard, IR remote, and a manual two-way switch
- **16x2 I2C LCD** showing live currents and voltage
- Energy totals and electricity price **persist in ESP32 flash** (survive power cuts)
- **MySQL history** with 1 hour / 24 hour / 7 day / 30 day charts (Chart.js, with zoom)
- Configurable **price per kWh** from the dashboard

---

## How theft detection works

Three ACS712 current sensors are placed so that the **main sensor sits upstream** of both load sensors:

```
Main current sensor (I_main)  ──►  [ wire section ]  ──►  Load 1 sensor (I1) + Load 2 sensor (I2)
```

Under normal operation, everything that flows through the main sensor also flows through one of the load sensors, so:

```
I_main ≈ I1 + I2
```

If someone taps the line **between** the main sensor and the load sensors, extra current is drawn that is counted by the main sensor but by neither load sensor:

```
difference = I_main − (I1 + I2)  >  0.004 A   for 15 continuous seconds   →   THEFT
```

| Parameter | Value | Where to change |
|---|---|---|
| Difference threshold | `0.004 A` | `THEFT_THRESHOLD` in `TheftDetector.h` |
| Confirmation time | `15 000 ms` | `DETECTION_DURATION` in `TheftDetector.h` |
| Buzzer pattern | 500 ms on / 500 ms off | `TheftDetector::updateBuzzer()` |

When theft is confirmed the ESP32 turns the **main relay OFF**, sounds the buzzer, and reports the alert to the server. The alert is cleared from the dashboard by turning the main relay back ON (or clicking the red alert banner).

---

## System architecture

```mermaid
flowchart LR
    subgraph SENSE["Sensing"]
        V["ZMPT101B<br/>AC voltage"]
        I3["ACS712 #3<br/>main current"]
        I1["ACS712 #1<br/>Load 1 current"]
        I2["ACS712 #2<br/>Load 2 current"]
    end

    subgraph MCU["ESP32 controller"]
        ADC["ADC1 inputs<br/>GPIO 32 / 33 / 34 / 35"]
        CORE["Firmware<br/>sampling, theft logic,<br/>energy and cost, relay control"]
        WIFI["Wi-Fi HTTP client"]
        FLASH[("Flash<br/>kWh and price")]
    end

    subgraph ACT["Actuation"]
        LS["Logic level shifter<br/>3.3 V to 5 V"]
        RLY["3-channel relay module<br/>active-LOW"]
    end

    subgraph HMI["Local interface"]
        IR["TSOP1738<br/>IR receiver"]
        LCD["16x2 I2C LCD"]
        BZ["Piezo buzzer"]
    end

    subgraph SRV["Server and user"]
        API["Flask REST API"]
        DB[("MySQL")]
        WEB["Web dashboard<br/>Chart.js"]
    end

    V --> ADC
    I1 --> ADC
    I2 --> ADC
    I3 --> ADC
    ADC --> CORE
    IR --> CORE
    CORE --> LCD
    CORE --> BZ
    CORE --> LS
    LS --> RLY
    CORE <--> FLASH
    CORE <--> WIFI
    WIFI <-->|"HTTP + JSON"| API
    API <--> DB
    WEB <-->|"REST polling"| API
```

**Why a level shifter?** The ESP32 outputs 3.3 V logic, but the relay module's inputs expect 5 V logic. A logic level shifter sits between the three relay GPIOs and the relay inputs.

---

## Hardware components

| # | Component | Qty | Role |
|---|---|---:|---|
| 1 | ESP32 development board | 1 | Main controller, Wi-Fi |
| 2 | ACS712 5 A current sensor | 3 | 1 × main line, 1 × Load 1, 1 × Load 2 |
| 3 | ZMPT101B AC voltage sensor | 1 | Mains voltage (RMS) |
| 4 | 3-channel relay module (active-LOW) | 1 | CH1 = Load 1, CH2 = Load 2, CH3 = Main supply |
| 5 | Logic level shifter (3.3 V ⇄ 5 V) | 1 | Drives 5 V relay inputs from ESP32 GPIOs |
| 6 | SPDT (two-way) switch | 2 | Manual control of each load, alongside IR/web |
| 7 | TSOP1738 IR receiver + IR remote | 1 | Remote toggle of Load 1 / Load 2 |
| 8 | Piezo buzzer | 1 | Theft alarm |
| 9 | 16x2 LCD with I2C backpack (`0x27`) | 1 | Local readout |
| 10 | 5 V power supply (isolated) | 1 | Powers ESP32, relays and sensors |
| 11 | Fuses, enclosure, terminal blocks | – | Mains safety |

---

## Mains power wiring

### Power path

```mermaid
flowchart LR
    AC["AC mains<br/>Live + Neutral"] --> MR["Main relay CH3<br/>COM to NO"]
    MR --> CT3["ACS712 #3<br/>main current"]
    MR -.->|"parallel tap across L and N"| ZM["ZMPT101B<br/>voltage sensor"]

    CT3 --> R1["Relay CH1<br/>Load 1"]
    CT3 --> R2["Relay CH2<br/>Load 2"]

    R1 -->|"NO and NC"| S1["Two-way switch 1<br/>manual override"]
    R2 -->|"NO and NC"| S2["Two-way switch 2<br/>manual override"]

    S1 --> CT1["ACS712 #1<br/>Load 1 current"]
    S2 --> CT2["ACS712 #2<br/>Load 2 current"]

    CT1 --> L1["Load 1"]
    CT2 --> L2["Load 2"]

    TAP["Illegal tap here is<br/>seen by CT3 only"]:::warn -.-> R1
    TAP -.-> R2

    classDef warn fill:#fde2e2,stroke:#c0392b,color:#7a1f16;
```

Order of the **live** line: `Mains → Main relay → (ZMPT101B tap) → Main ACS712 → Load relay → Two-way switch → Load ACS712 → Load`. The neutral runs straight to the loads and to the ZMPT101B.

### How each load is switched

Each load uses a **staircase-style two-way arrangement**: the relay's **COM** terminal receives the live from the main current sensor, its **NO** and **NC** terminals go to the two traveller terminals of the SPDT switch, and the switch's **common** terminal goes to the load's current sensor.

- Flipping the relay (IR remote or web dashboard) toggles the load.
- Flipping the manual switch also toggles the load.
- Either control can be used at any time, which gives the manual override.

> For the dashboard state to match the real load state, start with the load OFF when the relay is OFF and the switch in its OFF-matching position.

### ACS712 and ZMPT101B electrical notes

- Every ACS712 live conductor passes **through the sensor's screw terminals in series** with the load.
- The ZMPT101B primary is wired **across Live and Neutral** (in parallel), not in series.
- Keep the **ADC pin voltage between 0 V and 3.3 V**. An ACS712 powered from 5 V idles at about 2.5 V and can swing past 3.3 V on a 5 A load, so use a voltage divider (for example 10 kΩ / 20 kΩ) on each ACS712 output and redo the slope/intercept calibration, or power the sensor from 3.3 V if your module supports it.
- Power the ZMPT101B so that its output midpoint stays inside the ADC range, and adjust its trimmer so the waveform does not clip.

---

## ESP32 pin connections

Pin numbers below come directly from `main.ino`, `PinConfig.h`, `IRHandler.h`, `TheftDetector.h` and `display.h`.

### Summary

| Function | ESP32 pin | Direction | Notes |
|---|---|---|---|
| Load 1 current (ACS712 #1) | **GPIO 32** | Analog in | ADC1_CH4 |
| Load 2 current (ACS712 #2) | **GPIO 33** | Analog in | ADC1_CH5 |
| Main current (ACS712 #3) | **GPIO 34** | Analog in | ADC1_CH6, input only |
| AC voltage (ZMPT101B) | **GPIO 35** | Analog in | ADC1_CH7, input only |
| Relay CH1, Load 1 | **GPIO 26** | Digital out | Through level shifter, active-LOW |
| Relay CH2, Load 2 | **GPIO 25** | Digital out | Through level shifter, active-LOW |
| Relay CH3, Main supply | **GPIO 27** | Digital out | Through level shifter, active-LOW |
| IR receiver (TSOP1738) | **GPIO 19** | Digital in | NEC protocol |
| Buzzer | **GPIO 15** | Digital out | HIGH = sound |
| LCD SDA | **GPIO 21** | I2C | Default ESP32 SDA |
| LCD SCL | **GPIO 22** | I2C | Default ESP32 SCL |

All four sensor inputs are on **ADC1** pins, so they keep working while Wi-Fi is active (ADC2 pins do not).

### Per-component wiring

**ACS712 current sensors (×3)**

| ACS712 pin | Sensor #1 (Load 1) | Sensor #2 (Load 2) | Sensor #3 (Main) |
|---|---|---|---|
| VCC | 5 V | 5 V | 5 V |
| GND | GND | GND | GND |
| OUT | GPIO 32 | GPIO 33 | GPIO 34 |
| Screw terminals | In series with Load 1 live | In series with Load 2 live | In series with main live |

**ZMPT101B voltage sensor**

| ZMPT101B pin | Connect to |
|---|---|
| VCC | 3.3 V (or 5 V with output divider) |
| GND | GND |
| OUT | GPIO 35 |
| AC input | Live and Neutral (after the main relay) |

**Logic level shifter and relay module**

| Level shifter | Connect to |
|---|---|
| LV (reference) | ESP32 3.3 V |
| HV (reference) | 5 V |
| GND (LV and HV) | Common GND |
| LV1 → HV1 | GPIO 26 → Relay IN1 (Load 1) |
| LV2 → HV2 | GPIO 25 → Relay IN2 (Load 2) |
| LV3 → HV3 | GPIO 27 → Relay IN3 (Main) |

| Relay module | Connect to |
|---|---|
| VCC | 5 V |
| GND | Common GND |
| IN1 / IN2 / IN3 | Level shifter HV1 / HV2 / HV3 |
| CH1 COM / NO / NC | Live from main sensor / traveller A / traveller B of switch 1 |
| CH2 COM / NO / NC | Live from main sensor / traveller A / traveller B of switch 2 |
| CH3 COM / NO | Mains live in / downstream live (main cut-off) |

The relays are **active-LOW**: a LOW signal energises the coil. At start-up the firmware leaves CH1 and CH2 OFF and CH3 (main) ON.

**TSOP1738 IR receiver**

| TSOP1738 pin | Connect to |
|---|---|
| OUT | GPIO 19 |
| GND | GND |
| VCC | 3.3 V |

**Piezo buzzer**

| Buzzer pin | Connect to |
|---|---|
| + | GPIO 15 |
| − | GND |

The firmware drives the pin with simple HIGH/LOW toggling, so use an active (self-oscillating) buzzer. If your buzzer draws more than about 12 mA, switch it through an NPN transistor and a base resistor instead of connecting it straight to the GPIO. GPIO 15 is a boot-strapping pin and can produce a brief click at reset.

**16x2 I2C LCD**

| LCD backpack pin | Connect to |
|---|---|
| GND | GND |
| VCC | 5 V |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

If your backpack pulls SDA/SCL up to 5 V, run those two lines through spare level-shifter channels so the ESP32 pins never see 5 V.

### Connection diagram

```mermaid
flowchart LR
    subgraph ESP["ESP32"]
        P32["GPIO 32"]
        P33["GPIO 33"]
        P34["GPIO 34"]
        P35["GPIO 35"]
        P26["GPIO 26"]
        P25["GPIO 25"]
        P27["GPIO 27"]
        P19["GPIO 19"]
        P15["GPIO 15"]
        P21["GPIO 21 SDA"]
        P22["GPIO 22 SCL"]
    end

    P32 --- A1["ACS712 #1 OUT<br/>Load 1"]
    P33 --- A2["ACS712 #2 OUT<br/>Load 2"]
    P34 --- A3["ACS712 #3 OUT<br/>Main"]
    P35 --- ZM["ZMPT101B OUT"]

    P26 --- LV1["Shifter LV1"]
    P25 --- LV2["Shifter LV2"]
    P27 --- LV3["Shifter LV3"]
    LV1 --- R1["Relay IN1<br/>Load 1"]
    LV2 --- R2["Relay IN2<br/>Load 2"]
    LV3 --- R3["Relay IN3<br/>Main"]

    P19 --- IR["TSOP1738 OUT"]
    P15 --- BZ["Buzzer +"]
    P21 --- SDA["LCD SDA"]
    P22 --- SCL["LCD SCL"]
```

Remember that **all grounds must be common**: ESP32, sensors, level shifter, relay module, IR receiver, buzzer and LCD.

---

## Firmware flowcharts

### Start-up and main loop

```mermaid
flowchart TD
    A(["Power on"]) --> B["Init serial and ADC pins"]
    B --> C["Calibrate zero offset of each ACS712<br/>1000 samples, no load connected"]
    C --> D["Init voltage sensor, relays, IR, LCD,<br/>theft detector, energy calculator"]
    D --> E["Connect to Wi-Fi<br/>post initial relay state"]
    E --> LOOP

    subgraph LOOP["Main loop (runs forever)"]
        direction TB
        L0["Keep Wi-Fi alive<br/>reconnect every 30 s if lost"] --> L1["Drive buzzer if theft active"]
        L1 --> L2{"IR code<br/>received?"}
        L2 -- Yes --> L2a["Toggle relay 1 or 2<br/>post state to server"]
        L2 -- No --> L3
        L2a --> L3{"1.5 s<br/>elapsed?"}
        L3 -- Yes --> L3a["Sample sensors for 1.5 s<br/>compute V, I, P"]
        L3a --> L3b["Update LCD, Serial and energy"]
        L3b --> L3c{"Theft<br/>confirmed?"}
        L3c -- Yes --> L3d["Main relay OFF<br/>post theft alert"]
        L3c -- No --> L4
        L3d --> L4
        L3 -- No --> L4{"10 s<br/>elapsed?"}
        L4 -- Yes --> L4a["POST complete reading<br/>to /api/data"]
        L4 -- No --> L5
        L4a --> L5{"1.5 s poll<br/>elapsed?"}
        L5 -- Yes --> L5a["GET /api/relay/state<br/>apply relays and price"]
        L5 -- No --> L6
        L5a --> L6{"60 s<br/>elapsed?"}
        L6 -- Yes --> L6a["Save kWh to flash"]
        L6 -- No --> L0
        L6a --> L0
    end
```

### Theft detection logic

```mermaid
flowchart TD
    S["Each measurement cycle:<br/>diff = I_main - (I1 + I2)"] --> Q{"diff greater<br/>than 0.004 A?"}

    Q -- No --> N{"Timer running and<br/>no alarm yet?"}
    N -- Yes --> N1["Cancel timer<br/>false alarm"]
    N -- No --> S
    N1 --> S

    Q -- Yes --> T{"Timer<br/>running?"}
    T -- No --> T1["Start 15 s timer"]
    T1 --> S
    T -- Yes --> D{"15 s<br/>elapsed?"}
    D -- No --> S
    D -- Yes --> C{"Alarm already<br/>active?"}
    C -- Yes --> S
    C -- No --> A["THEFT CONFIRMED<br/>buzzer 2 Hz<br/>main relay OFF<br/>alert sent to server"]
    A --> R["Cleared by turning the main relay<br/>ON from the dashboard"]
    R --> S
```

### Energy and cost calculation

Every measurement cycle the firmware computes, for each load:

```
P (W)        = V_rms × I_rms
ΔE (kWh)     = (P / 1000) × (Δt in hours)
Cost (₹)     = Energy (kWh) × price per kWh
```

Total power, energy and cost are the sum of Load 1 and Load 2. The default price is **₹5.00/kWh** and can be changed from the dashboard. Energy values are written to flash every 60 seconds.

---

## Communication flow

```mermaid
sequenceDiagram
    participant E as ESP32
    participant S as Flask API
    participant DB as MySQL
    participant D as Dashboard

    loop every 10 s
        E->>S: POST /api/data (readings, energy, cost, theft flag)
        S->>DB: INSERT into readings
    end

    loop every 1.5 s
        E->>S: GET /api/relay/state
        S-->>E: relay1, relay2, relay3, price
    end

    Note over E,S: Immediate events
    E->>S: POST /api/relay/state (after an IR toggle)
    E->>S: POST /api/theft/alert (theft set or cleared)

    loop every 2 s
        D->>S: GET /api/latest
        S->>DB: SELECT newest reading
        S-->>D: JSON with relay and theft status
    end

    D->>S: POST /api/relay/control (user switches a relay)
    D->>S: POST /api/settings/price
```

| Data flow | Interval |
|---|---|
| Sensor sampling window and LCD / Serial update | 1.5 s |
| ESP32 → server (full reading) | 10 s |
| ESP32 polls server for relay and price commands | 1.5 s |
| Dashboard refresh (`/api/latest`) | 2 s |
| Dashboard statistics refresh | 60 s |
| Energy saved to ESP32 flash | 60 s |
| Wi-Fi reconnect attempt | 30 s |

---

## Repository structure

```text
Smart-energy-meter/
├── main/
│   ├── main.ino             # Firmware entry point: setup, timing, main loop
│   ├── PinConfig.h          # Relay pins (25/26/27) and active-LOW control
│   ├── IRHandler.h          # IR receiver (GPIO 19) and remote codes
│   ├── current.h            # ACS712 sampling, RMS and calibration
│   ├── Voltage.h            # ZMPT101B wrapper
│   ├── display.h            # 16x2 I2C LCD output
│   ├── WebClient.h          # Wi-Fi, HTTP requests, JSON
│   ├── TheftDetector.h      # Theft confirmation timer and buzzer
│   └── EnergyCalculator.h   # kWh, cost and flash persistence
└── Flask_server/
    ├── app.py               # REST API and MySQL setup
    ├── static/app.js        # Dashboard logic and Chart.js graphs
    └── templates/index.html # Dashboard page
```

---

## Firmware setup

1. Install the **ESP32 board package** in Arduino IDE and select your ESP32 board.
2. Install these libraries from *Tools → Manage Libraries*:
   - `ArduinoJson`
   - `IRremote`
   - `ZMPT101B`
   - `LiquidCrystal I2C`
   - `Filters`
3. Open `Smart-energy-meter/main/main.ino`.
4. Set your network and server details:

   ```cpp
   const char* WIFI_SSID     = "YOUR_WIFI_SSID";
   const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
   const char* SERVER_URL    = "http://SERVER_IP:5000";
   ```

5. Check the calibration constants (see [Calibration](#calibration)).
6. **Disconnect all loads**, then upload. The sketch measures each current sensor's zero offset at start-up.
7. Open the Serial Monitor at **115200 baud** and confirm Wi-Fi, sensor, relay, IR and LCD initialisation.

> Never commit real Wi-Fi credentials to the repository. Keep them in a local file that is listed in `.gitignore`.

---

## Server setup

**Requirements:** Python 3.9+, MySQL or MariaDB, network access between ESP32 and server.

```bash
cd Smart-energy-meter/Flask_server
python3 -m venv .venv
source .venv/bin/activate
pip install flask flask-cors mysql-connector-python
```

Edit `DB_CONFIG` in `app.py`:

```python
DB_CONFIG = {
    'host': 'localhost',
    'user': 'YOUR_MYSQL_USER',
    'password': 'YOUR_MYSQL_PASSWORD',
    'database': 'energy_meter',
    'auth_plugin': 'mysql_native_password'
}
```

Run the server:

```bash
python app.py
```

The `energy_meter` database and its tables are created automatically on first start. Open the dashboard at `http://localhost:5000`, or `http://SERVER_IP:5000` from another device.

### Addresses that must match

| File | Setting |
|---|---|
| `main/main.ino` | `SERVER_URL` |
| `Flask_server/static/app.js` | `API_URL` |
| `Flask_server/app.py` | `DB_CONFIG` |

---

## Calibration

| Item | Where | How |
|---|---|---|
| Current zero offset | Automatic at boot (`calibrate(1000)`) | Make sure **no load** is connected when the ESP32 starts |
| Current slope / intercept | `slope_1..3`, `intercept_1..3` in `main.ino` | Fit a straight line of RMS millivolts (ADC, offset removed) against a reference ammeter reading |
| Current noise floor | `current.h` | Readings below `0.002 A` are forced to 0 |
| Voltage sensitivity | `VOLTAGE_CALIBRATION` in `main.ino` (default `890.0`) | Compare the Serial reading with a multimeter and adjust; also set the ZMPT101B trimmer |
| Electricity price | Dashboard, or `energyCalc.begin(5.0)` default | Stored in flash and in the MySQL `settings` table |

Calibrate each ACS712 separately, because the three sensors do not have identical sensitivity.

---

## IR remote control

The receiver decodes **NEC** codes and toggles a relay on a matching code:

| Action | Code constant | Value |
|---|---|---|
| Toggle Relay 1 (Load 1) | `IR_CODE_RELAY1` | `0xA758FF00` |
| Toggle Relay 2 (Load 2) | `IR_CODE_RELAY2` | `0xBB44FF00` |

To use a different remote, run the **ReceiveDump** or **SimpleReceiver** example from the IRremote library, press the buttons you want, and copy the printed raw codes into `IRHandler.h`. After an IR toggle the new relay state is posted to the server immediately, so the dashboard stays in sync.

---

## API reference

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Serve the dashboard |
| `POST` | `/api/data` | ESP32 uploads a full reading |
| `GET` | `/api/latest` | Latest reading plus relay and theft status |
| `GET` | `/api/history` | Readings by `hours`, `days`, or `start_date` + `end_date` |
| `GET` | `/api/stats` | Aggregates for `period` = `hour`, `day`, `week`, `month` |
| `GET` | `/api/relay/state` | Relay states and price (polled by ESP32) |
| `POST` | `/api/relay/state` | ESP32 reports relay state |
| `POST` | `/api/relay/control` | Dashboard switches relay `1`, `2` or `3` |
| `POST` | `/api/theft/alert` | Set or clear the theft flag |
| `POST` | `/api/settings/price` | Update price per kWh |

Example upload from the ESP32:

```json
{
  "voltage": 231.4, "current1": 0.412, "current2": 0.000, "current3": 0.415,
  "total_current": 0.412, "power1": 95.3, "power2": 0.0, "total_power": 95.3,
  "energy_l1": 0.123, "energy_l2": 0.000, "total_energy": 0.123,
  "cost_l1": 0.62, "cost_l2": 0.0, "total_cost": 0.62,
  "theft_detected": false
}
```

---

## Database schema

**`readings`**

| Column | Type | Meaning |
|---|---|---|
| `id` | INT, PK | Auto-increment |
| `timestamp` | DATETIME | Insert time (indexed) |
| `voltage` | FLOAT | RMS volts |
| `current1`, `current2`, `current3` | FLOAT | Load 1, Load 2, main current (A) |
| `total_current` | FLOAT | Load 1 + Load 2 (A) |
| `power1`, `power2`, `total_power` | FLOAT | Watts |
| `energy_l1`, `energy_l2`, `total_energy` | FLOAT | kWh |
| `cost_l1`, `cost_l2`, `total_cost` | FLOAT | Currency units |
| `theft_detected` | BOOLEAN | Theft flag |
| `relay1_state`, `relay2_state` | BOOLEAN | Relay states at insert time |

**`settings`**

| Column | Type | Meaning |
|---|---|---|
| `id` | INT, PK | Always `1` |
| `price_per_unit` | FLOAT | Price per kWh (default 5.0) |
| `last_updated` | DATETIME | Auto-updated |

---

## Dashboard

The dashboard (`index.html` + `app.js`) shows:

- Real-time voltage, per-load current and power, and total values
- Energy and cost per load, with an editable price per kWh
- Relay switches for Load 1, Load 2 and the main supply
- A red theft banner (click it to turn the main relay back on and clear the alert)
- Period statistics
- Four Chart.js graphs (power, current, voltage, energy) with 1 h / 24 h / 7 d / 30 d ranges and zoom

---

## Testing checklist

1. Start MySQL and the Flask server; open the dashboard.
2. Power the ESP32 with **no load** and confirm the zero-offset calibration finishes.
3. Verify voltage against a multimeter.
4. Connect a known load and verify current and power against a meter.
5. Toggle each relay from the dashboard, the IR remote and the manual switch.
6. Check that LCD, Serial and dashboard values agree.
7. Test theft detection safely: draw a small current from a point between the main sensor and the load sensors (low-voltage test rig recommended) and confirm the 15-second timer, buzzer and main relay cut-off.
8. Reboot the ESP32 and confirm the energy totals are restored.

---

## Known limitations

- **Apparent power only.** Power is computed as `V × I` with no power-factor correction, so reactive loads read high.
- The theft threshold (`0.004 A`) is very small and sits near ADC noise; tune it together with your calibration.
- Sampling blocks for about 1.5 s per cycle, so IR and web commands can take up to a second or two to apply.
- `main.ino` includes `"Current.h"` while the file is named `current.h`; this builds on Windows but fails on case-sensitive systems (Linux, macOS) unless one of them is renamed.
- Server and dashboard addresses are hard-coded and the API has no authentication, so keep it on a trusted network.
- The Flask server runs with `debug=True`, which is for development only.

---

## Safety

⚠️ **This project handles mains voltage, which can kill.**

- Build and test only if you understand mains safety.
- Fit a fuse or MCB on the supply and use a closed, insulated enclosure.
- Keep low-voltage electronics isolated from mains wiring; use properly rated relays, terminals and wire.
- Never connect a USB cable to the ESP32 while the mains side is live and being probed.
- Test first with a low-voltage or current-limited setup.
