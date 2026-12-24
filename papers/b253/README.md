# Analytical Inner-Radius Optimum of a Concentric Annular Duct with a Uniformly Heated Inner Wall for Minimum Exit Wall Temperature at Fixed Pumping Power

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25603573.svg)](https://doi.org/10.5281/zenodo.25603573)

- **Series:** #265
- **ID:** `b253`
- **Zenodo record:** [https://zenodo.org/records/25603573](https://zenodo.org/records/25603573)
- **DOI:** [10.5281/zenodo.25603573](https://doi.org/10.5281/zenodo.25603573)
- **Concept DOI:** [10.5281/zenodo.25603572](https://doi.org/10.5281/zenodo.25603572)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (206,503 bytes; MD5 `9ce64d374558ae238cbe2b5e039ad5ea`)
- **Keywords:** concentric annular duct, laminar forced convection, optimum radius ratio, fixed pumping power, inner-wall temperature, hydraulic conductance, Nusselt number, stationarity condition, asymptotic analysis, analytical optimization

## Summary

Within an idealized model of fully developed laminar flow of a constant-property Newtonian fluid in a concentric annulus, with a uniformly heated inner wall, an adiabatic outer wall, fixed outer radius, fixed heated length and fixed heat input per unit length, this preprint expresses the exit inner-wall temperature rise above the inlet bulk temperature as the bulk rise plus the fully developed wall-to-bulk difference and derives the inner radius that minimizes that rise at fixed pumping power. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Stationarity condition \(\Lambda = 2R'(\eta)f(\eta)^{3/2}/f'(\eta)\)

A radius ratio \(\eta \in (0,1)\) is a stationary point of the dimensionless objective \(J(\cdot;\Lambda)\) if and only if
\[
\Lambda = \Lambda(\eta) := \frac{2R'(\eta)\,f(\eta)^{3/2}}{f'(\eta)},
\]
where \(f\) is the dimensionless hydraulic conductance, \(R\) is the dimensionless inner-wall-to-bulk resistance and \(\Lambda\) collects the heated length, the outer radius, the fluid properties and the pumping power per unit length. Uniqueness of the stationary point is asserted only numerically, from a scan of \(\Lambda(\eta)\).

### Theorem 2 — Small-\(\Lambda\) limit

As \(\Lambda \to 0\),
\[
1 - \eta^* \sim \left(\frac{315\pi\Lambda}{26\sqrt{3}}\right)^{2/5}.
\]
Small \(\Lambda\) means a short heated length or a large pumping power; the bulk rise is then small, and the optimum moves toward a narrow gap, where the wall-to-bulk resistance is small.

### Theorem 3 — Large-\(\Lambda\) limit

As \(\Lambda \to \infty\),
\[
\eta^* \sim \exp\bigl(-\sqrt{\pi\Lambda} - 3/4\bigr).
\]
Large \(\Lambda\) means a long heated length or a small pumping power. The bulk rise then dominates, and it is reduced by increasing the flow, which favours a wide gap and hence a small inner radius.

### Corollary 1 — Direction of the optimum

Along the numerically verified monotone branch of \(\Lambda(\eta)\), \(\eta^*\) decreases from \(1\) to \(0\) as \(\Lambda\) increases from \(0\) to \(\infty\). The fraction of the minimum exit rise contributed by the bulk-temperature rise increases from \(0.4034\) at \(\Lambda = 10^{-6}\) to \(0.9737\) at \(\Lambda = 100\).

For an illustrative water-cooled annulus with outer radius \(10\,\mathrm{mm}\), heated length \(1\,\mathrm{m}\) and heat input \(100\,\mathrm{W/m}\), solving the stationarity condition gives \(\eta^* = 0.6392\) at a pumping power of \(10^{-4}\,\mathrm{W/m}\) and \(\eta^* = 0.9277\) at \(1\,\mathrm{W/m}\). Examining a design with half the optimal inner radius shows that the exit wall-temperature rise increases by \(74.28\%\) and \(646.47\%\) in these two cases, respectively.

## Abstract

In a concentric annular cooling passage the inner radius sets both the hydraulic conductance and the temperature difference between the heated inner wall and the bulk fluid, so the inner radius that minimizes the exit wall temperature at fixed pumping power is a trade-off rather than an obvious limit. Within a model of fully developed laminar flow of a constant-property Newtonian fluid, with a uniformly heated inner wall, an adiabatic outer wall, fixed outer radius, fixed heated length and fixed heat input per unit length, this work expresses the exit inner-wall temperature rise above the inlet bulk temperature as the bulk rise plus the fully developed wall-to-bulk difference. Evaluating the derivative of the resulting dimensionless objective with respect to the radius ratio η=a/b yields the stationarity condition Λ=2R'(η)f(η)^{3/2}/f'(η), in which f is the dimensionless hydraulic conductance, R is the dimensionless inner-wall-to-bulk resistance and Λ collects the heated length, the outer radius, the fluid properties and the pumping power per unit length. In the limit of small Λ the optimal ratio approaches unity as η*=1−(315πΛ/(26√3))^{2/5}, whereas in the limit of large Λ it approaches zero as η*=exp(−√(πΛ)−3/4). The optimal ratio decreases monotonically with Λ over the computed range, and the fraction of the minimum exit rise contributed by the bulk-temperature rise increases from 0.4034 at Λ=10⁻⁶ to 0.9737 at Λ=100. Solving the stationarity condition for an illustrative water-cooled annulus with outer radius 10 mm, heated length 1 m and heat input 100 W/m gives η*=0.6392 at a pumping power of 10⁻⁴ W/m and η*=0.9277 at 1 W/m. Examining a design with half the optimal inner radius shows that the exit wall-temperature rise increases by 74.28% and 646.47% in these two cases, respectively. Numerical checks by direct minimization, by the stationarity residual, by quadrature of the velocity profile and by comparison with published fully developed Nusselt numbers confirm the closed forms, the optima and the asymptotic coefficients. Given the idealizations of fully developed laminar flow, constant properties, negligible axial conduction and negligible thermal entrance effects, these relations describe the inner-radius optimum of this model rather than a design rule for a particular heat exchanger.

## Disclosure

All derivations and numerical verifications are based on an idealized CPU-only Python model of fully developed laminar flow in a concentric annular duct with a uniformly heated inner wall and an adiabatic outer wall; no experiment, device fabrication, or measurement is claimed. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Inner-Radius Optimum of a Concentric Annular Duct with a Uniformly Heated Inner Wall for Minimum Exit Wall Temperature at Fixed Pumping Power*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25603573](https://doi.org/10.5281/zenodo.25603573)
