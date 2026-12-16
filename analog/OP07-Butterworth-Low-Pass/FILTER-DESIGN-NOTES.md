# Filter design notes

These values are transcribed from the supplied handwritten design pages and recalculated for unit consistency. They describe the intended design, not verified measurements.

## Common design assumptions

- Capacitors: \(C_2=C_3=0.01\,\mu F=10\,nF\)
- Non-inverting stage gain: \(A_F=1+R_F/R_1=1.586\)
- With \(R_1=27\,k\Omega\), \(R_F=0.586R_1=15.822\,k\Omega\) (nearest practical value should be selected and documented).
- The notes use equal resistors and equal capacitors in each Sallen-Key section.

## Second-order low-pass section

Target cutoff: \(f_H=10\,kHz\).

For equal components:

\[
f_H=\frac{1}{2\pi RC}
\]

\[
R=\frac{1}{2\pi(10\,000)(10\,nF)}
 =1.592\,k\Omega
\]

Thus the recorded design is:

| Component | Design value |
|---|---:|
| \(R_2=R_3\) | 1.592 kΩ |
| \(C_2=C_3\) | 0.01 µF (10 nF) |
| Gain-setting \(R_1\) | 27 kΩ |
| Feedback \(R_F\) | 15.82 kΩ calculated |
| Output load shown in sketch | 10 kΩ |

The 10 kΩ load is transcribed from the first page; its effect on the filter response has not been evaluated here.

## Cascaded band-pass design

The second supplied design page shows a high-pass section followed by a low-pass section, with target edges:

- Lower cutoff: \(f_L=1\,kHz\)
- Upper cutoff: \(f_H=10\,kHz\)

### High-pass section

For equal resistors and capacitors:

\[
f_L=\frac{1}{2\pi RC}
\]

\[
R=\frac{1}{2\pi(1\,000)(10\,nF)}
 =15.915\,k\Omega
\]

Recorded nominal values: \(R_2=R_3\approx15.92\,k\Omega\), and \(C_2=C_3=10\,nF\).

### Low-pass section

\[
R=\frac{1}{2\pi(10\,000)(10\,nF)}
 =1.592\,k\Omega
\]

Recorded nominal values: \(R_2=R_3\approx1.592\,k\Omega\), and \(C_2=C_3=10\,nF\).

The notes specify a stage gain of 1.586 using \(R_1=27\,k\Omega\) and \(R_F=0.586R_1\). The drawing labels the second stage feedback resistor \(R_{F2}\); confirm whether both stages use the same gain-setting values in the final schematic.

**Order clarification:** each active section is second order. Cascading a second-order high-pass and a second-order low-pass produces a fourth-order overall band-pass response, not a second-order overall response.

## Design checks before claiming a Butterworth response

The equal-component cutoff calculation sets the nominal pole-frequency scale, but it does not by itself prove the Butterworth response. Verify the actual Sallen-Key topology, gain, component tolerances, OP07 supply/common-mode/output limits, loading, and stage interaction in simulation. Then compare the assembled circuit against a measured Bode plot.

## Status

These are design calculations transcribed from notebook photographs. They are not simulation results or hardware measurements.
