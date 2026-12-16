# Project Index

This index distinguishes documented repository work from experiments and ideas. It is intentionally conservative: only evidence visible in the linked repositories or explicitly discussed design work is described as existing.

## Public repositories

| Project | Repository | What is present | Status |
|---|---|---|---|
| Arduino Ultrasonic Radar Scanner | [Open repository](https://github.com/adithyactrl/Arduino-Ultrasonic-Radar) | Arduino radar scanner code, HC-SR04 and servo architecture, HTML dashboard, images | Public project repository; verify current physical test evidence before claiming performance |
| Arduino Smart Dustbin | [Open repository](https://github.com/adithyactrl/SmartWaste-Prototype) | Original proximity-triggered sketch, additional 10-second timed variant, and circuit illustration | Timed variant added; hardware verification pending |
| Arduino IR Linear Rover | [Open repository](https://github.com/adithyactrl/Arduino-IR-Linear-Rover) | Two code variants, circuit schematic, simulation image/video | Public project with simulation evidence; do not describe as hardware-tested without confirmation |

## Design work and experiments being documented

### OP07 second-order Butterworth low-pass filter
- Analog active-filter design using an OP07.
- EasyEDA PCB work discussed: through-hole components, double-sided layout, screw terminals and ±15 V supply.
- The standalone OP07 project is documented as a **second-order low-pass filter**; a separate notebook exercise shows a cascaded high-pass plus low-pass band-pass design.
- Notebook calculations now record the low-pass stage values and the band-pass design targets of 1 kHz and 10 kHz, including the nominal RC values. These are design calculations, not simulation or measurement results.
- The original EasyEDA source, PCB exports, simulation plots and physical test evidence still need to be added. No measured response is claimed here.

See [the project record](analog/OP07-Butterworth-Low-Pass/README.md).

### ESP32 control and signal experiments
- ESP32 DevKit V1 work involving an SSD1306 OLED, RGB PWM and button-controlled modes.
- MediaPipe hand-gesture experiments were also discussed; integration with the ESP32 control system must not be assumed unless demonstrated.
- A Wi-Fi signal visualization/dashboard prototype (referred to as Zahando / ESP32 Signal Lab) was discussed. Its sampling window and current source state need documentation.

See [embedded project notes](embedded/README.md).

### Four-position digital passcode lock
- A Logisim 2.7.1 circuit file was supplied and inspected.
- The circuit contains ten labelled keypad inputs, four D0–D3 OR-gate blocks, two banks of four 4-bit registers, four 4-bit comparators, four hexadecimal displays, SAVE and ENTER buttons, a 2-bit counter, a decoder, and red/green status LEDs.
- The exact operating sequence and lockout behaviour still need simulation verification. No physical implementation is claimed.

See the [passcode-lock project documentation](digital/Passcode-Lock/README.md) and [digital project index](digital/README.md).

## Software projects

- **M.O.N.D.A.Y.** — private modular Python desktop assistant repository. It is not linked as a public project here.
- **Newer J.A.R.V.I.S. experiment** — faster-whisper CPU and an orb-style interface were discussed; status is paused and source needs review.
- **Jarvis Desktop Voice Assistant** — an existing public repository credits another author. It is excluded from claimed original work until individual contributions are established.

See [software project notes](software/README.md).

## Experiments and future ideas

These are not completed projects:
- Arduino microphone amplitude/noise monitor.
- Python linear-regression experiment to predict RGB LED output from generated voltage/temperature data.
- Servo/LCD/button control experiment.
- 12 V / 2 A power-electronics project with LCD (implementation status unknown).
- Two-axis ultrasonic scanner, 3D surface reconstruction, 360° scanning and gyro-assisted sensing.
- Analog lock-in amplifier, fluxgate magnetometer, hardware spectrum analyzer, impedance analyzer and Chua's circuit.
- Programmable electronic load, battery pulse tester, power-quality monitor, motor condition monitor, embedded impedance spectroscopy, solar MPPT and closed-loop buck converter.
- Acoustic sensing, adaptive alarm and reaction-time tester concepts.

These ideas are maintained separately in the private `Arduino-Libs/PROJECT-BACKLOG.md` file and should only be promoted here when there is real implementation evidence.
