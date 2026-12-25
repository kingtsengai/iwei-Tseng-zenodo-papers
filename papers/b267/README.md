# Analytical Mean-Diameter Optimum of a Single-Start Square-Threaded Power Screw for Maximum Axial Load under Raising-Torque and Core-Stress Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25619677.svg)](https://doi.org/10.5281/zenodo.25619677)

- **Series:** #279
- **ID:** `b267`
- **Zenodo record:** [https://zenodo.org/records/25619677](https://zenodo.org/records/25619677)
- **DOI:** [10.5281/zenodo.25619677](https://doi.org/10.5281/zenodo.25619677)
- **Concept DOI:** [10.5281/zenodo.25619676](https://doi.org/10.5281/zenodo.25619676)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (953,715 bytes; MD5 `ad3263f69996343a438166abbcf51343`)
- **Keywords:** power screw, screw jack, mean diameter, square thread, raising torque, core compressive stress, collar friction, transition diameter, analytical optimization, machine elements

## Summary

Within an idealized model of a single-start square-threaded power screw, this preprint determines the mean diameter \(d\) that maximizes the axial load when the raising torque is limited by \(T_a\), the core compressive stress is limited by \(\sigma_a\), and the diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The diameter-to-lead ratio is \(u=d/l\), the dimensionless torque limit is \(\Omega=8T_a/(\sigma_a\pi l^{3})\), and the collar parameter is \(\kappa=\mu_c\lambda_c\). With \(A=1-\kappa\mu\) and \(B=\pi(\mu+\kappa)\), the normalized branches are \(w_S(u)=(u-1/2)^{2}\) and \(w_T(u)=\Omega(\pi u-\mu)/[u(A+Bu)]\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Core-stress branch

The core-stress branch \(w_S(u)=(u-1/2)^{2}\) is strictly increasing on \([1/2,\infty)\). A larger mean diameter gives a larger core area, so the axial load allowed by the core-stress limit increases.

### Lemma 2 — Torque-limited branch

Let \(\mu>0\), \(\kappa\ge 0\) and \(\kappa\mu<1\). The torque-limited branch \(w_T\) has a single maximum on \(u>\mu/\pi\), at
\[
u_p=\frac{1}{\pi}\left[\mu+\sqrt{\mu^{2}+\frac{\mu(1-\kappa\mu)}{\mu+\kappa}}\right].
\]
It is strictly increasing on \((\mu/\pi,u_p]\) and strictly decreasing on \([u_p,\infty)\). Moreover \(u_p\) decreases as \(\kappa\) increases, and, when \(\kappa=0\), \(u_p\le 1/2\) if and only if \(\mu\le\pi/4-1/\pi\approx 0.4671\). For ordinary friction coefficients the peak is therefore not geometrically feasible, and the torque-limited load decreases with the mean diameter on the feasible range.

### Lemma 3 — Branch crossing

Let \(\mu>0\), \(\kappa\ge 0\), \(\kappa\mu<1\), \(\Omega>0\) and \(\mu<\pi/2\). The ratio \(w_T(u)/w_S(u)\) is strictly decreasing on \((1/2,\infty)\). There is a unique \(u_t>1/2\) such that \(w_S(u_t)=w_T(u_t)\), with \(w_S<w_T\) for \(1/2<u<u_t\) and \(w_S>w_T\) for \(u>u_t\). The core-stress limit therefore binds for \(u\le u_t\) and the torque limit binds for \(u\ge u_t\). The transition \(u_t\) is the unique root greater than \(1/2\) of the quartic
\[
u(A+Bu)\left(u-\frac12\right)^{2}-\Omega(\pi u-\mu)=0.
\]

### Theorem 1 — Shape of the lower envelope

Let \(\mu>0\), \(\kappa\ge 0\), \(\kappa\mu<1\), \(\Omega>0\) and \(\mu<\pi/2\). On \((1/2,\infty)\) the normalized load \(w(u)=\min\bigl(w_S(u),w_T(u)\bigr)\) is strictly increasing on \((1/2,m]\) and strictly decreasing on \([m,\infty)\), where \(m=\max(u_p,u_t)\). Its maximum is attained only at \(u=m\). If \(u_p\le 1/2\), then \(m=u_t\). On an admissible interval \([u_{\mathrm{lo}},u_{\mathrm{hi}}]\), the maximizer is
\[
u^{*}=\operatorname{median}(u_{\mathrm{lo}},m,u_{\mathrm{hi}}),
\]
and \(d^{*}=l u^{*}\). When \(u_p\le 1/2\), the interior candidate is the transition \(u_t\).

### Proposition 1 — Dependence on the torque limit

The transition \(u_t\) is strictly increasing in \(\Omega\), and therefore in the allowable torque \(T_a\). If \(u_p\le 1/2\), an interior optimum \(u^{*}=u_t\) increases with \(T_a\) until it reaches the upper bound. Increasing \(\sigma_a\) or \(l\) decreases \(\Omega\) and moves an interior transition toward a smaller diameter-to-lead ratio.

### Proposition 2 — Collar friction and diameter error

The collar parameter \(\kappa=\mu_c\lambda_c\) enters only the torque-limited branch. Increasing \(\kappa\) lowers \(w_T\) at every \(u\) and moves an interior transition toward a smaller diameter. The same holds for the thread friction coefficient \(\mu\). If the diameter differs from \(d^{*}\), the load ratio \(W/W^{*}\) follows the lower envelope. Near an interior transition the envelope has a corner, because the active branch changes from the core-stress branch to the torque-limited branch. A decrease of the diameter follows the core-stress branch, which falls toward zero as \(u\) approaches \(1/2\), and an increase follows the torque-limited branch, so the loss is not symmetric.

Numerical maximization over the mean diameter for a range of torque limits, friction coefficients and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Over 3000 random cases, the analytical optimum never fell short of the numerical maximum. In case A, with \(l=10\,\mathrm{mm}\), \(\sigma_a=60\,\mathrm{MPa}\), \(\mu=0.12\), \(\kappa=0.15\), \(T_a=8\,\mathrm{N\,m}\) and bounds \([1.4,3.2]\), one has \(u_t=1.2163\) and \(u^{*}=1.4\), giving \(d^{*}=14.000\,\mathrm{mm}\) and an axial load of \(2253.7\,\mathrm{N}\). In case B, with \(T_a=40\,\mathrm{N\,m}\), the optimum is the transition \(u^{*}=1.9159\), \(d^{*}=19.159\,\mathrm{mm}\), the load is \(9447.7\,\mathrm{N}\), and \(u=2.4\) gives \(8195.7\,\mathrm{N}\), about \(86.7\%\) of the optimum.

## Abstract

In a power screw, the mean diameter sets the helix angle, the torque needed to raise a load and the core area that carries the load. Within an idealized model of a single-start square-threaded power screw, this work determines the mean diameter that maximizes the axial load when the raising torque and the core compressive stress are limited and the diameter is restricted to admissible bounds. Evaluating the core-stress branch shows that the allowable axial load increases with the mean diameter, because a larger diameter gives a larger core area. If the raising torque is limited and the core stress is not, the torque-limited load decreases with the mean diameter over the geometrically feasible range for ordinary friction coefficients, because the classical maximum-efficiency helix angle would require a core diameter that is not positive. The transition between the two branches occurs where the allowable torque and the allowable core stress are reached together, at the unique feasible root of a quartic equation in the diameter-to-lead ratio. Solving the lower-envelope problem shows that the axial load has a single maximum at this transition when the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it, unless the torque-branch peak is feasible and lies above the transition. Extending the comparison to collar friction shows that a larger collar-friction parameter lowers the torque-branch peak and moves an interior transition toward a smaller diameter, while increasing the allowable torque moves it toward a larger diameter. Numerical maximization over the mean diameter for a range of torque limits, friction coefficients and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Given the idealizations of a single-start square thread, constant Coulomb friction, a collar mean diameter proportional to the screw mean diameter, direct core compression without combined torsion, and a CPU-only calculation, these relations describe the mean-diameter optimum of this model rather than a design rule for a particular screw jack.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 6 tables, 9 references (9 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Mean-Diameter Optimum of a Single-Start Square-Threaded Power Screw for Maximum Axial Load under Raising-Torque and Core-Stress Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25619677](https://doi.org/10.5281/zenodo.25619677)

```bibtex
@misc{tseng2026b267,
  author       = {TSENG, I-WEI},
  title        = {Analytical Mean-Diameter Optimum of a Single-Start Square-Threaded Power Screw for Maximum Axial Load under Raising-Torque and Core-Stress Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25619677},
  url          = {https://doi.org/10.5281/zenodo.25619677},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25619676. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
