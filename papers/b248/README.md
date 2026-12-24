# Analytical Porosity Optimum of Porous Supercapacitor Electrodes under Galvanostatic Discharge in the Finite Transmission-Line Model

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25590719.svg)](https://doi.org/10.5281/zenodo.25590719)

- **Series:** #260
- **ID:** `b248`
- **Zenodo record:** [https://zenodo.org/records/25590719](https://zenodo.org/records/25590719)
- **DOI:** [10.5281/zenodo.25590719](https://doi.org/10.5281/zenodo.25590719)
- **Concept DOI:** [10.5281/zenodo.25590718](https://doi.org/10.5281/zenodo.25590718)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (211,179 bytes; MD5 `b01f61cbc9013e13354e364b6de24cd9`)
- **Keywords:** supercapacitor, porous electrode, electrode porosity, transmission-line model, de Levie model, galvanostatic discharge, delivered energy, Bruggeman relation, analytical optimization, electric double-layer capacitor

## Summary

Within an idealized finite de Levie transmission-line model of a symmetric porous-electrode cell discharged at constant current density from an initial voltage to a cutoff voltage, this preprint derives a closed-form delivered energy and the porosity that maximizes that energy. All results are analytical or CPU-based Python models; no supercapacitor cell fabrication, electrochemical measurement, or hardware validation is claimed.

### Theorem 1 — Closed-form delivered energy

For a galvanostatic discharge of the symmetric finite transmission-line cell from \(V_0\) to \(V_{\min}\), the delivered energy per footprint area is
\[
E = \frac{c L U}{2}\left[(U + V_{\min})\frac{\theta_e}{f(\theta_e)} - U\frac{F(\theta_e)}{f(\theta_e)^2}\right],
\]
where \(U = V_0 - V_{\min} - I R_s\), \(\theta_e\) is defined by \(f(\theta_e) = U/(2 I r L)\), and \(f\), \(F\) are the classical cosine-eigenexpansion functions of the finite transmission line.

### Theorem 2 — Porosity stationarity condition \(m(1-\varepsilon^*)Q(\theta_e^*)/\varepsilon^* = 1\)

At fixed thickness \(L\) and current density \(I\), a porosity \(\varepsilon^* \in (0,1)\) at which \(E\) is stationary satisfies
\[
\frac{m(1-\varepsilon^*)}{\varepsilon^*}Q(\theta_e^*) = 1,
\]
where \(Q\) is an explicit ratio of the transmission-line functions \(f\), \(f'\) and \(F\), \(m\) is the Bruggeman exponent, and \(\theta_e^*\) is the dimensionless discharge duration at the optimum. Equivalently, \(\varepsilon^* = m Q(\theta_e^*)/(1 + m Q(\theta_e^*))\).

### Theorem 3 — Semi-infinite limit \(\varepsilon^*_{\infty} = m/(m+1)\) and slow-discharge approximation

In the semi-infinite regime of thick electrodes or short discharges, \(Q(\theta_e) \to 1\), so the optimal porosity tends to \(m/(m+1)\), independent of thickness, current density, voltage window, bulk conductivity, and solid-limit capacitance. The long-time expansion of the same ratio yields a slow-discharge algebraic approximation of the stationarity condition, which remains accurate while the dimensionless discharge duration is not small.

### Proposition 1 — Thickness dependence of areal energy

At fixed current density and fixed porosity, the areal delivered energy \(E(L)\) increases with electrode thickness and saturates at the semi-infinite value \(E_{\infty}\), which is independent of \(L\). For areal energy the interior design optimum therefore lies in the porosity rather than in the thickness, while the volumetric energy density \(E/(2L)\) decreases for large \(L\).

For an illustrative electrode with \(\kappa_0 = 100\,\mathrm{S/m}\), \(c_{\max} = 10^8\,\mathrm{F/m^3}\) and \(m = 1.5\), solving the stationarity condition at \(L = 100\,\mu\mathrm{m}\) and \(I = 3\,\mathrm{A/cm^2}\) gives \(\varepsilon^* = 0.2775\), \(\theta_e^* = 1.494\), and \(E^* = 3683\,\mathrm{J/m^2}\), in agreement with direct bounded minimization. At the same thickness and current, \(\varepsilon = 0.1\) loses 54.5% of the delivered energy and \(\varepsilon = 0.6\) loses 34.6%.

## Abstract

Increasing the porosity of a porous supercapacitor electrode lowers the volumetric double-layer capacitance but also lowers the ionic resistance of the pore electrolyte, so the porosity that maximizes the energy delivered during a galvanostatic discharge is not obvious from either effect alone. Within the finite de Levie transmission-line model of a symmetric cell discharged at constant current density from an initial voltage to a cutoff voltage, this work derives a closed-form series expression for the delivered energy per footprint area. Evaluating the logarithmic derivative of that energy with respect to porosity gives the stationarity condition m(1−ε*)Q(θ_e*)/ε* = 1, where Q is an explicit ratio of the transmission-line functions f, f′ and F, m is the Bruggeman exponent, and θ_e* is the dimensionless discharge duration at the optimum. In the semi-infinite limit of thick electrodes or short discharges, the ratio Q equals one, so the optimal porosity tends to m/(m+1), independent of thickness, current density, and voltage window. The long-time expansion of the same ratio yields a slow-discharge algebraic approximation of the stationarity condition, which remains accurate while the dimensionless discharge duration is not small. Solving the stationarity condition for an illustrative electrode with κ_0 = 100 S/m, c_max = 10^8 F/m³ and m = 1.5 gives, at L = 100 μm and I = 3 A/cm², ε* = 0.2775, θ_e* = 1.494, and E* = 3683 J/m², in agreement with direct bounded minimization. Examining non-optimal porosities at the same thickness and current shows that ε = 0.1 loses 54.5% of the delivered energy and ε = 0.6 loses 34.6%. Numerical checks with the cosine eigenexpansion, an independent finite-volume time integration of the transmission-line equation, and direct optimization confirm the closed-form energy and the stationarity roots to the stated tolerances. Given the idealized assumptions of negligible electronic resistance, constant capacitance, and a Bruggeman porosity law, these relations provide transparent design estimates rather than a substitute for concentrated-solution or experimental electrode characterization.

## Disclosure

All derivations and numerical verifications are based on an idealized CPU-only finite transmission-line model of porous supercapacitor electrodes in Python; no supercapacitor cell fabrication, electrochemical measurement, or hardware validation is claimed. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Porosity Optimum of Porous Supercapacitor Electrodes under Galvanostatic Discharge in the Finite Transmission-Line Model*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25590719](https://doi.org/10.5281/zenodo.25590719)
