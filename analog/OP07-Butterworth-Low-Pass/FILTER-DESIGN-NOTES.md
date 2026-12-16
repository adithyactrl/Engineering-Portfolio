# OP07 filter design calculations

These calculations are transcribed from the three supplied notebook photographs. They describe design targets only; they are not simulation results or measured hardware performance.

## 1. Standalone second-order low-pass filter

The first photograph shows a non-inverting active low-pass stage with an RC network at the non-inverting input and a gain-setting feedback network at the inverting input.

### Notebook values

| Component | Recorded value |
|---|---:|
| (R_2=R_3) | (1.592\,k\Omega) |
| (C_2=C_3) | (0.01\,\mu F=10\,nF) |
| (R_1) | (27\,k\Omega) |
| (R_F) | (0.586R_1\approx15.82\,k\Omega) |
| Output load | (10\,k\Omega) (shown in the band-pass drawing; confirm for standalone LPF) |

For equal R and C values, the nominal pole/cutoff frequency is calculated using:

\[
f_H=\frac{1}{2\pi RC}
\]

\[
R=\frac{1}{2\pi(10\,000)(10\,nF)}
=1.592\,k\Omega
\]

The non-inverting gain is:

\[
A_F=1+\frac{R_F}{R_1}
\]

With (R_1=27\,k\Omega) and (R_F=0.586R_1):

\[
A_F=1+0.586=1.586
\]

This gain is the intended Sallen-Key Butterworth gain for the equal-component second-order section. The actual response still depends on the exact schematic, loading and component tolerances.

## 2. Separate cascaded second-order band-pass design

The second and third photographs show a separate band-pass design made by cascading:
1. A second-order high-pass stage first.
2. A second-order low-pass stage second.

The notebook targets are:

- Lower edge (f_L=1\,kHz)
- Upper edge (f_H=10\,kHz)
- (C_2=C_3=0.01\,\mu F=10\,nF) in each section
- Stage gain target (A_F=1.586), with (R_1=27\,k\Omega) and (R_F=0.586R_1\approx15.82\,k\Omega). The second stage is labelled (R_{F2}) in the drawing; confirm its final value against the schematic.

### High-pass section (lower edge)

\[
f_L=\frac{1}{2\pi RC}
\]

\[
R=\frac{1}{2\pi(1\,000)(10\,nF)}
=15.915\,k\Omega
\]

The notebook records approximately (15.92\,k\Omega) for each equal resistor. Its handwritten arithmetic uses (\pi\approx3.14), giving about (15.923\,k\Omega); the value above uses a more precise (\pi).

### Low-pass section (upper edge)

\[
f_H=\frac{1}{2\pi RC}
\]

\[
R=\frac{1}{2\pi(10\,000)(10\,nF)}
=1.592\,k\Omega
\]

The notebook records approximately (1.592\,k\Omega) for each equal resistor.

### Important order distinction

Each individual active section is second order. Cascading a second-order high-pass and a second-order low-pass gives a **fourth-order overall band-pass filter**, not a second-order overall band-pass filter.

## 3. Engineering checks still required

Before describing either response as verified Butterworth performance, check the final schematic and simulate the complete circuit. In particular:

- Confirm the exact Sallen-Key component connections and gain-setting resistors.
- Include the output load and the loading between cascaded stages.
- Check OP07 supply rails, input common-mode range, output swing and frequency behaviour for the intended signal range.
- Run AC analysis and record the Bode magnitude and phase plots.
- If the PCB is assembled, measure the frequency response and clearly distinguish measured results from simulation.

## 4. Evidence status

The notebook photographs support the topology sketches, target frequencies and nominal calculations above. They do not establish a simulated response, fabricated-board operation, measured cutoff frequencies, passband gain or attenuation. Those claims should be added only when the corresponding evidence is available.
