# Analytical Inner-Conductor Radius Optimum of the Corona Onset Voltage of Coaxial Cylindrical Electrodes under Peek's Onset-Field Law

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25593038.svg)](https://doi.org/10.5281/zenodo.25593038)

- **Series:** #262
- **ID:** `b250`
- **Zenodo record:** [https://zenodo.org/records/25593038](https://zenodo.org/records/25593038)
- **DOI:** [10.5281/zenodo.25593038](https://doi.org/10.5281/zenodo.25593038)
- **Concept DOI:** [10.5281/zenodo.25593037](https://doi.org/10.5281/zenodo.25593037)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (194,893 bytes; MD5 `8e4970594feea270a31553bc0e22f658`)
- **Keywords:** corona onset voltage, Peek's law, coaxial cylindrical electrodes, inner-conductor radius, corona inception, high-voltage engineering, radius ratio, analytical optimization, air density, electric field

## Summary

Within an idealized electrostatic model of infinitely long coaxial cylinders with a fixed outer radius, a space-charge-free field before onset, and Peek's coaxial onset-field law, this preprint writes the corona onset voltage as an explicit function of the inner-conductor radius and derives the radius that maximizes that voltage. All results are analytical or CPU-based Python models; no electrode fabrication, corona measurement, or hardware validation is claimed.

### Theorem 1 — Stationarity condition \(\ln(b/a)=(1+\kappa/\sqrt{\delta a})/(1+\kappa/(2\sqrt{\delta a}))\)

Every interior stationary point \(a^*\) of the onset voltage \(V_c(a)\) satisfies
\[
\ln\frac{b}{a}=\frac{1+\kappa/\sqrt{\delta a}}{1+\kappa/(2\sqrt{\delta a})},
\]
where \(b\) is the outer radius, \(\delta\) is the relative air density and \(\kappa\) is Peek's radius coefficient. In dimensionless form, with \(t=\sqrt{\delta a}/\kappa\) and \(B=\sqrt{\delta b}/\kappa\), the same condition is \(\ln(B/t)=(t+1)/(2t+1)\). If the onset field did not depend on radius (\(\kappa=0\)), the condition reduces to \(b/a=e\), recovering the classical constant-field optimum.

### Theorem 2 — Existence, uniqueness and maximality

For every \(B>0\) the dimensionless onset-voltage function has exactly one stationary point \(t^*\in(0,B)\), and this point is a global maximum. The stationarity residual is strictly decreasing, so the onset voltage increases on \((0,t^*)\) and decreases on \((t^*,B)\).

### Corollary 2 and Proposition 1 — Ratio bounds \(e<b/a^*<e^2\) and closed form

The optimal radius ratio satisfies \(e<b/a^*<e^2\). If the optimal ratio \(\rho=b/a^*\) is prescribed with \(e<\rho<e^2\), the stationarity condition reduces to a linear equation for \(\sqrt{\delta a}\),
\[
\sqrt{\delta a^*}=\kappa\frac{2-\ln\rho}{2(\ln\rho-1)},
\]
so the optimal radius is obtained in closed form from that ratio.

### Theorem 3 — Asymptotics of the optimal radius

As the dimensionless outer radius \(B\to\infty\), \(b/a^*\to e\) and \(a^*\sim b/e\), recovering the constant-field optimum. As \(B\to 0^+\), \(b/a^*\to e^2\). The two-term large-\(B\) expansion of the maximizer is
\[
t^*=\frac{B}{\sqrt{e}}\left(1-\frac{\sqrt{e}}{4B}+O(B^{-2})\right).
\]

For illustrative coaxial electrodes with \(E_0=31\,\mathrm{kV/cm}\), \(\kappa=0.308\,\mathrm{cm}^{1/2}\) and \(\delta=1\), solving the stationarity condition at \(b=10\,\mathrm{cm}\) gives \(a^*=3.406\,\mathrm{cm}\) and \(V_c^*=132.70\,\mathrm{kV}\) peak, with \(b/a^*=2.936\), in agreement with direct bounded maximization. At the same outer radius, \(a=0.5\,a^*\) reduces the onset voltage by \(12.95\%\) and \(a=2\,a^*\) by \(31.70\%\) relative to the optimum.

## Abstract

Inner conductors of coaxial cylindrical electrodes in air experience a surface field that decreases when the conductor radius increases, but the corona onset field given by Peek's law also decreases with radius, so the onset voltage need not increase monotonically with the inner radius. Within an electrostatic model of infinitely long coaxial cylinders with a fixed outer radius, a space-charge-free field before onset, and Peek's coaxial onset-field law, this work writes the onset voltage as an explicit function of the inner radius. Evaluating the derivative gives the stationarity condition ln(b/a)=(1+κ/sqrt(δa))/(1+κ/(2sqrt(δa))), where b is the outer radius, δ is the relative air density and κ is Peek's radius coefficient. In dimensionless form the same condition is ln(B/t)=(t+1)/(2t+1), and the optimal radius ratio b/a* lies strictly between e and e^2, approaching e for large outer radius and e^2 for small outer radius. The stationarity condition for a prescribed optimal ratio reduces to a linear equation for sqrt(δa), so the optimal radius is obtained in closed form from that ratio. Solving the stationarity condition for illustrative coaxial electrodes with E_0=31 kV/cm, κ=0.308 cm^1/2 and δ=1 gives a*=3.406 cm and V_c*=132.70 kV peak for b=10 cm, with b/a*=2.936, in agreement with direct bounded maximization. Examining non-optimal radii at b=10 cm shows that a=0.5 a* reduces the onset voltage by 12.95% and a=2 a* by 31.70% relative to the optimum, within the idealized model. Numerical checks with direct maximization, the closed-form ratio relation and sign changes of the stationarity residual confirm the uniqueness and the stationarity roots to the stated tolerances. Given the empirical character of Peek's law, the neglect of space charge, humidity and surface roughness, and the assumption of long smooth coaxial cylinders, these relations provide transparent design estimates rather than a substitute for measured corona onset voltages.

## Disclosure

All derivations and numerical verifications are based on an idealized CPU-only electrostatic coaxial-cylinder model with Peek's empirical corona onset-field law in Python; no electrode fabrication, corona measurement, or hardware validation is claimed. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Inner-Conductor Radius Optimum of the Corona Onset Voltage of Coaxial Cylindrical Electrodes under Peek's Onset-Field Law*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25593038](https://doi.org/10.5281/zenodo.25593038)
