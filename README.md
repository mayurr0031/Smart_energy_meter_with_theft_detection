# Smart Energy Meter with Theft Detection

An ESP32-based smart energy monitoring system that measures AC voltage and current for two loads, calculates energy and cost, and detects possible power theft. The ESP32 sends readings to a Flask server, while a responsive web dashboard displays real-time data, historical charts, relay states, and theft alerts.

## Features

- Real-time voltage, current, power, energy, and cost monitoring
- Separate measurements and calculations for two loads
- Main supply and two-load relay control
- Theft detection based on the difference between the main current and combined load current
- 15-second confirmation period before the theft alert is activated
- Automatic main-relay shutdown and audible buzzer alert on theft detection
- Web and IR remote relay control
- Persistent energy and price data on the ESP32
- MySQL-backed reading history and configurable electricity price
- Responsive dashboard with Chart.js power, current, voltage, and energy graphs

## Project Structure

```text
Smart-energy-meter/
├── main/
│   ├── main.ino             # ESP32 firmware entry point
│   ├── PinConfig.h          # Relay pin control
│   ├── IRHandler.h          # IR remote relay controls
│   ├── current.h            # ACS712-style current sensing
│   ├── Voltage.h            # ZMPT101B voltage sensing
│   ├── display.h            # 16x2 I2C LCD output
│   ├── WebClient.h          # Wi-Fi, HTTP API, and JSON handling
│   ├── TheftDetector.h      # Theft confirmation and buzzer logic
│   └── EnergyCalculator.h   # Energy, cost, and flash storage
└── Flask_server/
    ├── app.py               # Flask API and MySQL database setup
    ├── static/app.js        # Dashboard API polling and charts
    └── templates/index.html # Web dashboard
```

## System Overview

```text
AC Loads ── Current and voltage sensors ── ESP32 ── Wi-Fi ── Flask API ── MySQL
                                                │                       │
                                         Relays / LCD            Web Dashboard
                                                │
                                         IR Receiver
```

The ESP32 reads sensors every 1.5 seconds, uploads complete readings every 10 seconds, and polls the server for relay and price changes every 1.5 seconds. Energy is also saved to ESP32 flash every minute.

## Hardware

- ESP32 development board
- ZMPT101B AC voltage sensor
- 3 ACS712 or compatible current sensors
- 3 channel relay module (active-low)
- 16x2 I2C LCD, commonly with address `0x27`
- IR receiver module
- IR remote
- Active buzzer
- 5 V supply and appropriate sensor-load isolation

**Warning:** This project handles mains voltage. Build and test only if you understand mains safety. Use galvanic isolation, fuses, protected enclosures, and qualified components. Never measure mains wiring while connected to a USB programmer or computer.

## ESP32 Pin Map

| Function | ESP32 GPIO |
|---|---:|
| Load 1 current sensor | 32 |
| Load 2 current sensor | 33 |
| Main current sensor | 34 |
| AC voltage sensor | 35 |
| Load 1 relay | 26 |
| Load 2 relay | 25 |
| Main relay | 27 |
| IR receiver | 19 |
| Buzzer | 15 |
| LCD I2C SDA | Default ESP32 SDA |
| LCD I2C SCL | Default ESP32 SCL |

## Arduino Dependencies

Install these libraries through **Arduino IDE > Tools > Manage Libraries**:

- `ArduinoJson`
- `IRremote`
- `ZMPT101B`
- `LiquidCrystal I2C`
- `Filters`

The ESP32 core must be installed in Arduino IDE. Select an ESP32 board before uploading.

## Firmware Setup

1. Open `Smart-energy-meter/main/main.ino` in Arduino IDE.
2. Update the Wi-Fi and server settings at the top of the sketch:

   ```cpp
   const char* WIFI_SSID = "YOUR_WIFI_SSID";
   const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
   const char* SERVER_URL = "http://SERVER_IP:5000";
   ```

3. Confirm that the voltage sensor sensitivity and current sensor calibration constants match your hardware.
4. Ensure no load is connected, then upload and run the sketch for sensor calibration.
5. Use Serial Monitor at `115200` baud to verify Wi-Fi, sensor, and relay initialization.

Do not commit real Wi-Fi credentials or server credentials to the repository.

## Server Setup

### Requirements

- Python 3.9 or newer
- MySQL or MariaDB
- Network access between the ESP32 and server

### Install and configure

```bash
cd Smart-energy-meter/Flask_server
python3 -m venv .venv
source .venv/bin/activate
pip install flask flask-cors mysql-connector-python
```

Create or update `DB_CONFIG` in `app.py`:

```python
DB_CONFIG = {
    'host': 'localhost',
    'user': 'YOUR_MYSQL_USER',
    'password': 'YOUR_MYSQL_PASSWORD',
    'database': 'energy_meter',
    'auth_plugin': 'mysql_native_password'
}
```

Create the MySQL user with permission to create and update the `energy_meter` database and run:

```bash
python app.py
```

The server creates the database and required tables automatically on startup.

Open the dashboard at:

```text
http://localhost:5000
```

From another device on the network, open `http://SERVER_IP:5000`.

## Configuration

Update these values to match your network and hardware:

- `WIFI_SSID` and `WIFI_PASSWORD` in `main.ino`
- `SERVER_URL` in `main.ino`
- `API_URL` in `static/app.js`
- `DB_CONFIG` in `app.py`
- `VOLTAGE_CALIBRATION` and current sensor slope/intercept values in `main.ino`
- `THEFT_THRESHOLD` and `DETECTION_DURATION` in `TheftDetector.h`
- LCD I2C address in `Display` if it differs from `0x27`

The dashboard and firmware must use the same server address and port.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/data` | Upload a complete sensor reading |
| `GET` | `/api/latest` | Retrieve the latest reading |
| `GET` | `/api/history` | Query readings by hours, days, or date range |
| `GET` | `/api/stats` | Retrieve period statistics |
| `POST` | `/api/relay/control` | Control relays from the dashboard |
| `GET/POST` | `/api/relay/state` | Read or update relay state |
| `POST` | `/api/theft/alert` | Report or clear a theft alert |
| `POST` | `/api/settings/price` | Update the electricity price |

## Running Checklist

1. Start MySQL.
2. Configure and start the Flask server.
3. Confirm the dashboard loads and API requests return data.
4. Configure the ESP32 Wi-Fi and server address.
5. Upload the firmware and connect sensors with the supply disconnected.
6. Calibrate sensors and verify voltage/current readings.
7. Test relay control, energy totals, and theft detection at low voltage or in a safe test setup.
