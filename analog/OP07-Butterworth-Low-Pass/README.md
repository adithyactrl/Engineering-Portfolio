# OP07 Second-Order Butterworth Low-Pass Filter

## Project overview

An OP07-based active-filter design documented as a **second-order low-pass filter**. The supplied notebook pages also contain a separate design exercise for a cascaded high-pass/low-pass **band-pass filter**; that band-pass design is recorded in the design notes and is not being conflated with this low-pass project.

## Design and PCB work

- OP07-based analog active-filter circuit.
- EasyEDA schematic and PCB layout work.
- Through-hole component preference for hand assembly.
- Double-sided PCB layout and screw-terminal connections.
- ±15 V supply arrangement.
- Design-rule check was reported as having no errors during the layout work.

## Notebook design values

The supplied low-pass notebook page records:

- (R_2=R_3=1.592\,\text{k}\Omega)
- (R_1=27\,\text{k}\Omega)
- (R_F=0.586R_1\approx15.82\,\text{k}\Omega)
- A (10\,\text{k}\Omega) load is drawn at the output in the band-pass page; confirm its use in the standalone low-pass schematic before treating it as a final BOM value.

The notebook's separate cascaded band-pass design targets (f_L=1\,\text{kHz}) and (f_H=10\,\text{kHz}), using (C_2=C_3=10\,\text{nF}), with nominal equal-resistor values of approximately (15.92\,\text{k}\Omega) for its high-pass section and (1.592\,\text{k}\Omega) for its low-pass section.

See [FILTER-DESIGN-NOTES.md](FILTER-DESIGN-NOTES.md) for the calculations, transcription caveats and verification checklist.

## Verification status

The notebook provides design targets and calculated component values, not measured performance. This repository page does not yet include the original EasyEDA source, PCB exports, simulation plots or measured frequency-response data. No measured cutoff frequency, passband gain, attenuation or phase response is claimed.

## Evidence to add

- [ ] EasyEDA schematic/source files
- [ ] PCB layout screenshots and exports
- [ ] Gerber and drill files, if available
- [ ] Simulation setup and Bode plot, clearly labelled as simulation
- [ ] Physical board photographs, if fabricated
- [ ] Measured frequency response, if tested

A clean PCB design-rule check validates layout constraints; it does not prove that the assembled circuit works. Simulation and physical measurements will be reported separately.
