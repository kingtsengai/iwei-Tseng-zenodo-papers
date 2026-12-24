# Analytical Skin-Effect Correction to Kelvin's Law for the Economic Radius of an Isolated Round Alternating-Current Conductor

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25594899.svg)](https://doi.org/10.5281/zenodo.25594899)

- **Series:** #263
- **ID:** `b251`
- **Zenodo record:** [https://zenodo.org/records/25594899](https://zenodo.org/records/25594899)
- **DOI:** [10.5281/zenodo.25594899](https://doi.org/10.5281/zenodo.25594899)
- **Concept DOI:** [10.5281/zenodo.25594898](https://doi.org/10.5281/zenodo.25594898)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (203,162 bytes; MD5 `768c77abfe9f2cfdd27ef2075d23c705`)
- **Keywords:** Kelvin's law, economic conductor size, skin effect, AC resistance, round conductor, life-cycle cost, cable sizing, analytical optimization, skin depth, Bessel functions

## Summary

Within an idealized model of an isolated, nonmagnetic, infinitely long round conductor with a life-cycle cost equal to an annualized conductor cost proportional to the cross-sectional area plus a loss cost proportional to the Bessel-function skin-effect AC resistance, this preprint writes the cost as a function of the normalized radius \(x = a/\delta\) and derives the economic radius that minimizes that cost. All results are analytical or CPU-based Python models; no conductor fabrication, resistance measurement, or hardware validation is claimed.

### Theorem 1 — Stationarity condition \(\Lambda = -\pi x^2/(\mathrm{Re}\,F\,\mathrm{Im}\,F)\)

Every stationary point \(x^*\) of the normalized cost \(J(x)\) satisfies
\[
\Lambda = -\frac{\pi x^{*2}}{\mathrm{Re}\,F(x^*)\,\mathrm{Im}\,F(x^*)} = \frac{4\pi x^{*4}}{\mathrm{Re}[Q(x^*)^2]},
\]
where \(F = I_0((1+j)x)/I_1((1+j)x)\), \(Q = (1+j)x F\), and \(\Lambda\) is a dimensionless economic parameter.

### Corollary 1 — DC limit and Kelvin's law

As \(x \to 0\), \(Q(x) \to 2\), so the stationarity condition reduces to Kelvin's law \(\Lambda = \pi x^4\).

### Theorem 2 — Existence, uniqueness and minimality

Assume the Bessel-ratio inequalities of Lemma 3. Then \(r''(x) > 0\) for all \(x > 0\), \(J\) is strictly convex, and for every \(\Lambda > 0\) the normalized cost \(J\) has exactly one stationary point, which is its global minimum.

### Theorem 3 — Limiting behaviour and the ratio to Kelvin's radius

Let \(x^*(\Lambda)\) be the minimizer of Theorem 2 and \(x_K = (\Lambda/\pi)^{1/4}\). As \(\Lambda \to 0\),
\[
\frac{x^*}{x_K} = 1 - \frac{x^{*4}}{192} + O(x^{*8}).
\]
As \(\Lambda \to \infty\), \(x^* \sim (\Lambda/4\pi)^{1/3}\), and with \(y = (\Lambda/4\pi)^{1/3}\) the four-term expansion is
\[
x^* = y\left(1 + \frac{1}{3y} - \frac{5}{144 y^2} - \frac{85}{1296 y^3} + O(y^{-4})\right).
\]
Consequently \(x^*/x_K \to 1\) as \(\Lambda \to 0\), while \(x^*/x_K \to \infty\) as \(\Lambda \to \infty\). The ratio is non-monotone: it falls to a minimum of \(0.95499\) at \(x^* = 2.1996\) and crosses unity at \(x^* = 3.0539\).

For an illustrative copper conductor with a DC Kelvin radius of \(11.215\,\mathrm{mm}\), solving the stationarity condition gives \(a^* = 11.108\,\mathrm{mm}\) at \(50\,\mathrm{Hz}\) and \(a^* = 18.375\,\mathrm{mm}\) at \(10\,\mathrm{kHz}\), where the DC Kelvin sizing raises the life-cycle cost by \(22.41\%\). At the minimum-ratio point \(\Lambda = 88.424\), a radius of half the optimum raises the cost by \(97.91\%\) within the idealized model.

## Abstract

Isolated round conductors carrying alternating current have an AC resistance that falls more slowly with radius than the DC resistance once the radius exceeds the skin depth, so the economic radius that balances conductor cost against the cost of losses differs from the DC value given by Kelvin's law. Within a model of an isolated, nonmagnetic, infinitely long round conductor with a life-cycle cost equal to an annualized conductor cost proportional to the cross-sectional area plus a loss cost proportional to the skin-effect AC resistance, this work writes the cost as a function of the normalized radius x=a/δ. Evaluating the derivative gives the stationarity condition Λ=-π x^2/(Re F Im F), where F=I_0((1+j)x)/I_1((1+j)x) and Λ is a dimensionless economic parameter. In the DC limit the condition reduces to Kelvin's law Λ=π x^4, and in the high-frequency limit it approaches Λ=4π x^3. The ratio of the skin-effect economic radius to the DC Kelvin radius is non-monotone in Λ: it decreases to a minimum of about 0.955 near x*=2.200 and then exceeds unity beyond the crossover x*=3.054. Solving the stationarity condition for an illustrative copper conductor with a DC Kelvin radius of 11.215 mm gives a*=11.108 mm at 50 Hz and a*=18.375 mm at 10 kHz, where the DC Kelvin sizing raises the life-cycle cost by 22.41%. Examining departures from the optimum at the minimum-ratio point shows that a radius of half the optimum raises the cost by 97.91% within the idealized model. Numerical checks with direct bounded minimization, the stationarity residual and the limiting expansions confirm the computed optima and the asymptotic coefficients to the stated tolerances. Given the neglect of proximity effect, temperature dependence, discrete standard sizes and installation costs, these relations provide transparent estimates of the skin-effect correction to Kelvin's law rather than a substitute for economic cable sizing standards.

## Disclosure

All derivations and numerical verifications are based on an idealized CPU-only model of an isolated round conductor with the Bessel-function skin-effect AC resistance in Python; no conductor fabrication, resistance measurement, or hardware validation is claimed. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Skin-Effect Correction to Kelvin's Law for the Economic Radius of an Isolated Round Alternating-Current Conductor*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25594899](https://doi.org/10.5281/zenodo.25594899)
