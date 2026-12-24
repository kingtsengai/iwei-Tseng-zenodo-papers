# Analytical Gap-Ratio Optimum of Concentric Cylinders for Minimum Heat Transfer by Combined Conduction and Radiation across a Stagnant Annular Gap

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25606064.svg)](https://doi.org/10.5281/zenodo.25606064)

- **Series:** #266
- **ID:** `b254`
- **Zenodo record:** [https://zenodo.org/records/25606064](https://zenodo.org/records/25606064)
- **DOI:** [10.5281/zenodo.25606064](https://doi.org/10.5281/zenodo.25606064)
- **Concept DOI:** [10.5281/zenodo.25606063](https://doi.org/10.5281/zenodo.25606063)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (208,604 bytes; MD5 `45928f533b5b5d9d8f5d832cb44fbff5`)
- **Keywords:** concentric cylinders, annular gap, combined conduction and radiation, gap-ratio optimum, gray diffuse surfaces, radiation-to-conduction parameter, stationary points, threshold and crossover, asymptotic expansion, analytical optimization

## Summary

Within an idealized model of continuum conduction through a transparent stagnant gas between two long concentric cylinders with gray, diffuse surfaces held at fixed temperatures, this preprint writes the combined heat transfer per unit length as a dimensionless function \(J(x)\) of the radius ratio \(x = b/a\) and of a single radiation-to-conduction parameter \(\Lambda\), and derives the gap ratio that minimizes that heat transfer. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Stationarity condition \(\Lambda = x(1/\varepsilon_1 + c/x)^2/(c\ln^2 x)\)

A ratio \(x > 1\) is a stationary point of \(J(\cdot;\Lambda)\) if and only if
\[
\Lambda = L_s(x) := \frac{x D(x)^2}{c\ln^2 x} = \frac{(x/\varepsilon_1 + c)^2}{c x\ln^2 x},
\]
where \(D(x) = 1/\varepsilon_1 + c/x\), \(c = 1/\varepsilon_2 - 1\), \(\varepsilon_1\) is the emissivity of the inner cylinder and \(\varepsilon_2\) that of the outer cylinder.

### Theorem 2 — Threshold \(\Lambda_{\mathrm{thr}} = 4/[\varepsilon_1(\ln^2 x_t - 4)]\)

Stationary points exist only when \(\Lambda\) exceeds a threshold at which the radius ratio \(x_t\) satisfies
\[
\varepsilon_1 c = \frac{x_t(\ln x_t - 2)}{\ln x_t + 2},
\]
and this threshold ratio is always larger than \(e^2\). If \(\Lambda < \Lambda_{\mathrm{thr}}\), then \(J\) has no stationary point and decreases strictly for all \(x > 1\). If \(\Lambda = \Lambda_{\mathrm{thr}}\), then \(x_t\) is the only stationary point, and it is a horizontal inflection point through which \(J\) decreases. If \(\Lambda > \Lambda_{\mathrm{thr}}\), then there are two stationary points \(x_{\min} < x_t < x_{\max}\); \(x_{\min}\) is a local minimum and \(x_{\max}\) a local maximum.

### Theorem 3 — Crossover \(x_c(\ln x_c - 1) = \varepsilon_1 c\)

The local minimum is the global minimum for \(x > 1\) only when \(\Lambda\) exceeds a larger crossover value at which
\[
x_c(\ln x_c - 1) = \varepsilon_1 c,
\]
with \(\Lambda_{\mathrm{cross}} = 1/[\varepsilon_1(\ln x_c - 1)]\). Then \(e < x_c < x_t\) and \(\Lambda_{\mathrm{cross}} > \Lambda_{\mathrm{thr}}\). For \(\Lambda_{\mathrm{thr}} < \Lambda < \Lambda_{\mathrm{cross}}\), \(J(x_{\min}) > \Lambda\varepsilon_1\), so the infimum of \(J\) on \((1,\infty)\) is \(\Lambda\varepsilon_1\), approached as \(x \to \infty\). For \(\Lambda = \Lambda_{\mathrm{cross}}\), \(J(x_{\min}) = \Lambda\varepsilon_1\). For \(\Lambda > \Lambda_{\mathrm{cross}}\), \(J(x_{\min}) < \Lambda\varepsilon_1\), and \(x_{\min}\) is the unique global minimizer.

### Theorem 4 and Proposition 1 — Large-\(\Lambda\) limits

As \(\Lambda \to \infty\),
\[
x_{\min} = 1 + \frac{A_1}{\Lambda^{1/2}} + \frac{A_2}{\Lambda} + \frac{A_3}{\Lambda^{3/2}} + \frac{A_4}{\Lambda^2} + O(\Lambda^{-5/2}),
\]
with leading coefficient \(A_1 = (1/\varepsilon_1 + c)/\sqrt{c}\), so the optimal gap width scales as \(\Lambda^{-1/2}\). The local maximum satisfies
\[
x_{\max} \sim \exp\bigl[-2 W_{-1}\bigl(-1/(2\sqrt{K})\bigr)\bigr],\qquad K = c\varepsilon_1^2\Lambda,
\]
where \(W_{-1}\) is the lower real branch of the Lambert \(W\) function.

Solving these conditions for \(\varepsilon_1 = 0.9\) and \(\varepsilon_2 = 0.3\) gives a threshold \(\Lambda = 1.4061\) at \(x = 14.5265\) and a crossover \(\Lambda = 2.3212\) at \(x = 4.3871\). Examining an illustrative air-filled gap with inner radius \(5\,\mathrm{mm}\) and outer-surface temperature \(300\,\mathrm{K}\) shows that the local minimum is not global at an inner-surface temperature of \(500\,\mathrm{K}\), where \(x_{\min} = 4.4643\), but is global at \(600\,\mathrm{K}\), where \(x_{\min} = 3.4516\) and halving the optimal gap width raises the heat transfer by \(5.76\%\).

## Abstract

In a stagnant annular gap between two long concentric cylinders, conduction through the gas decreases as the gap widens, whereas the radiative exchange between gray surfaces increases toward a finite limit, so the gap that minimizes the combined heat transfer need not lie at either extreme. Within a model of continuum conduction through a transparent stagnant gas and gray, diffuse surfaces held at fixed temperatures, this work writes the heat transfer per unit length as a dimensionless function J(x) of the radius ratio x=b/a and of a single radiation-to-conduction parameter Λ. Evaluating the derivative of J gives the stationarity condition Λ=x(1/ε₁+c/x)^2/(c ln^2 x), where c=1/ε₂-1, ε₁ is the emissivity of the inner cylinder and ε₂ that of the outer cylinder. In particular, stationary points exist only when Λ exceeds a threshold at which the radius ratio satisfies ε₁ c=x(ln x-2)/(ln x+2), and this threshold ratio is always larger than e². The smaller stationary ratio is a local minimum and the larger one a local maximum, and the local minimum is the global minimum for x>1 only when Λ exceeds a larger crossover value at which x(ln x-1)=ε₁ c. Solving these conditions for ε₁=0.9 and ε₂=0.3 gives a threshold Λ=1.4061 at x=14.5265 and a crossover Λ=2.3212 at x=4.3871. Examining an illustrative air-filled gap with inner radius 5 mm and outer-surface temperature 300 K shows that the local minimum is not global at an inner-surface temperature of 500 K, where x_min=4.4643, but is global at 600 K, where x_min=3.4516 and halving the optimal gap width raises the heat transfer by 5.76%. Numerical checks by direct minimization, by the stationarity residual and by comparison with the limiting expansions confirm the thresholds, the stationary ratios and the asymptotic coefficients. Given the idealizations of stagnant continuum conduction, a transparent gas, gray diffuse surfaces and fixed surface temperatures, these relations describe the gap-ratio optimum of this model rather than a design rule for a particular annular gap.

## Disclosure

All derivations and numerical verifications are based on an idealized CPU-only Python model of combined conduction and radiation across a stagnant annular gap between concentric cylinders; no experiment, device fabrication, or measurement is claimed. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Gap-Ratio Optimum of Concentric Cylinders for Minimum Heat Transfer by Combined Conduction and Radiation across a Stagnant Annular Gap*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25606064](https://doi.org/10.5281/zenodo.25606064)
