# Testing and Calibration Checklist

- [ ] Verify power polarity and regulated output before connecting modules.
- [ ] Confirm ESP32 boots and Serial Monitor runs at 115200 baud.
- [ ] Confirm MPU6050 initialization.
- [ ] Confirm GPS receives a valid fix outdoors.
- [ ] Confirm Wi-Fi connection.
- [ ] Create ThingSpeak fields 1–3 and verify test uploads.
- [ ] Securely mount the MPU6050 in a fixed orientation on the vehicle.
- [ ] Record baseline readings on a smooth road.
- [ ] Record readings on representative bumps, potholes, and speed breakers.
- [ ] Tune the vibration threshold using repeatable tests.
- [ ] Document false positives, missed events, vehicle speed, and mounting position.

Do not publish accuracy percentages unless they come from a documented test dataset and evaluation method.
