# Wiring Notes

## MPU6050 — ESP32

- SDA → GPIO 21
- SCL → GPIO 22
- GND → GND
- VCC → compatible supply for the breakout board

Communication: I²C.

## NEO-6M — ESP32

- GPS TX → GPIO 16 (ESP32 RX2)
- GPS RX → GPIO 17 (ESP32 TX2)
- GND → GND
- VCC → compatible supply for the GPS breakout

Communication: UART2 at 9600 baud in the supplied sketch.

## Power

The report depicts an 18650 cell connected through a TP4056 charging/protection module and a DC-DC boost converter to provide a 5 V supply to the ESP32 development board.

**Safety:** Use a protected cell and a suitable charger/converter. Verify polarity, module ratings, and the ESP32 board's input requirements. Do not connect a raw battery directly to a 5 V pin.
