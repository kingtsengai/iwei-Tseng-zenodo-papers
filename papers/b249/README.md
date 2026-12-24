# Analytical Lamination-Thickness Optimum of Laminated Magnetic Cores with a Fixed Insulation Coating and the Stacking-Factor Loss Penalty

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25592005.svg)](https://doi.org/10.5281/zenodo.25592005)

- **Series:** #261
- **ID:** `b249`
- **Zenodo record:** [https://zenodo.org/records/25592005](https://zenodo.org/records/25592005)
- **DOI:** [10.5281/zenodo.25592005](https://doi.org/10.5281/zenodo.25592005)
- **Concept DOI:** [10.5281/zenodo.25592004](https://doi.org/10.5281/zenodo.25592004)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (203,452 bytes; MD5 `8b05c0fff18bc771fd9545a4cfc422c4`)
- **Keywords:** laminated magnetic core, lamination thickness, stacking factor, insulation coating, eddy-current loss, hysteresis loss, skin effect, silicon steel, analytical optimization, core loss

## Summary

Within an idealized linear classical-loss model of a laminated magnetic core with sinusoidal excitation, a fixed insulation thickness per lamination, Steinmetz hysteresis and the classical eddy-current loss including its skin-effect factor, this preprint derives the stack loss as an explicit function of the dimensionless thickness \(x = d/\delta\) and the lamination thickness that minimizes that loss. All results are analytical or CPU-based Python models; no laminated core fabrication, magnetic measurement, or hardware validation is claimed.

### Theorem 1 — Stack-loss function and stationarity condition

The total loss per unit stack volume is
\[
P(x) = A\,G(x) + K_h\left(\frac{x+1}{x}\right)^{\alpha-1},\qquad G(x) = x(x+1)F(sx),
\]
where \(A\) and \(K_h\) are the eddy-current and hysteresis coefficients and \(F\) is the skin-effect factor. Every interior stationary point \(x^* > 0\) satisfies
\[
\frac{A\,x^\alpha G'(x)}{K_h(\alpha-1)(x+1)^{\alpha-2}} = 1,
\]
with \(G'(x) = (2x+1)F(sx) + sx(x+1)F'(sx)\). Equivalently, \(A x^\alpha G'(x) = K_h(\alpha-1)(x+1)^{\alpha-2}\).

### Corollary 1 — Low-frequency cubic \(2x^3 + x^2 = K_h/A\)

If the skin effect is neglected (\(s = 0\)) and the hysteresis is quadratic (\(\alpha = 2\)), the stationarity condition reduces to the cubic equation \(2x^3 + x^2 = K_h/A\), whose right-hand side equals \(6\rho k_h/(\pi^2 f \delta^2)\) and is independent of the stack-average flux density. Within this limit the optimal lamination thickness therefore does not depend on the stack-average flux density.

### Theorem 2 — Existence and uniqueness in the low-frequency model

For \(s = 0\) and \(\alpha > 1\), the stack-loss function \(P\) has precisely one critical point \(x^* > 0\), which is a global minimum. Moreover \(P(x) \to \infty\) as \(x \to 0^+\) and as \(x \to \infty\). When the skin effect is retained, uniqueness is asserted only for the parameter range examined numerically, where a single root was found in every case.

### Theorem 3 — Asymptotics and loss sharing

For \(s = 0\), \(\alpha = 2\) and \(\Lambda = K_h/A\), the cubic root satisfies \(x^* < (\Lambda/2)^{1/3}\) and \(x^* = (\Lambda/2)^{1/3}\bigl[1 - \tfrac16(2/\Lambda)^{1/3} + O(\Lambda^{-2/3})\bigr]\) as \(\Lambda \to \infty\), while \(x^* \sim \sqrt{\Lambda}\) as \(\Lambda \to 0\). At the optimum the eddy-current share of the total loss is \(1/[2(x^*+1)]\). Under the same hypotheses, if \(K_h/A \to \infty\) then \(d^* \sim (3\rho k_h \delta/(\pi^2 f))^{1/3}\), so the optimal steel thickness grows as the cube root of the insulation thickness and decreases as the cube root of the frequency.

For an illustrative non-oriented silicon-steel stack with \(\rho = 0.50\,\mu\Omega\cdot\mathrm{m}\), \(\mu_r = 4000\), \(\delta = 5\,\mu\mathrm{m}\) and quadratic hysteresis of \(1.0\,\mathrm{W/kg}\) at \(50\,\mathrm{Hz}\) and \(1.5\,\mathrm{T}\), solving the stationarity condition gives \(d^* = 0.1003\,\mathrm{mm}\) at \(50\,\mathrm{Hz}\), \(0.0364\,\mathrm{mm}\) at \(1\,\mathrm{kHz}\) and \(0.0129\,\mathrm{mm}\) at \(20\,\mathrm{kHz}\), in agreement with direct bounded minimization. At \(50\,\mathrm{Hz}\), \(d = 0.35\,\mathrm{mm}\) increases the stack loss by \(22.3\%\) and \(d = 0.50\,\mathrm{mm}\) by \(50.7\%\) relative to the optimum.

## Abstract

Insulation coatings of fixed thickness reduce the stacking factor of a laminated magnetic core when the steel sheets are made thinner, so the flux density in the steel rises and the total core loss per unit stack volume need not decrease monotonically as the lamination thickness is reduced. Within a linear model with sinusoidal excitation, a fixed insulation thickness per lamination, Steinmetz hysteresis and the classical eddy-current loss including its skin-effect factor, this work derives the stack loss as an explicit function of the dimensionless thickness x = d/δ. Evaluating the derivative of that loss gives the stationarity condition A x^α G′(x) = K_h(α−1)(x+1)^(α−2), where G(x) = x(x+1)F(sx), A and K_h are the eddy-current and hysteresis coefficients, and F is the skin-effect factor. In the low-frequency limit with quadratic hysteresis, the stationarity condition reduces to the cubic equation 2x³ + x² = K_h/A, whose positive root is unique and independent of the stack-average flux density. The skin-effect form of the same condition retains the derivative of F and stays close to the cubic root while the optimal thickness is well below the skin depth. Solving the stationarity condition for an illustrative non-oriented silicon-steel stack with ρ = 0.50 μΩ·m, μ_r = 4000, δ = 5 μm and quadratic hysteresis of 1.0 W/kg at 50 Hz and 1.5 T gives d* = 0.1003 mm at 50 Hz, 0.0364 mm at 1 kHz and 0.0129 mm at 20 kHz, in agreement with direct bounded minimization. Examining non-optimal thicknesses at 50 Hz shows that d = 0.35 mm increases the stack loss by 22.3% and d = 0.50 mm by 50.7% relative to the optimum, within the idealized model. Numerical checks with the closed-form skin-effect factor, an independent time-domain integration of the one-dimensional diffusion equation, and direct minimization confirm the loss formula and the stationarity roots to the stated tolerances. Given the idealized assumptions of linear permeability, thickness-independent material coefficients and a fixed coating thickness, these relations provide transparent design estimates rather than a substitute for measured loss curves of commercial laminations.

## Disclosure

All derivations and numerical verifications are based on an idealized CPU-only classical loss model of laminated magnetic cores in Python; no laminated core fabrication, magnetic measurement, or hardware validation is claimed. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Lamination-Thickness Optimum of Laminated Magnetic Cores with a Fixed Insulation Coating and the Stacking-Factor Loss Penalty*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25592005](https://doi.org/10.5281/zenodo.25592005)
