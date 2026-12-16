# OP07 Filter Design Calculations

These calculations are transcribed from the three supplied notebook photographs. They describe design targets only; they are not simulation results or measured hardware performance.

## 1. Standalone second-order low-pass filter

The first photograph shows a non-inverting active low-pass stage. The RC network is connected to the non-inverting input, while the feedback network sets the amplifier gain.

### Notebook values

| Component | Recorded value |
|---|---:|
| $R_2=R_3$ | $1.592\,\text{k}\Omega$ |
| $C_2=C_3$ | $0.01\,\mu\text{F}=10\,\text{nF}$ |
| $R_1$ | $27\,\text{k}\Omega$ |
| $R_F$ | $0.586R_1\approx15.82\,\text{k}\Omega$ |
| Output load | $10\,\text{k}\Omega$ (shown in the band-pass drawing; confirm for the standalone low-pass circuit) |

For equal resistor and capacitor values, the nominal cutoff frequency is:

$$
f_H=\frac{1}{2\pi RC}
$$

Using $f_H=10\,\text{kHz}$ and $C=10\,\text{nF}$:

$$
R=\frac{1}{2\pi(10\,000)(10\times10^{-9})}
=1.592\,\text{k}\Omega
$$

The non-inverting stage gain is:

$$
A_F=1+\frac{R_F}{R_1}
$$

With $R_1=27\,\text{k}\Omega$ and $R_F=0.586R_1$:

$$
A_F=1+0.586=1.586
$$

This is the intended gain for the equal-component Sallen-Key Butterworth section. The actual response still depends on the final circuit topology, loading and component tolerances.

## 2. Separate cascaded second-order band-pass design

The second and third photographs show a separate band-pass design formed by cascading:

1. A second-order high-pass stage.
2. A second-order low-pass stage.

The notebook design targets are:

- Lower cutoff: $f_L=1\,\text{kHz}$
- Upper cutoff: $f_H=10\,\text{kHz}$
- Capacitors in each section: $C_2=C_3=0.01\,\mu\text{F}=10\,\text{nF}$
- Intended stage gain: $A_F=1.586$, using $R_1=27\,\text{k}\Omega$ and $R_F=0.586R_1\approx15.82\,\text{k}\Omega$.

The second stage feedback resistor is labelled $R_{F2}$ in the drawing. Its final value should be confirmed against the actual schematic.

### High-pass section — lower cutoff

For equal resistor and capacitor values:

$$
f_L=\frac{1}{2\pi RC}
$$

Using $f_L=1\,\text{kHz}$ and $C=10\,\text{nF}$:

$$
R=\frac{1}{2\pi(1\,000)(10\times10^{-9})}
=15.915\,\text{k}\Omega
$$

The notebook rounds this to approximately $15.92\,\text{k}\Omega$ for each equal resistor. Its handwritten calculation uses $\pi\approx3.14$, giving approximately $15.923\,\text{k}\Omega$.

### Low-pass section — upper cutoff

$$
f_H=\frac{1}{2\pi RC}
$$

Using $f_H=10\,\text{kHz}$ and $C=10\,\text{nF}$:

$$
R=\frac{1}{2\pi(10\,000)(10\times10^{-9})}
=1.592\,\text{k}\Omega
$$

The notebook records approximately $1.592\,\text{k}\Omega$ for each equal resistor.

### Overall filter order

Each individual active section is second order. Cascading a second-order high-pass section with a second-order low-pass section produces a **fourth-order overall band-pass filter**, not a second-order overall band-pass filter.

## 3. Engineering checks still required

Before claiming verified Butterworth performance, check the final schematic and simulate the complete circuit:

- Confirm the exact Sallen-Key connections and gain-setting resistor values.
- Include the output load and loading between the cascaded stages.
- Check the OP07 supply rails, input common-mode range, output swing and frequency behaviour for the intended signal range.
- Run AC analysis and save the Bode magnitude and phase plots.
- If the PCB is assembled, measure its frequency response and clearly distinguish measured results from simulation.

## 4. Evidence status

The notebook photographs support the circuit sketches, target frequencies and nominal calculations above. They do not establish simulated response, fabricated-board operation, measured cutoff frequencies, passband gain or attenuation. Add those claims only when the corresponding evidence is available.
