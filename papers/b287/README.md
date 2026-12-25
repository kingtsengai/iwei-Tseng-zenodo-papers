# Analytical Pin-Diameter Optimum of a Transverse Pinned Shaft-and-Hub Joint for Maximum Transmitted Torque at Prescribed Shaft and Hub Diameters under Pin-Shear, Pin-Bending, Bearing and Cross-Drilled Torsion Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25636660.svg)](https://doi.org/10.5281/zenodo.25636660)

- **Series:** #299
- **ID:** `b287`
- **Zenodo record:** [https://zenodo.org/records/25636660](https://zenodo.org/records/25636660)
- **DOI:** [10.5281/zenodo.25636660](https://doi.org/10.5281/zenodo.25636660)
- **Concept DOI:** [10.5281/zenodo.25636659](https://doi.org/10.5281/zenodo.25636659)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-26
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 264,844 bytes; MD5 `c361bc9797302b8c9a27f71f12990d51`)
- **Verification:** `rerun_check.py` 211/211 PASS, 9 Crossref-verified DOIs (`10.1002/9781119532552`, `10.1017/s0001925900001608`, `10.1002/9781119276081.ch4`, `10.1201/9781420009491-11`, `10.1016/j.engfailanal.2005.11.010`, `10.1016/j.ijmecsci.2012.01.007`, `10.3390/ma13061331`, `10.3390/machines12110824`, `10.1016/0021-9290(91)90181-l`), `IWEITSENG` acrostic verified, cross-checked with Gemini
- **Keywords:** pinned shaft, transverse pin, shear pin, cross-drilled shaft, shaft-hub joint, pin shear, pin bending, bearing pressure, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of a transverse pinned shaft-and-hub joint, a prescribed shaft diameter \(D\) and a prescribed hub outer diameter \(D_h=\kappa D\) with \(\kappa>1\), this preprint determines the cylindrical pin diameter \(d\) that maximizes the transmitted torque when shaft-hole bearing, hub-hole bearing, pin double shear, pin bending, cross-drilled shaft torsion and cross-drilled hub torsion are limited and the pin diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The pin-to-shaft diameter ratio is \(x=d/D\). The torque allowed by shaft-hole bearing is \(T_{\mathrm{bs}}(d)=\frac16 p_s D^2 d\). The torque allowed by hub-hole bearing is \(T_{\mathrm{bh}}(d)=\frac14 p_h(D_h^2-D^2)d\). The torque allowed by pin double shear is \(T_{\mathrm{ps}}(d)=\frac\pi4\tau_p D d^2\). The torque allowed by pin bending is \(T_{\mathrm{pb}}(d)=\frac\pi{16}\sigma_{\mathrm{pb}}\frac{D_h+D}{D_h-D}d^3\). The torque allowed by cross-drilled shaft torsion is \(T_{\mathrm{sh}}(d)=\frac\pi{16}\frac{\tau_s}{K_{\mathrm{ts}}}D^3 g_{\mathrm{sh}}(d/D)\), where \(g_{\mathrm{sh}}(x)\) is the full-integral net polar section-modulus factor of a solid circular shaft weakened by a diametral hole. The torque allowed by cross-drilled hub torsion is \(T_{\mathrm{hb}}(d)=\frac\pi{16}\tau_h D^3 g_{\mathrm{hb}}(d/D;\kappa)\). The attainable torque is \(T(d)=\min\{T_{\mathrm{bs}}(d),T_{\mathrm{bh}}(d),T_{\mathrm{ps}}(d),T_{\mathrm{pb}}(d),T_{\mathrm{sh}}(d),T_{\mathrm{hb}}(d)\}\) on \(0<d<D\). The four pin-and-bearing branches are strictly increasing and the two torsional branches are strictly decreasing, so the lower envelope is strictly unimodal and attains a unique global maximum where the governing rising branch meets the governing falling branch. Intersecting all rising and falling branches yields an analytical minimax representation of the unconstrained optimum, and projecting that maximizer onto admissible pin-diameter bounds gives the constrained optimum directly. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Strict monotonicity of the cross-drilled section factors

For every \(\kappa>1\), \(g_{\mathrm{sh}}(x)\) decreases strictly from \(1\) to \(0\) on \([0,1]\), and \(g_{\mathrm{hb}}(x;\kappa)\) decreases strictly from \((\kappa^4-1)/\kappa\) to a strictly positive value \(\kappa^3 g_{\mathrm{sh}}(1/\kappa)>0\) on \([0,1]\). Consequently the four pin-and-bearing branches are strictly increasing on \((0,D)\) and the two cross-drilled torsion branches are strictly decreasing on \((0,D)\).

### Theorem 1 — Uniqueness and minimax representation

Let \(\mathcal{R}=\{\mathrm{bs},\mathrm{bh},\mathrm{ps},\mathrm{pb}\}\) and \(\mathcal{F}=\{\mathrm{sh},\mathrm{hb}\}\). For each pair \((i,k)\in\mathcal{R}\times\mathcal{F}\), let \(x_{i,k}\in(0,1]\) be the unique root of \(T_i(xD)=T_k(xD)\) on \((0,1)\) if \(T_i(D^-)>T_k(D^-)\), and \(x_{i,k}=1\) otherwise. Then \(T(xD)\) is continuous and strictly unimodal on \((0,1)\), attaining a unique global maximum at the unique root \(x^*\) of \(T_\uparrow(xD)=T_\downarrow(xD)\). The unconstrained maximizer satisfies the analytical minimax identity
\[
x^*=\min_{k\in\mathcal{F}}\max_{i\in\mathcal{R}}x_{i,k}=\max_{i\in\mathcal{R}}\min_{k\in\mathcal{F}}x_{i,k}.
\]
On any admissible interval \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\subset(0,D)\), the unique constrained maximizer is the median projection
\[
d_c=\operatorname{median}(d_{\mathrm{lo}},d^*,d_{\mathrm{hi}}),\qquad d^*=x^*D.
\]

### Theorem 2 — Polynomial sandwich for the cross-drilled shaft factor

For every \(x\in(0,1]\), the net polar section-modulus factor \(g_{\mathrm{sh}}(x)\) satisfies the strict two-sided analytical inequality
\[
g_{\mathrm{lo}}(x)=1-\frac{8}{3\pi}x-\frac{4}{3\pi}x^3<g_{\mathrm{sh}}(x)<1-\frac{8}{3\pi}x=g_{\mathrm{lin}}(x).
\]
The classical linearized textbook approximation therefore strictly overestimates the shaft torsional resistance, whereas the elementary cubic lower bound strictly underestimates it across the full diameter-ratio range.

### Corollary 1 — Closed-form linearized upper bounds and cubic lower bounds

The intersections of the four rising branches with the linearized shaft-torsion branch \(g_{\mathrm{lin}}(x)=1-cx\), \(c=8/(3\pi)\), admit explicit rational, quadratic and depressed-cubic (Cardano) formulas. For every joint the full-integral optimum satisfies \(x^*<x_{\mathrm{lin}}\). Whenever shaft torsion governs at the optimum, the full-integral optimum is strictly bracketed in closed form by \(x_{\mathrm{lo}}<x^*<x_{\mathrm{lin}}\).

### Proposition 1 — Stress-concentration shift and hub-thickness trade-off

Increasing the shaft torsional stress-concentration factor \(K_{\mathrm{ts}}\) strictly decreases \(T_{\mathrm{sh}}(d)\) while leaving all rising branches unchanged; hence \(x^*(K_{\mathrm{ts}})\) and \(T^*(K_{\mathrm{ts}})\) are non-increasing in \(K_{\mathrm{ts}}\), and strictly decreasing whenever shaft torsion governs. As the hub-to-shaft diameter ratio \(\kappa=D_h/D\) increases from \(1^+\), the hub-bearing and hub-torsion branches increase strictly, whereas the pin-bending branch decreases strictly because the bending lever arm lengthens. Consequently the optimal torque \(T^*(\kappa)\) is not monotonic in \(\kappa\).

### Remark 1 — Constant external torque cap

If an external component imposes a constant torque cap \(T_{\mathrm{cap}}<T^*\), the capped envelope \(\min\{T(d),T_{\mathrm{cap}}\}\) attains its maximum \(T_{\mathrm{cap}}\) across a closed plateau containing \(d^*\).

Numerical evaluation on a 50 mm reference steel joint with \(D_h=80\,\mathrm{mm}\), \(\tau_s=45\,\mathrm{MPa}\), \(\tau_h=35\,\mathrm{MPa}\), \(\tau_p=75\,\mathrm{MPa}\), \(\sigma_{\mathrm{pb}}=200\,\mathrm{MPa}\), \(p_s=110\,\mathrm{MPa}\), \(p_h=80\,\mathrm{MPa}\) and bounds \([5,25]\,\mathrm{mm}\) gives \(d^*=16.839\,\mathrm{mm}\) (\(x^*=0.33677\)) with \(T^*=771.772\,\mathrm{N\,m}\), or \(69.88\%\) of the undrilled shaft capacity \(T_0=1104.466\,\mathrm{N\,m}\). The closed-form bounds bracket the optimum between \(16.825\,\mathrm{mm}\) and \(17.102\,\mathrm{mm}\). A \(0.25D\) rule-of-thumb pin transmits \(332.4\,\mathrm{N\,m}\). Over 3000 random joints the analytical constrained optimum agreed with independent numerical maximization in 3000 of 3000 cases. Governing mode maps across dimensionless stress and hub-diameter ratios, together with discrete comparisons against standard ISO 2338 pin sizes, clarify when shaft bearing, hub bearing, pin shear, pin bending, or hub torsion controls the joint capacity.

## Abstract

In a transverse pinned shaft-and-hub joint of prescribed shaft diameter and hub outer diameter, choosing the cylindrical pin diameter balances pin and bearing capacity against the torsional weakening of the cross-drilled members. When shaft-hole bearing, hub-hole bearing, pin double shear, pin bending, cross-drilled shaft torsion, and cross-drilled hub torsion are enforced simultaneously, the attainable torque is the lower envelope of four strictly increasing pin-and-bearing branches and two strictly decreasing torsional branches. Establishing the full-integral diametral-hole net polar section modulus for both the solid shaft and the hollow hub proves that this lower envelope is strictly unimodal on the open diameter-ratio interval and attains a unique global maximum where the governing rising branch meets the governing falling branch. Intersecting all rising and falling branches yields an analytical minimax representation of the unconstrained optimum, and projecting that maximizer onto admissible pin-diameter bounds gives the constrained optimum directly. Two-sided analytical bounds on the net polar section factor show that the classical linearized textbook approximation strictly overestimates the shaft torsional resistance, whereas an elementary cubic lower bound strictly underestimates it across the full diameter-ratio range. Solving the linearized shaft-torsion intersections produces explicit closed-form rational, quadratic, and depressed-cubic formulas for bearing, pin-shear, and pin-bending governance that strictly upper-bound the full-integral optimum and, together with the cubic lower bound, bracket it within a narrow closed-form interval. Extending the formulation to include a torsional stress-concentration factor at the transverse hole rescales the shaft capacity without altering the unimodal envelope structure and shifts the optimum toward smaller pin-to-shaft diameter ratios. Numerical evaluation on a 50 mm reference steel joint gives an optimum pin diameter of 16.84 mm (ratio 0.3368, torque 771.8 N m, or 69.9% of the undrilled shaft capacity), tightly bracketed between 16.83 mm and 17.10 mm by the closed-form bounds and delivering more than twice the torque of a 0.25-diameter rule-of-thumb pin. Governing mode maps across dimensionless stress and hub-diameter ratios, together with discrete comparisons against standard ISO 2338 pin sizes, clarify when shaft bearing, hub bearing, pin shear, pin bending, or hub torsion controls the joint capacity.

## Related DOIs

- [10.1002/9781119532552](https://doi.org/10.1002/9781119532552)
- [10.1017/s0001925900001608](https://doi.org/10.1017/s0001925900001608)
- [10.1002/9781119276081.ch4](https://doi.org/10.1002/9781119276081.ch4)
- [10.1201/9781420009491-11](https://doi.org/10.1201/9781420009491-11)
- [10.1016/j.engfailanal.2005.11.010](https://doi.org/10.1016/j.engfailanal.2005.11.010)
- [10.1016/j.ijmecsci.2012.01.007](https://doi.org/10.1016/j.ijmecsci.2012.01.007)
- [10.3390/ma13061331](https://doi.org/10.3390/ma13061331)
- [10.3390/machines12110824](https://doi.org/10.3390/machines12110824)
- [10.1016/0021-9290(91)90181-l](https://doi.org/10.1016/0021-9290(91)90181-l)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 6 tables, 9 references (9 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot); the manuscript was cross-checked with Gemini; the author reviewed the comments, derivations, code, and outputs and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar (13 of 13 queries succeeded), OpenAlex (13 of 13 queries succeeded), Crossref (13 of 13 queries succeeded), arXiv (13 of 13 queries succeeded), Europe PMC (13 of 13 queries succeeded), and GitHub searches (4 of 4 queries succeeded), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Pin-Diameter Optimum of a Transverse Pinned Shaft-and-Hub Joint for Maximum Transmitted Torque at Prescribed Shaft and Hub Diameters under Pin-Shear, Pin-Bending, Bearing and Cross-Drilled Torsion Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25636660](https://doi.org/10.5281/zenodo.25636660)

```bibtex
@misc{tseng2026b287,
  author       = {TSENG, I-WEI},
  title        = {Analytical Pin-Diameter Optimum of a Transverse Pinned Shaft-and-Hub Joint for Maximum Transmitted Torque at Prescribed Shaft and Hub Diameters under Pin-Shear, Pin-Bending, Bearing and Cross-Drilled Torsion Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25636660},
  url          = {https://doi.org/10.5281/zenodo.25636660},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25636659. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
