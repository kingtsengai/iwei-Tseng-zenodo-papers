# Analytical Optimum Placement of a Floating Radiation Shield Between Concentric Cylinders under Combined Stagnant-Gas Conduction and Surface Radiation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25609321.svg)](https://doi.org/10.5281/zenodo.25609321)

- **Series:** #267
- **ID:** `b255`
- **Zenodo record:** [https://zenodo.org/records/25609321](https://zenodo.org/records/25609321)
- **DOI:** [10.5281/zenodo.25609321](https://doi.org/10.5281/zenodo.25609321)
- **Concept DOI:** [10.5281/zenodo.25609320](https://doi.org/10.5281/zenodo.25609320)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (291,530 bytes; MD5 `8d8b102a65b306f169a71dd0ba00a713`)
- **Keywords:** floating radiation shield, concentric cylinders, combined conduction and radiation, annular gap insulation, optimal shield placement, stagnant gas conduction, gray diffuse radiation, square-root boundary layer, bimodal optimization, thermal radiation heat transfer

## Summary

Within an idealized steady model of continuum conduction through a stagnant transparent gas between two long concentric cylinders with gray, diffuse surfaces held at fixed wall temperatures \(T_1 > T_2\), this preprint writes the dimensionless heat transfer per unit length as an implicit function \(J(x)\) of the shield radius ratio \(x = r_s/a\) in \((1, R)\), where \(R = b/a\) is the outer-to-inner radius ratio and \(\Lambda = a\sigma T_2^3/k\) is the radiation-to-conduction parameter, and derives the radial placement that minimizes that heat transfer. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Unconditional outer-wall positivity \(J'(R^-) > 0\)

As \(x \to R^-\), the derivative of the equilibrium heat transfer satisfies
\[
J'(R^-) = \frac{\Lambda(\tau_1-1)}{R D_1(R)\ln R}\left[P_0 + 4 + \frac{(4\Lambda + c_{si}/R)P_0\ln R}{D_1(R)}\right] > 0
\]
for all \(R > 1\), \(\Lambda > 0\), \(\tau_1 > 1\), and all emissivities \(\varepsilon_1, \varepsilon_{si}, \varepsilon_{so}, \varepsilon_2 \in (0,1]\). Consequently, \(x = R\) can never be a local minimum of \(J(x)\): detaching the shield inward from the outer cylinder always reduces heat transfer.

### Theorem 2 — Inner-wall slope reversal and harmful placement threshold

As \(x \to 1^+\), the derivative of the equilibrium heat transfer satisfies
\[
J'(1^+) = \frac{\Lambda(\tau_1-1)}{D_2(1)\ln R}\left[\frac{P_0\ln R}{\varepsilon_{so}D_2(1)} - (P_0 + 4\tau_1^3) - \frac{4\Lambda\tau_1^3 P_0\ln R}{D_2(1)}\right].
\]
Define the temperature factor \(F(\tau_1) = 1 + 4\tau_1^3/P_0 \in (2,5)\) and let \(R_{\mathrm{crit}}(\tau_1,\varepsilon_{so},\varepsilon_2) > e^2\) be the unique root \(R > 1\) of
\[
\ln R = F(\tau_1)\left(1 + \frac{\varepsilon_{so}c_2}{R}\right),\qquad F(\tau_1) = 1 + \frac{4\tau_1^3}{\tau_1^3 + \tau_1^2 + \tau_1 + 1}.
\]
If \(R \le R_{\mathrm{crit}}(\tau_1,\varepsilon_{so},\varepsilon_2)\), then \(J'(1^+) < 0\) for every \(\Lambda > 0\); combined with Theorem 1, \(J(x)\) admits at least one interior local minimum in \((1, R)\). If \(R > R_{\mathrm{crit}}(\tau_1,\varepsilon_{so},\varepsilon_2)\), then \(J'(1^+) > 0\) if and only if \(0 < \Lambda < \Lambda_{\mathrm{crit}}\), where
\[
\Lambda_{\mathrm{crit}} = \frac{1}{4\tau_1^3\varepsilon_{so}}\left[1 - \frac{F(\tau_1)(1 + \varepsilon_{so}c_2/R)}{\ln R}\right] > 0.
\]
In this regime, \(x = 1^+\) is a local minimum of \(J(x)\) and there exists an inner-wall harmful placement zone \((1, x_h)\) on which \(J(x) > J(1^+)\). Both \(R_{\mathrm{crit}}\) and \(\Lambda_{\mathrm{crit}}\) depend solely on \((\tau_1,\varepsilon_{so},\varepsilon_2)\) and are independent of the inner-gap emissivities \(\varepsilon_1\) and \(\varepsilon_{si}\).

### Theorem 3 — Small-\(\Lambda\) expansion and first-order radiative functional \(J_1(x)\)

As \(\Lambda \to 0^+\) with \(x \in (1, R)\) fixed, the equilibrium shield temperature and heat transfer expand as \(\tau_s(x) = \tau_s^{(0)}(x) + O(\Lambda)\) and \(J(x) = (\tau_1-1)/\ln R + \Lambda J_1(x) + O(\Lambda^2)\), where
\[
\tau_s^{(0)}(x) = \tau_1 - (\tau_1-1)\frac{\ln x}{\ln R},\qquad
J_1(x) = \frac{\tau_1-1}{(\ln R)^2}\left[\frac{P_1(\tau_s^{(0)}(x))(\ln x)^2}{D_1(x)} + \frac{x P_2(\tau_s^{(0)}(x))(\ln(R/x))^2}{D_2(x)}\right].
\]
Any non-degenerate minimizer \(x_{\min}^{(0)}\) of \(J_1(x)\) on \((1, R)\) is the \(\Lambda \to 0^+\) limit of an optimal shield radius \(x_{\min}(\Lambda) = x_{\min}^{(0)} + O(\Lambda)\), and \(J_1'(1^+) > 0\) if and only if \(R > R_{\mathrm{crit}}(\tau_1,\varepsilon_{so},\varepsilon_2)\).

### Theorem 4 — Large-\(\Lambda\) square-root boundary layer

As \(\Lambda \to \infty\) with \((R, \tau_1, \varepsilon_1, \varepsilon_{si}, \varepsilon_{so}, \varepsilon_2)\) fixed, the inner optimal shield radius approaches unity through a square-root boundary layer
\[
\ln x_{\min}(\Lambda) = \frac{C_\infty}{\sqrt{\Lambda}} + O(\Lambda^{-1}),\qquad
C_\infty = \sqrt{\frac{D_1(1)\bigl(D_1(1)+D_2(1)\bigr)(\tau_1-\tau_{s,0})}{(\tau_1^4-1)\bigl(1/\varepsilon_{si}+1/\varepsilon_{so}-1\bigr)}},
\]
where \(\tau_{s,0}\) is the vacuum-shielded equilibrium temperature. At this optimal placement, the residual excess heat transfer above the ideal vacuum-shielded limit \(J_{\mathrm{vac}} = \Lambda(\tau_1^4-1)/(D_1(1)+D_2(1))\) scales as \(O(\sqrt{\Lambda})\):
\[
J(x_{\min}) - J_{\mathrm{vac}} = K_{\mathrm{excess}}\sqrt{\Lambda} + O(1).
\]

### Proposition 2 — Four generic extremum topologies

Across the seven-parameter space \((R, \Lambda, \tau_1, \varepsilon_1, \varepsilon_{si}, \varepsilon_{so}, \varepsilon_2)\), \(J(x)\) exhibits four generic interior extremum topologies: unimodal \((1,0)\), harmful-zone \((1,1)\), strictly increasing \((0,0)\), and bimodal \((2,1)\). In the bimodal regime, two competing interior local minima are separated by an interior area-growth maximum, and the global minimizer can jump discontinuously between them.

Examining a representative bimodal configuration at \(R = 20\) and \(\tau_1 = 1.5\) shows a discontinuous global-optimum jump at \(\Lambda_{\mathrm{jump}} = 0.7147\), where the global minimizer shifts from \(x_{\min} = 12.8908\) to \(x_{\min} = 1.8194\) at equal heat transfer \(J = 0.300083\). Numerical checks on an illustrative air-filled annulus with \(a = 10\,\mathrm{mm}\), \(b = 50\,\mathrm{mm}\), \(T_1 = 600\,\mathrm{K}\), \(T_2 = 300\,\mathrm{K}\) and low-emissivity shield faces \(\varepsilon_{si} = \varepsilon_{so} = 0.05\) place the optimum at \(r_s = 14.19\,\mathrm{mm}\), reducing heat loss by \(84.07\%\) relative to an unshielded gap while arithmetic-midpoint and geometric-mean placements incur \(30.13\%\) and \(10.52\%\) penalties, respectively.

## Abstract

In an annular gap between two long concentric cylinders filled with a stagnant transparent gas, a thin floating radiation shield decouples radiative exchange across the inner and outer sub-annuli while leaving pure continuum conduction unchanged, so its optimal radial position arises solely from conduction-radiation coupling. Within an idealized steady model of continuum gas conduction and gray diffuse surface radiation at fixed wall temperatures T₁ > T₂, this work writes the dimensionless heat transfer per unit length J(x) as an implicit function of the shield radius ratio x = r_s/a in (1, R), where R = b/a is the outer-to-inner radius ratio and Λ = a σ T₂³ / k is the radiation-to-conduction parameter. Evaluating the implicit equilibrium derivative along the floating-shield energy balance yields closed-form endpoint slopes J'(R⁻) and J'(1⁺), proving that J'(R⁻) > 0 unconditionally so that moving the shield inward from the outer wall always lowers heat transfer. In contrast, the inner-wall slope J'(1⁺) reverses sign and becomes positive whenever R exceeds a geometric threshold R_crit(τ₁, ε_so, ε₂) ≥ e² and Λ falls below a closed-form threshold Λ_crit, creating a near-wall harmful placement zone in which inserting a shield close to the inner cylinder increases total heat transfer above J(1⁺). Taking the conduction-dominated limit Λ → 0⁺ reduces the placement problem to minimizing an explicit first-order radiative functional J₁(x), whereas the radiation-dominated limit Λ → ∞ drives the optimal shield into a square-root boundary layer ln(x_min) = C_∞ / √Λ + O(Λ⁻¹) with a closed-form coefficient C_∞ and an O(√Λ) residual conduction penalty. Scanning the parameter space reveals four generic interior extremum topologies, including a bimodal regime with two competing interior local minima separated by an area-growth maximum. Examining a representative bimodal configuration at R = 20 and τ₁ = 1.5 shows a discontinuous global-optimum jump at Λ_jump = 0.7147, where the global minimizer shifts from x_min = 12.8908 to x_min = 1.8194 at equal heat transfer J = 0.300083. Numerical checks on an illustrative air-filled annulus with a = 10 mm, b = 50 mm, T₁ = 600 K, T₂ = 300 K and low-emissivity shield faces ε_si = ε_so = 0.05 place the optimum at r_s = 14.19 mm, reducing heat loss by 84.07% relative to an unshielded gap while arithmetic-midpoint and geometric-mean placements incur 30.13% and 10.52% penalties, respectively. Given the idealizations of stagnant continuum conduction, a transparent gas, gray diffuse surfaces and an isothermal zero-thickness shield, these analytical laws characterize the coupled placement optimum of this model rather than an experimental device.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 6 tables, 14 Crossref-verified references, and a 74/74 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Optimum Placement of a Floating Radiation Shield Between Concentric Cylinders under Combined Stagnant-Gas Conduction and Surface Radiation*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25609321](https://doi.org/10.5281/zenodo.25609321)
