# Four-Position Digital Passcode Lock

## Overview

This project is a Logisim digital-logic implementation of a four-position passcode lock. The supplied circuit is a Logisim 2.7.1 project (KEYPADLOCK.circ). The circuit contains a ten-input keypad interface labelled 0–9, four OR-gate blocks labelled D0–D3, two banks of four 4-bit registers, four 4-bit comparators, four hexadecimal displays, SAVE and ENTER buttons, a 2-bit counter, a 2-to-4 decoder, and red/green status LEDs.

The design appears structured to enter and compare a four-symbol code. The exact interaction sequence and all edge cases still need to be confirmed by running the circuit in Logisim; this README deliberately separates what is visible in the source file from behaviour that has not yet been tested.

## Circuit file

- KEYPADLOCK.circ — original Logisim circuit supplied for this project.
- Open it with Logisim 2.7.1 or a compatible Logisim build.

## Architecture visible in the circuit

| Block | Count | Role indicated by the circuit |
|---|---:|---|
| Key inputs | 10 | Inputs labelled 0 through 9 |
| OR gates | 4 | Four 4-bit signal groups labelled D0–D3 |
| 4-bit registers | 8 | Two groups of four stored 4-bit values |
| 4-bit comparators | 4 | Compare corresponding 4-bit values |
| Hex displays | 4 | Display four 4-bit values |
| SAVE / ENTER buttons | 2 | User control inputs |
| 2-bit counter + decoder | 1 each | Four-position sequencing/selection logic |
| Status LEDs | 2 | Red and green output indicators |

## Intended operating concept

1. A user selects keypad inputs from the ten labelled digit lines.
2. The four D0–D3 logic groups form the four-position data path.
3. The register banks hold the values used by the comparison stage.
4. Four 4-bit comparator outputs feed the final status logic.
5. The status LEDs provide visual feedback.
