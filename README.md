# PotholePulse: Smart Road Defect Detection and GPS Tracking

PotholePulse is a low-cost, portable IoT prototype that monitors road-surface vibrations, flags **suspected road irregularities**, records their GPS coordinates, and uploads event data to ThingSpeak.

> **Important:** The current prototype uses a vibration threshold. It cannot reliably distinguish a pothole from a speed breaker, rough road, or other strong vibration. Treat detections as reports for inspection, not confirmed defects.

## Features

- ESP32-based sensor processing and Wi-Fi communication
- MPU6050 accelerometer/gyroscope for road-vibration measurements
- NEO-6M GPS for latitude and longitude
- ThingSpeak upload of vibration magnitude and location
- Portable battery-powered design

## System architecture

```text
MPU6050 ── I²C ──┐
                 │
NEO-6M GPS ─ UART ├── ESP32 ── Wi-Fi ── ThingSpeak
                 │
Battery + power ─┘
                                      └── Dashboard / map
```

The project report's block diagram and circuit diagram are included in the project documentation. See `docs/`.

## Hardware

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 development board | 1 | Main controller and Wi-Fi |
| MPU6050 | 1 | Acceleration and vibration sensing |
| NEO-6M GPS module | 1 | Latitude/longitude |
| 18650 Li-ion battery | 1 | Portable power |
| Battery holder, wiring, PCB/enclosure | As required | Assembly |
| TP4056 charging/protection module + boost converter | 1 each | Power arrangement shown in the report |

The report estimates a component total of **₹1,200**. Actual prices vary by supplier and the listed total should be checked against the final assembled bill of materials.

## Pin connections

### MPU6050 to ESP32 (I²C)

| MPU6050 | ESP32 |
|---|---|
| SDA | GPIO 21 |
| SCL | GPIO 22 |
| GND | GND |
| VCC | Use the voltage supported by your specific breakout board |

### NEO-6M to ESP32 (UART2)

| NEO-6M | ESP32 |
|---|---|
| TX | GPIO 16 (ESP32 RX2) |
| RX | GPIO 17 (ESP32 TX2) |
| GND | GND |
| VCC | Use the voltage supported by your specific GPS board |

Check your exact module pinout and voltage requirements before powering the circuit. Ensure a common ground.

## Software requirements

- Arduino IDE
- ESP32 board support package
- Adafruit MPU6050 library
- Adafruit Unified Sensor library
- TinyGPSPlus library
- ESP32 Arduino core libraries: `WiFi`, `HTTPClient`, and `Wire`

## Setup

1. Assemble the hardware using the pin tables and verify the power supply before connecting the ESP32.
2. Install the libraries listed above in Arduino IDE.
3. Create a ThingSpeak channel with three fields:
   - Field 1: Vibration magnitude
   - Field 2: Latitude
   - Field 3: Longitude
4. Copy `firmware/PotholePulse_ESP32/config.example.h` to `firmware/PotholePulse_ESP32/config.h`.
5. Enter your Wi-Fi name, Wi-Fi password, and ThingSpeak **Write API Key** in `config.h`.
6. Open `PotholePulse_ESP32.ino`, select the correct ESP32 board and port, then upload.
7. Open Serial Monitor at **115200 baud** and check sensor initialization, GPS validity, and upload messages.
8. Calibrate `VIBRATION_THRESHOLD` for your vehicle, sensor mounting position, and test conditions before field use.

**Never commit `config.h` or real API keys/passwords to GitHub.** The repository ignores this file by default.

## ThingSpeak fields

| Field | Value |
|---|---|
| `field1` | Acceleration magnitude (m/s² as returned by the sensor library) |
| `field2` | Latitude |
| `field3` | Longitude |

The firmware uses a 15-second upload interval. Confirm your ThingSpeak account/channel limits before changing it.

## Repository structure

```text
PotholePulse/
├── README.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── firmware/
│   └── PotholePulse_ESP32/
│       ├── PotholePulse_ESP32.ino
│       └── config.example.h
├── hardware/
│   └── README.md
├── docs/
│   ├── SYSTEM_OVERVIEW.md
│   ├── WIRING.md
│   └── TESTING.md
└── data/
    └── sample/
        └── README.md
```

## Limitations

- Threshold-based detection may flag speed breakers and rough surfaces.
- Detection depends on speed, vehicle suspension, sensor orientation, and mounting.
- GPS may be inaccurate or unavailable indoors, under bridges, or in tunnels.
- Wi-Fi is required for cloud uploads.
- The prototype records suspected anomalies; it does not independently classify defect type or severity.

## Future improvements

- Add filtering and calibrated features to reduce false positives.
- Collect labelled road data and evaluate classification models.
- Add camera-based verification and severity estimation.
- Build a map-focused web/mobile dashboard.
- Support multiple vehicles and historical road-condition analytics.

## Project status

Academic prototype / development project. Hardware validation, threshold calibration, and field testing should be documented before claiming measured accuracy or production readiness.

## Acknowledgement

Prepared from the PotholePulse project report: *Smart Road Defect Detection and GPS Tracking*.
