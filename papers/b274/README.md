# Analytical Cotter-Thickness Optimum of a Sleeve-and-Cotter Joint for Maximum Axial Load at Prescribed Sleeve, Enlarged Rod-End and Cotter-Width Dimensions under Cotter Shear, Crushing, Rod and Sleeve Tension at the Slot and End-Shear Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25624054.svg)](https://doi.org/10.5281/zenodo.25624054)

- **Series:** #286
- **ID:** `b274`
- **Zenodo record:** [https://zenodo.org/records/25624054](https://zenodo.org/records/25624054)
- **DOI:** [10.5281/zenodo.25624054](https://doi.org/10.5281/zenodo.25624054)
- **Concept DOI:** [10.5281/zenodo.25624053](https://doi.org/10.5281/zenodo.25624053)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (633,488 bytes; MD5 `70e848eb050fa156a7890e9ec23fbb9e`)
- **Keywords:** sleeve-and-cotter joint, cotter thickness, rod tension across the slot, sleeve tension, cotter shear, crushing, plateau of maximizers, transition thickness, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of a sleeve-and-cotter joint with a prescribed rod diameter \(d\), a prescribed sleeve outside diameter \(d_1\), a prescribed enlarged rod-end diameter \(d_2\), a prescribed cotter width \(b\) and prescribed end distances \(a\) and \(c\), this preprint determines the cotter thickness \(t\) that maximizes the axial load when cotter double shear, rod or cotter crushing, rod tension across the slot, sleeve tension across the slot, rod tension, rod-end shear and sleeve-end shear are limited and the cotter thickness is restricted to admissible bounds \(t_{\mathrm{lo}}\le t\le t_{\mathrm{hi}}\). The increasing cotter branch is \(P_I=\min(P_{\mathrm{sh}},P_{\mathrm{cr}})\), the decreasing branch is \(P_D=\min(P_{\mathrm{rs}},P_{\mathrm{sl}})\), and the constant cap \(P_K=\min(P_{\mathrm{rod}},P_{\mathrm{re}},P_{\mathrm{se}})\) is independent of \(t\). The attainable load is \(P=\min(P_I,P_D,P_K)\). The transition has the closed form \(t_t=\min(t_{\mathrm{rs}},t_{\mathrm{sl}})\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Monotonicity of the branches

On the feasible interval, cotter shear \(P_{\mathrm{sh}}=2bt\tau\) and crushing \(P_{\mathrm{cr}}=d_2 t\sigma_c\) are strictly increasing and linear, and rod tension across the slot \(P_{\mathrm{rs}}=(\pi d_2^2/4-d_2 t)\sigma_t\) and sleeve tension across the slot \(P_{\mathrm{sl}}=[\pi(d_1^2-d_2^2)/4-(d_1-d_2)t]\sigma_t\) are strictly decreasing and linear. Hence \(P_I\) is strictly increasing. A thicker cotter has a larger double-shear area and a larger crushing area. At the same time a thicker cotter removes material from both tensile sections at the slot. Rod tension and the shear of the rod end and the sleeve end do not depend on the cotter thickness.

### Lemma 2 — Closed form of the transition

Let \(s_I=\min(2b\tau,d_2\sigma_c)\) be the slope of \(P_I\). There is one \(t_t\) in the feasible interval with \(P_I(t_t)=P_D(t_t)\), namely
\[
t_{\mathrm{rs}}=\frac{\sigma_t\pi d_2^2/4}{s_I+\sigma_t d_2},\qquad
t_{\mathrm{sl}}=\frac{\sigma_t\pi(d_1^2-d_2^2)/4}{s_I+\sigma_t(d_1-d_2)},\qquad
t_t=\min(t_{\mathrm{rs}},t_{\mathrm{sl}}).
\]
The decreasing branch at the transition is governed by rod tension across the slot if \(t_{\mathrm{rs}}<t_{\mathrm{sl}}\), and by sleeve tension across the slot if \(t_{\mathrm{sl}}<t_{\mathrm{rs}}\). Moreover \(P_I<P_D\) to the left of \(t_t\) and \(P_I>P_D\) to the right. Because both cotter modes are proportional to \(t\), the weaker one is the same for all \(t\).

### Theorem 1 — Optimum without a binding constant cap

Let \(P_0=\min(P_I,P_D)\). Suppose \(P_K\ge P_0(t_t)\) and \([t_{\mathrm{lo}},t_{\mathrm{hi}}]\) lies inside the feasible interval. The maximizer of \(P\) on the admissible interval is unique and equals
\[
t^{*}=\operatorname{median}(t_{\mathrm{lo}},t_t,t_{\mathrm{hi}}).
\]
The axial load therefore has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it.

### Theorem 2 — Plateau of maximizers

Suppose \(P_K<P_0(t_t)\). Let \(t_L=P_K/s_I<t_t\), and let \(t_R=\min(\pi d_2/4-P_K/(\sigma_t d_2),[\pi(d_1^2-d_2^2)/4-P_K/\sigma_t]/(d_1-d_2))>t_t\). Then \(P(t)=P_K\) on \([t_L,t_R]\), and on an admissible interval the maximizers are \([t_L,t_R]\cap[t_{\mathrm{lo}},t_{\mathrm{hi}}]\) when that intersection is nonempty, otherwise the admissible bound nearest to the plateau. Inside the plateau the joint is limited by the rod or by one of the ends, and changing the cotter thickness within the plateau does not change the load.

### Proposition 1 — Dependence on the prescribed dimensions

The transition \(t_t\) increases with \(\sigma_t\) and decreases with \(s_I\). While cotter shear governs, \(t_t\) decreases with \(b\) and \(\tau\); while crushing governs, \(t_t\) decreases with \(\sigma_c\) and does not depend on \(b\). While sleeve tension governs the transition, \(t_t\) increases with \(d_1\); while rod tension across the slot governs, \(t_t\) does not depend on \(d_1\). An interior transition therefore moves toward a thinner cotter as the cotter width becomes larger, until crushing takes over, and the decreasing branch can switch from sleeve tension to rod tension across the slot as the sleeve outside diameter changes. The plateau appears when the cotter width is large or the rod end is short enough for the peak to exceed a constant capacity.

Numerical maximization over the cotter thickness for a range of cotter widths, sleeve diameters, crushing allowables, rod-end distances and admissible bounds, together with six illustrative dimensional cases, agrees with the analytical rules. Over 3000 random joints the closed form agreed with the direct root of \(P_I=P_D\) to within \(2.1\times 10^{-14}\), 1664 of those joints had a plateau, and 582 had a transition governed by sleeve tension across the slot. In case A, the reference joint with \(d=36\,\mathrm{mm}\), \(d_1=60\,\mathrm{mm}\), \(d_2=44\,\mathrm{mm}\), \(b=35\,\mathrm{mm}\), \(a=10\,\mathrm{mm}\), \(c=28\,\mathrm{mm}\), \(\sigma_t=60\,\mathrm{MPa}\), \(\tau=70\,\mathrm{MPa}\), \(\sigma_c=125\,\mathrm{MPa}\) and bounds \([4,25]\,\mathrm{mm}\), one has \(t^{*}=12.100\,\mathrm{mm}\) and \(P^{*}=59.289\,\mathrm{kN}\). The conventional proportion \(t=d_2/4=11\,\mathrm{mm}\) gives \(53.900\,\mathrm{kN}\), \(9.09\%\) below the optimum. In case B, with \(b=40\,\mathrm{mm}\), the maximizers form the plateau \([11.104,11.424]\,\mathrm{mm}\) and \(P^{*}=61.073\,\mathrm{kN}\). In case E, with the reference joint and bounds \(14\le t\le 22\,\mathrm{mm}\), the transition lies below the lower bound, so \(t^{*}=14\,\mathrm{mm}\) and \(P^{*}=54.272\,\mathrm{kN}\). A cotter \(1\,\mathrm{mm}\) thinner than the reference optimum loses load faster than a cotter \(1\,\mathrm{mm}\) thicker, because the left slope \(2b\tau=4900\,\mathrm{N/mm}\) is larger than the magnitude of the right slope \(2640\,\mathrm{N/mm}\).

## Abstract

In a sleeve-and-cotter joint, the cotter thickness sets the double-shear area of the cotter and the crushing area of the enlarged rod end and, at the same time, the net tensile areas of the enlarged rod end and of the sleeve at the slot. Within an idealized nominal-stress model of a sleeve-and-cotter joint with a prescribed rod diameter, a prescribed sleeve outside diameter, a prescribed enlarged rod-end diameter, a prescribed cotter width and prescribed end distances, this work determines the cotter thickness that maximizes the axial load when cotter double shear, rod or cotter crushing, rod tension across the slot, sleeve tension across the slot, rod tension, rod-end shear and sleeve-end shear are limited and the cotter thickness is restricted to admissible bounds. Evaluating the cotter branch shows that the load allowed by cotter shear and by crushing increases in proportion to the cotter thickness, because a thicker cotter provides a larger shear area and a larger bearing area. If the enlarged rod end or the sleeve at the slot limits the load, the corresponding capacity decreases linearly with the cotter thickness, because a thicker cotter removes material from both sections, whereas rod tension and the shear of the rod end and the sleeve end do not depend on the cotter thickness. The transition between the increasing cotter branch and the decreasing tensile branch is the smaller of the two closed-form intersections of the cotter branch with rod tension across the slot and with sleeve tension across the slot, so the transition is governed by rod tension across the slot or by sleeve tension according to which intersection is smaller. Solving the lower-envelope problem shows that, when the smallest constant capacity is not below the peak of the other limits, the axial load has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it, whereas a constant capacity below the peak produces a plateau of maximizers on which the rod or one of the ends limits the load. Examining the governing modes shows that an interior transition moves toward a thinner cotter as the cotter width becomes larger, until crushing takes over, and that the decreasing branch can switch from sleeve tension to rod tension across the slot as the sleeve outside diameter changes. Numerical maximization over the cotter thickness for a range of cotter widths, sleeve diameters, crushing allowables, rod-end distances and admissible bounds, together with six illustrative dimensional cases, agrees with the analytical rules. Given the idealizations of uniform nominal stresses, prescribed sleeve and rod-end dimensions and cotter width, and a CPU-only calculation, these relations describe the cotter-thickness optimum of this model rather than a design rule for a particular sleeve-and-cotter joint.

## Related DOIs

- [10.1017/9781316822586.013](https://doi.org/10.1017/9781316822586.013)
- [10.1002/9781119276081.ch3](https://doi.org/10.1002/9781119276081.ch3)
- [10.17577/ijertv6is070202](https://doi.org/10.17577/ijertv6is070202)
- [10.22214/ijraset.2018.4733](https://doi.org/10.22214/ijraset.2018.4733)
- [10.31224/2675](https://doi.org/10.31224/2675)
- [10.1556/1848.2026.00980](https://doi.org/10.1556/1848.2026.00980)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 9 tables, 6 references (6 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review, and the Semantic Scholar searches completed 10 of 13 queries because of rate limits; bibliographic metadata and DOIs were verified through Crossref, together with OpenAlex, Europe PMC, arXiv and GitHub searches (the GitHub code-search endpoint requires authentication and returned HTTP 401). Code and data are available from the author on request.

Verification: `rerun_check.py` 575/575 PASS, 6 Crossref-verified DOIs, `IWEITSENG` acrostic PASS, Gemini + IEEE pre-check PASS.

## Citation

TSENG, I-WEI. *Analytical Cotter-Thickness Optimum of a Sleeve-and-Cotter Joint for Maximum Axial Load at Prescribed Sleeve, Enlarged Rod-End and Cotter-Width Dimensions under Cotter Shear, Crushing, Rod and Sleeve Tension at the Slot and End-Shear Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25624054](https://doi.org/10.5281/zenodo.25624054)

```bibtex
@misc{tseng2026b274,
  author       = {TSENG, I-WEI},
  title        = {Analytical Cotter-Thickness Optimum of a Sleeve-and-Cotter Joint for Maximum Axial Load at Prescribed Sleeve, Enlarged Rod-End and Cotter-Width Dimensions under Cotter Shear, Crushing, Rod and Sleeve Tension at the Slot and End-Shear Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25624054},
  url          = {https://doi.org/10.5281/zenodo.25624054},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25624053. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
