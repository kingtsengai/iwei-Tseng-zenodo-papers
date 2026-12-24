# Analytical Gap-Ratio Optimum of Concentric Spheres for Minimum Heat Transfer by Combined Conduction and Radiation across a Stagnant Spherical Gap

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610630.svg)](https://doi.org/10.5281/zenodo.25610630)

- **Series:** #268
- **ID:** `b256`
- **Zenodo record:** [https://zenodo.org/records/25610630](https://zenodo.org/records/25610630)
- **DOI:** [10.5281/zenodo.25610630](https://doi.org/10.5281/zenodo.25610630)
- **Concept DOI:** [10.5281/zenodo.25610629](https://doi.org/10.5281/zenodo.25610629)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (245,283 bytes; MD5 `0b6228769cdcb8a7ccbae048a50451d5`)
- **Keywords:** concentric spheres, spherical gap, combined conduction and radiation, gap-ratio optimum, stagnant gas conduction, gray diffuse radiation, radiation-to-conduction parameter, threshold and crossover, analytical optimization, thermal insulation

## Summary

Within an idealized model of continuum conduction through a transparent stagnant gas between two concentric spheres with gray, diffuse surfaces held at fixed temperatures, this preprint writes the combined heat transfer as a dimensionless function \(J(x)\) of the radius ratio \(x = b/a\) and of a single radiation-to-conduction parameter \(\Lambda\), and derives the gap ratio that minimizes that heat transfer. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Stationarity condition \(\Lambda = (A x^2 + c)^2/[2 c x (x-1)^2]\)

A ratio \(x > 1\) is a stationary point of \(J(\cdot;\Lambda)\) if and only if
\[
\Lambda = L_s(x) := \frac{(A x^2 + c)^2}{2 c x (x-1)^2},
\]
where \(A = 1/\varepsilon_1\), \(c = 1/\varepsilon_2 - 1\), \(\varepsilon_1\) is the emissivity of the inner sphere and \(\varepsilon_2\) that of the outer sphere.

### Theorem 2 — Threshold \(\Lambda_{\mathrm{thr}} = 8 A x_t/[(3 x_t - 1)(x_t - 3)]\)

Stationary points exist only when \(\Lambda\) is at least a threshold at which the radius ratio \(x_t\) is given in closed form by
\[
x_t = 1 + 2\sqrt{1+\rho}\,\cos\Bigl[\tfrac13\arccos\bigl(1/\sqrt{1+\rho}\bigr)\Bigr],\qquad \rho = c/A,
\]
and this threshold ratio always exceeds \(3\). If \(\Lambda < \Lambda_{\mathrm{thr}}\), then \(J\) has no stationary point and decreases strictly for all \(x > 1\). If \(\Lambda = \Lambda_{\mathrm{thr}}\), then \(x_t\) is the only stationary point, and \(J\) is still strictly decreasing. If \(\Lambda > \Lambda_{\mathrm{thr}}\), then there are two stationary points \(x_{\min} < x_t < x_{\max}\); \(x_{\min}\) is a local minimum and \(x_{\max}\) a local maximum.

### Theorem 3 — Crossover \(x_c = 1 + \sqrt{1+\rho}\)

Because the spherical conduction conductance stays finite as \(x \to \infty\), the infinite-gap limit \(J_\infty = 1 + \Lambda/A\) competes with the local minimum. The local minimum lies below this limit exactly when \(x_{\min} < x_c = 1 + \sqrt{1+\rho}\), which occurs only above a crossover
\[
\Lambda_{\mathrm{cross}} = \frac{2A}{\sqrt{1+\rho}-1} > \Lambda_{\mathrm{thr}}.
\]
For \(\Lambda_{\mathrm{thr}} < \Lambda < \Lambda_{\mathrm{cross}}\), an interior local minimum exists but lies above \(J_\infty\). For \(\Lambda = \Lambda_{\mathrm{cross}}\), \(x_{\min} = x_c\) and \(J(x_c) = J_\infty\). For \(\Lambda > \Lambda_{\mathrm{cross}}\), \(x_{\min}\) is the unique global minimizer of \(J\) on \((1,\infty)\).

### Proposition 2 — Large-\(\Lambda\) expansions

As \(\Lambda \to \infty\),
\[
x_{\min} = 1 + \frac{A+c}{\sqrt{2c}\,\Lambda^{1/2}} + \frac{(3A-c)(A+c)}{4c\Lambda} + O(\Lambda^{-3/2}),
\]
so the optimal gap width scales as \(\Lambda^{-1/2}\). The local maximum grows linearly with \(\Lambda\),
\[
x_{\max} = \frac{2c}{A^2}\Lambda - 2 + O(\Lambda^{-1}).
\]

Numerical checks for an illustrative air-filled gap with inner radius \(50\,\mathrm{mm}\), surface temperatures \(600\,\mathrm{K}\) and \(300\,\mathrm{K}\), \(\varepsilon_1 = 0.9\) and \(\varepsilon_2 = 0.1\) give \(\Lambda = 27.02\) and an optimal outer radius of \(71.38\,\mathrm{mm}\), at which the heat transfer is \(65.91\,\mathrm{W}\), \(67.50\%\) below the infinite-gap limit.

## Abstract

In a stagnant spherical gap between two concentric spheres, conduction through the gas decreases toward a finite limiting conductance as the outer radius grows, whereas the radiative exchange between gray surfaces increases toward a finite limit, so the combined heat transfer can have a finite minimum only under restricted conditions. Within a model of continuum conduction through a transparent stagnant gas and gray, diffuse surfaces held at fixed temperatures, this work writes the heat transfer as a dimensionless function J(x) of the radius ratio x=b/a, the emissivity parameters A=1/ε₁ and c=1/ε₂-1, and a single radiation-to-conduction parameter Λ. Evaluating the derivative of J gives the stationarity condition Λ=(A x²+c)²/[2 c x (x-1)²], whose right-hand side has a minimum, so stationary points exist only when Λ is at least a threshold Λ_thr. In closed form, the threshold radius ratio is x_t=1+2√(1+ρ) cos[1/3 arccos(1/√(1+ρ))] with ρ=c/A, it always exceeds 3, and Λ_thr=8A x_t/[(3x_t-1)(x_t-3)]. The smaller stationary ratio is a local minimum and the larger one a local maximum, and because the spherical conduction conductance stays finite as x→∞, the infinite-gap limit J_∞=1+Λ/A competes with the local minimum. Solving J(x_min)=J_∞ shows that the local minimum lies below this limit exactly when x_min<x_c=1+√(1+ρ), which occurs only above a crossover Λ_cross=2A/(√(1+ρ)-1)>Λ_thr. Examining the three regimes shows that for Λ<Λ_thr the heat transfer decreases monotonically, for Λ_thr<Λ<Λ_cross an interior local minimum exists but lies above J_∞, and only for Λ>Λ_cross is the interior minimum the global minimizer. Numerical checks for an illustrative air-filled gap with inner radius 50 mm, surface temperatures 600 K and 300 K, ε₁=0.9 and ε₂=0.1 give Λ=27.02 and an optimal outer radius of 71.38 mm, at which the heat transfer is 65.91 W, 67.50% below the infinite-gap limit. Given the idealizations of stagnant continuum conduction, a transparent gas, gray diffuse surfaces and fixed surface temperatures, these relations describe the gap-ratio optimum of this spherical model rather than a design rule for a particular spherical enclosure.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 5 tables, 13 Crossref-verified references, and a 505/505 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

Verification: `rerun_check.py` 505/505 PASS, 13 Crossref-verified DOIs, `IWEITSENG` acrostic PASS, GitHub prior-art search PASS, Gemini + IEEE teammate pre-check PASS.

## Citation

TSENG, I-WEI. *Analytical Gap-Ratio Optimum of Concentric Spheres for Minimum Heat Transfer by Combined Conduction and Radiation across a Stagnant Spherical Gap*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25610630](https://doi.org/10.5281/zenodo.25610630)

```bibtex
@misc{tseng2026b256,
  author       = {TSENG, I-WEI},
  title        = {Analytical Gap-Ratio Optimum of Concentric Spheres for Minimum Heat Transfer by Combined Conduction and Radiation across a Stagnant Spherical Gap},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25610630},
  url          = {https://doi.org/10.5281/zenodo.25610630},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25610629. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
