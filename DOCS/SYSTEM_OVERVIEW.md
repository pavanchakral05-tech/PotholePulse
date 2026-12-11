# System Overview

PotholePulse combines five functional sections:

1. **Power supply:** rechargeable 18650 Li-ion cell, TP4056 charging/protection module, and DC-DC boost converter as shown in the project report.
2. **Sensing:** MPU6050 measures three-axis acceleration and angular velocity; NEO-6M provides GPS coordinates.
3. **Processing:** ESP32 reads the MPU6050 over I²C and GPS over UART, then compares vibration magnitude with a configured threshold.
4. **Communication:** ESP32 Wi-Fi sends event values to ThingSpeak.
5. **Output:** ThingSpeak stores and visualizes vibration magnitude, latitude, and longitude.

Acceleration magnitude used by the report:

`A = sqrt(Ax² + Ay² + Az²)`

A threshold crossing is recorded as a **suspected road irregularity**, not a confirmed pothole.
