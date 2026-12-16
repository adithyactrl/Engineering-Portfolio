# Embedded Systems

This section collects microcontroller, sensing, actuation and signal-visualization work.

## Existing public projects

- [Arduino Ultrasonic Radar Scanner](https://github.com/adithyactrl/Arduino-Ultrasonic-Radar) — HC-SR04 ranging, servo sweep, indicators, buzzer/LCD documentation and a browser visualization.
- [Arduino Smart Dustbin](https://github.com/adithyactrl/SmartWaste-Prototype) — ultrasonic-triggered servo lid automation.
- [Arduino IR Linear Rover](https://github.com/adithyactrl/Arduino-IR-Linear-Rover) — IR remote commands, continuous-rotation servo motion and state-based control; repository includes a schematic and simulation media.

## ESP32 control experiments

The ESP32 DevKit V1 experiments discussed include:
- SSD1306 OLED over I²C (address 0x3C; SDA GPIO 21, SCL GPIO 22).
- RGB LED PWM outputs on GPIO 25, 26 and 27.
- Button input on GPIO 14.
- A four-digit sequence (2-4-1-2) for a lock/control experiment.
- Separate MediaPipe gesture experiments for controlling output modes.

These are recorded as experiments until the source, wiring and demonstrated integration are consolidated. Gesture recognition on a computer is not automatically evidence of a fully integrated ESP32 gesture-control product.

## ESP32 Signal Lab / Zahando

A local Wi-Fi dashboard for visualizing sampled signal data was discussed. The implementation needs a finite sampling interval and clear documentation of how samples are acquired, transmitted and reconstructed. No accuracy or real-time performance claims are made here yet.

## Arduino microphone experiment

An Arduino microphone module was used to examine signal amplitude variation and drive visual indicators. Earlier observations included a low quiet-room peak-to-peak range and much larger speech excursions, but those observations need a repeatable measurement setup before being used as formal results.

## Evidence to add

- Firmware and dependency versions
- Wiring diagram and pin table
- Sensor sampling and calibration method
- Genuine serial logs / dashboard captures
- Test conditions and limitations
- Hardware photographs only where the hardware was actually assembled
