# Analytical Plating-Onset, Diffusion-Induced Fracture, Multi-Stage Protocol Suboptimality, and Electro-Thermal Preheating Bounds for Lithium-Ion Battery Fast Charging

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25584359.svg)](https://doi.org/10.5281/zenodo.25584359)

- **Zenodo record:** [https://zenodo.org/records/25584359](https://zenodo.org/records/25584359)
- **DOI:** [10.5281/zenodo.25584359](https://doi.org/10.5281/zenodo.25584359)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (267,571 bytes; MD5 `754f8da1f6d9ec7a819da55abc062950`)

## Summary

Within an idealized spherical single-particle electrochemical, linear-elastic mechanical, and lumped Arrhenius thermal framework, this preprint derives five analytical theorems for lithium-ion battery fast charging. The bounds cover plating-onset and Dirichlet minimum-time limits, diffusion-induced fracture ceilings, multi-stage constant-current (MSCC) protocol suboptimality, electro-thermal Semenov stability and preheating, and SEI thermal-transient fade. All results are analytical or CPU-based Python models; no cell fabrication, electrochemical cycling, or calorimetry measurement is claimed.

### Theorem 1 — Plating-onset time and Dirichlet minimum-time bounds

Spherical Fickian solid diffusion coupled with Butler–Volmer kinetics yields an implicit constant-current plating-onset time \(\tau_{\mathrm{pl}}(u_0)\) that bridges short-time Cottrell scaling and the quasi-steady regime. The full-charge constant-current ceiling is \(u_{\mathrm{cc}}^*\) (3.22 C for a representative 5 µm graphite particle at 25 °C). Any admissible profile that keeps anode surface stoichiometry at or below \(\theta_{\max}\) is strictly lower-bounded by the Dirichlet minimum time \(T_{\min}^{\infty}\), which is enclosed by a two-sided closed-form bracket within 0.17%.

### Theorem 2 — 3:1 stress ratio and parameter-independent constant \(M_{\mathrm{cen}}^* = 0.578361\)

As a direct consequence of classical quasi-steady spherical diffusion-induced stress theory, anode center hydrostatic tensile stress during intercalation and cathode surface tangential stress during deintercalation stand in a 3:1 ratio. A dimensionless plating-versus-fracture crossover number \(\Pi_{\mathrm{pf}}\) identifies which ceiling binds. The Dirichlet center-deficit function attains a unique parameter-independent maximum \(M_{\mathrm{cen}}^* = 0.578361\) at \(\tau_{\mathrm{cen}}^* = 0.057420\). That constant bounds the peak center deficit of every charging profile whose anode surface stoichiometry is nondecreasing and never exceeds \(\theta_{\max}\), and therefore yields a rate-independent center-fracture immunity criterion for this surface-tracking class.

### Theorem 3 — AM-GM MSCC equal-duration geometric-step law

In the quasi-steady diffusion regime, the arithmetic–geometric mean inequality shows that equal stage durations \(\Delta\tau_k^* = (1/15)(\varepsilon^{-1/M}-1)\) and geometric current steps \(u_k^* = 5(\theta_{\max}-\theta_0)\varepsilon^{k/M}\) uniquely minimize \(M\)-stage constant-current charging time, with an \(O(1/M)\) suboptimality gap relative to the continuous quasi-steady limit. Full-PDE MSCC optimization within the idealized single-particle model confirms that three to five stages remove 86% to 94% of the single-stage charging-time excess over the continuous Dirichlet limit.

### Theorem 4 — Semenov thermal-stability boundary \(2 E_{a,d} > E_{a,r}\) and preheating law

Under idealized plating-boundary-tracking heat generation, Joule heating has effective activation energy \(2 E_{a,d} - E_{a,r}\). Plating-boundary-tracking fast charging therefore exhibits positive thermal feedback whenever \(2 E_{a,d} > E_{a,r}\). The classical Semenov tangency temperature \(T_c\) and critical cooling conductance \((hA)_{\mathrm{crit}}\) (1.132 W/K at 25 °C for a 5 Ah cell) mark the stability boundary. Cold-ambient preheating followed by diffusion-limited charging has a strictly convex total-time law; for a −10 °C start, the reported optima cut charging time by 5.25× to 14.87×.

### Theorem 5 — SEI thermal-transient threshold \(c_{\mathrm{tr,crit}}\)

Arrhenius SEI growth competing with diffusion-limited charging duration yields the activation-energy crossover \(E_{a,\mathrm{sei}} < p E_{a,d}\) and a closed-form critical thermal-transient exposure coefficient \(c_{\mathrm{tr,crit}}\). Below that threshold, elevated-temperature charging reduces per-charge SEI fade and attains a unique interior optimum \(T_{\mathrm{sei}}^*\) (35.27 °C at \(c_{\mathrm{tr}} = 4.0\) s/K). Slower cooling, or parabolic early-life SEI kinetics (\(p = 0.5\)), invert the trend so that heating increases fade.

## Citation

TSENG, I-WEI. *Analytical Plating-Onset, Diffusion-Induced Fracture, Multi-Stage Protocol Suboptimality, and Electro-Thermal Preheating Bounds for Lithium-Ion Battery Fast Charging*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25584359](https://doi.org/10.5281/zenodo.25584359)
