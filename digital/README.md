# Digital Logic Projects

## Four-position passcode lock

A Logisim digital-logic passcode-lock project is now documented in its own folder:

- [Four-Position Digital Passcode Lock](Passcode-Lock/README.md)

The documentation is based on the supplied Logisim 2.7.1 circuit source. The circuit structure includes ten labelled keypad input pins, four D0–D3 OR-gate blocks, two banks of four 4-bit registers, four 4-bit comparators, four hexadecimal displays, SAVE and ENTER buttons, a 2-bit counter, a decoder, and red/green status LEDs.

The exact keypad encoding, SAVE/ENTER sequence, comparison truth table, and any lockout behaviour still require simulation tests. The older discussion of a 74LS-series hardware implementation is not treated as proof that those ICs appear in this Logisim file.

## Evidence still needed

- [ ] Commit the original .circ source file to this folder.
- [ ] Capture a full-circuit screenshot from Logisim.
- [ ] Verify the correct-code and wrong-code cases.
- [ ] Verify what the counter does and whether a failed-attempt lockout exists.
- [ ] Document the exact input sequence and LED truth table.
- [ ] Add physical implementation evidence only if a hardware version is built.

Simulation and physical hardware implementation will be described separately.
