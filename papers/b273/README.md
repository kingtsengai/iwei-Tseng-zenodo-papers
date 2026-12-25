# Analytical Cotter-Thickness Optimum of a Gib-and-Cotter Joint for Square Rods for Maximum Axial Load at Prescribed Strap Width, Strap Thickness and Gib-and-Cotter Width under Gib-and-Cotter Shear, Crushing, Strap Tension and End-Shear Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25623302.svg)](https://doi.org/10.5281/zenodo.25623302)

- **Series:** #285
- **ID:** `b273`
- **Zenodo record:** [https://zenodo.org/records/25623302](https://zenodo.org/records/25623302)
- **DOI:** [10.5281/zenodo.25623302](https://doi.org/10.5281/zenodo.25623302)
- **Concept DOI:** [10.5281/zenodo.25623301](https://doi.org/10.5281/zenodo.25623301)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (633,660 bytes; MD5 `375f60bce0836831b1420113b5ee80e8`)
- **Keywords:** gib-and-cotter joint, cotter thickness, strap tension, gib-and-cotter shear, crushing, plateau of maximizers, transition thickness, square rods, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of a gib-and-cotter joint for square rods with a prescribed strap width \(B_1\), a prescribed strap thickness \(t_1\), a prescribed total gib-and-cotter width \(B\) and prescribed end lengths \(l_1\) and \(l_2\), this preprint determines the cotter thickness \(t\) that maximizes the axial load when gib-and-cotter double shear, strap or gib crushing, strap tension at the slot, rod tension, rod-end shear and strap-end shear are limited and the cotter thickness is restricted to admissible bounds \(t_{\mathrm{lo}}\le t\le t_{\mathrm{hi}}\). The increasing cotter branch is \(P_I=\min(P_{\mathrm{sh}},P_{\mathrm{cr}})\), the decreasing branch is \(P_D=P_{\mathrm{st}}\), and the constant cap \(P_K=\min(P_{\mathrm{rod}},P_{\mathrm{re}},P_{\mathrm{se}})\) is independent of \(t\). The attainable load is \(P=\min(P_I,P_D,P_K)\). The transition has the closed form \(t_t=\sigma_t B_1/(\sigma_t+\min(B\tau/t_1,\sigma_c))\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Monotonicity of the branches

On the open interval \(0<t<B_1\), gib-and-cotter shear \(P_{\mathrm{sh}}=2Bt\tau\) and crushing \(P_{\mathrm{cr}}=2t_1 t\sigma_c\) are strictly increasing and linear, and strap tension at the slot \(P_{\mathrm{st}}=2t_1(B_1-t)\sigma_t\) is strictly decreasing and linear. Hence \(P_I\) is strictly increasing. A thicker cotter has a larger double-shear area and a larger crushing area. At the same time a thicker cotter leaves narrower ligaments on the two sides of the strap. Rod tension and the shear of the rod end and the strap end do not depend on the cotter thickness.

### Lemma 2 — Closed form of the transition

There is one \(t_t\in(0,B_1)\) with \(P_I(t_t)=P_D(t_t)\), namely
\[
t_t=\frac{\sigma_t B_1}{\sigma_t+\min(B\tau/t_1,\sigma_c)}.
\]
The cotter branch is governed by gib-and-cotter shear at the transition if \(B\tau/t_1<\sigma_c\), and by crushing if \(B\tau/t_1>\sigma_c\). Moreover \(P_I<P_D\) to the left of \(t_t\) and \(P_I>P_D\) to the right. Because both cotter modes are proportional to \(t\), the weaker one is the same for all \(t\), which is why the transition has a closed form.

### Theorem 1 — Optimum without a binding constant cap

Let \(P_0=\min(P_I,P_D)\). Suppose \(P_K\ge P_0(t_t)\) and \([t_{\mathrm{lo}},t_{\mathrm{hi}}]\subset(0,B_1)\). The maximizer of \(P\) on the admissible interval is unique and equals
\[
t^{*}=\operatorname{median}(t_{\mathrm{lo}},t_t,t_{\mathrm{hi}}).
\]
The axial load therefore has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it.

### Theorem 2 — Plateau of maximizers

Suppose \(P_K<P_0(t_t)\). Let \(t_L=P_K/s_I<t_t\), where \(s_I=\min(2B\tau,2t_1\sigma_c)\) is the slope of \(P_I\), and let \(t_R=B_1-P_K/(2t_1\sigma_t)>t_t\). Then \(P(t)=P_K\) on \([t_L,t_R]\), and on an admissible interval the maximizers are \([t_L,t_R]\cap[t_{\mathrm{lo}},t_{\mathrm{hi}}]\) when that intersection is nonempty, otherwise the admissible bound nearest to the plateau. Inside the plateau the joint is limited by the rod or by one of the ends, and changing the cotter thickness within the plateau does not change the load.

### Proposition 1 — Dependence on the prescribed dimensions

The transition \(t_t\) increases with \(B_1\) and \(\sigma_t\). It decreases with \(B\) and \(\tau\) and increases with \(t_1\) while gib-and-cotter shear governs, and it does not depend on \(B\), \(\tau\) or \(t_1\) while crushing governs. It decreases with \(\sigma_c\) while crushing governs and does not depend on \(\sigma_c\) while shear governs. An interior transition therefore moves toward a thinner cotter as the gib-and-cotter width becomes larger, until crushing takes over. The plateau appears when the gib-and-cotter width is large or the rod end is short enough for the peak to exceed a constant capacity.

Numerical maximization over the cotter thickness for a range of gib-and-cotter widths, strap thicknesses, crushing allowables, rod-end lengths and admissible bounds, together with six illustrative dimensional cases, agrees with the analytical rules. Over 3000 random joints the closed form agreed with the direct root of \(P_I=P_D\) to within \(2.1\times 10^{-14}\), and 2120 of those joints had a plateau. In case A, the reference joint with \(x=B_1=42\,\mathrm{mm}\), \(t_1=30\,\mathrm{mm}\), \(B=80\,\mathrm{mm}\), \(l_1=28\,\mathrm{mm}\), \(l_2=20\,\mathrm{mm}\), \(\sigma_t=20\,\mathrm{MPa}\), \(\tau=15\,\mathrm{MPa}\), \(\sigma_c=50\,\mathrm{MPa}\) and bounds \([6,25]\,\mathrm{mm}\), one has \(t^{*}=14\,\mathrm{mm}\) and \(P^{*}=33.6\,\mathrm{kN}\). The conventional proportion \(t=B_1/4=10.5\,\mathrm{mm}\) gives \(25.2\,\mathrm{kN}\), \(25.0\%\) below the optimum. In case B, with \(B=100\,\mathrm{mm}\), the maximizers form the plateau \([11.76,12.6]\,\mathrm{mm}\) and \(P^{*}=35.28\,\mathrm{kN}\). In case E, with the reference joint and bounds \(16\le t\le 24\,\mathrm{mm}\), the transition lies below the lower bound, so \(t^{*}=16\,\mathrm{mm}\) and \(P^{*}=31.2\,\mathrm{kN}\). A cotter \(1\,\mathrm{mm}\) thinner than the reference optimum loses load faster than a cotter \(1\,\mathrm{mm}\) thicker, because the left slope \(2B\tau=2400\,\mathrm{N/mm}\) is twice the magnitude of the right slope \(1200\,\mathrm{N/mm}\).

## Abstract

In a gib-and-cotter joint for square rods, the cotter thickness sets the double-shear area of the gib and cotter and the crushing area of the strap and the gib and, at the same time, the net tensile area of the two sides of the strap at the slot. Within an idealized nominal-stress model of a gib-and-cotter joint for square rods with a prescribed strap width, a prescribed strap thickness, a prescribed total gib-and-cotter width and prescribed end lengths, this work determines the cotter thickness that maximizes the axial load when gib-and-cotter double shear, strap or gib crushing, strap tension at the slot, rod tension, rod-end shear and strap-end shear are limited and the cotter thickness is restricted to admissible bounds. Evaluating the cotter branch shows that the load allowed by gib-and-cotter shear and by crushing increases in proportion to the cotter thickness, because a thicker cotter provides a larger shear area and a larger bearing area. If the strap at the slot limits the load, the corresponding capacity decreases linearly with the cotter thickness, because a thicker cotter leaves narrower ligaments on the two sides of the strap, whereas rod tension and the shear of the rod end and the strap end do not depend on the cotter thickness. The transition between the increasing cotter branch and the decreasing strap capacity has the closed form t_t = sigma_t B_1/(sigma_t + min(B tau/t_1, sigma_c)), which is governed by gib-and-cotter shear when B tau/t_1 is smaller than the allowable crushing stress and by crushing otherwise. Solving the lower-envelope problem shows that, when the smallest constant capacity is not below the peak of the other limits, the axial load has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it, whereas a constant capacity below the peak produces a plateau of maximizers on which the rod or one of the ends limits the load. Examining the governing modes shows that an interior transition moves toward a thinner cotter as the gib-and-cotter width becomes larger, until crushing takes over, and that the plateau appears when the gib-and-cotter width is large or the rod end is short enough for the peak to exceed a constant capacity. Numerical maximization over the cotter thickness for a range of gib-and-cotter widths, strap thicknesses, crushing allowables, rod-end lengths and admissible bounds, together with six illustrative dimensional cases, agrees with the analytical rules. Given the idealizations of uniform nominal stresses, prescribed strap dimensions and gib-and-cotter width, and a CPU-only calculation, these relations describe the cotter-thickness optimum of this model rather than a design rule for a particular gib-and-cotter joint.

## Related DOIs

- [10.1017/9781316822586.013](https://doi.org/10.1017/9781316822586.013)
- [10.1002/9781119276081.ch3](https://doi.org/10.1002/9781119276081.ch3)
- [10.17577/ijertv6is070202](https://doi.org/10.17577/ijertv6is070202)
- [10.22214/ijraset.2018.4733](https://doi.org/10.22214/ijraset.2018.4733)
- [10.31224/2675](https://doi.org/10.31224/2675)
- [10.1556/1848.2026.00980](https://doi.org/10.1556/1848.2026.00980)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 9 tables, 6 references (6 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review, and the Semantic Scholar searches completed 12 of 13 queries because of rate limits; bibliographic metadata and DOIs were verified through Crossref, together with OpenAlex, Europe PMC, arXiv and GitHub searches (the GitHub code-search endpoint requires authentication and returned HTTP 401). Code and data are available from the author on request.

Verification: `rerun_check.py` 368/368 PASS, 6 Crossref-verified DOIs, `IWEITSENG` acrostic PASS, Gemini + IEEE pre-check PASS.

## Citation

TSENG, I-WEI. *Analytical Cotter-Thickness Optimum of a Gib-and-Cotter Joint for Square Rods for Maximum Axial Load at Prescribed Strap Width, Strap Thickness and Gib-and-Cotter Width under Gib-and-Cotter Shear, Crushing, Strap Tension and End-Shear Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25623302](https://doi.org/10.5281/zenodo.25623302)

```bibtex
@misc{tseng2026b273,
  author       = {TSENG, I-WEI},
  title        = {Analytical Cotter-Thickness Optimum of a Gib-and-Cotter Joint for Square Rods for Maximum Axial Load at Prescribed Strap Width, Strap Thickness and Gib-and-Cotter Width under Gib-and-Cotter Shear, Crushing, Strap Tension and End-Shear Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25623302},
  url          = {https://doi.org/10.5281/zenodo.25623302},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25623301. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
