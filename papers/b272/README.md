# Analytical Spigot-Diameter Optimum of a Socket-and-Spigot Cotter Joint for Maximum Axial Load at Prescribed Socket and Socket-Collar Diameters and Cotter Dimensions under Tension, Crushing, End-Shear, Cotter-Bending and Cotter-Shear Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25622414.svg)](https://doi.org/10.5281/zenodo.25622414)

- **Series:** #284
- **ID:** `b272`
- **Zenodo record:** [https://zenodo.org/records/25622414](https://zenodo.org/records/25622414)
- **DOI:** [10.5281/zenodo.25622414](https://doi.org/10.5281/zenodo.25622414)
- **Concept DOI:** [10.5281/zenodo.25622413](https://doi.org/10.5281/zenodo.25622413)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (712,172 bytes; MD5 `a8219648389a40f222be1975cd03b2ee`)
- **Keywords:** cotter joint, socket and spigot, spigot diameter, cotter bending, socket collar, cotter shear, plateau of maximizers, transition diameter, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of a socket-and-spigot cotter joint with a prescribed socket outside diameter \(d_1\), a prescribed socket-collar diameter \(d_4\) and prescribed cotter thickness \(t\), mean width \(b\) and end distances, this preprint determines the spigot diameter \(d_2\) that maximizes the axial load when spigot and socket tension across the slot, spigot and collar crushing, rod-end and socket-end shear, cotter bending and cotter double shear are limited and the spigot diameter is restricted to admissible bounds \(d_{2,\mathrm{lo}}\le d_2\le d_{2,\mathrm{hi}}\). The dimensionless diameter is \(x=d_2/d_1\). The increasing spigot branch is \(p_I=\min(p_{\mathrm{sp}},p_{\mathrm{cs}},p_{\mathrm{re}})\), the decreasing branch is \(p_D=\min(p_{\mathrm{so}},p_{\mathrm{cc}},p_{\mathrm{se}},p_b)\), and the cotter-shear capacity \(p_{\mathrm{ct}}=2\beta\theta\kappa_{\tau}\) is independent of \(x\). The attainable load is \(p=\min(p_I,p_D,p_{\mathrm{ct}})\). The transition \(x_t\) is characterized by the max-min rule \(x_t=\max_{i\in I}\min_{j\in D}x_{ij}\) over pairwise intersections that are roots of linear, quadratic or cubic equations. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Monotonicity of the branches

On the open domain \(D=\{x:4\theta/\pi<x<\min(1,\lambda)\}\), the spigot modes \(p_{\mathrm{sp}}\), \(p_{\mathrm{cs}}\) and \(p_{\mathrm{re}}\) are strictly increasing, and the socket, collar and cotter-bending modes \(p_{\mathrm{so}}\), \(p_{\mathrm{cc}}\), \(p_{\mathrm{se}}\) and \(p_b\) are strictly decreasing. Hence \(p_I\) is strictly increasing and \(p_D\) is strictly decreasing. A larger spigot has a larger net tensile area across the slot, a larger crushing area against the cotter and a larger shear area at the rod end. At the same time a larger spigot leaves a thinner socket wall, a shorter collar bearing length and a longer moment arm for cotter bending.

### Lemma 2 — Pairwise intersections

Each increasing mode meets each decreasing mode at most once in \(D\). The intersections are roots of linear, quadratic or cubic equations. In particular, spigot tension and socket tension give \(\frac{\pi}{2}x^{2}-2\theta x+\theta-\frac{\pi}{4}=0\); spigot tension and collar crushing give \(\frac{\pi}{4}x^{2}+\theta(\kappa_c-1)x-\kappa_c\theta\lambda=0\); and spigot tension and cotter bending give the cubic \(\bigl(\frac{\pi}{4}x^{2}-\theta x\bigr)(x+2\lambda)-4\kappa_b\theta\beta^{2}=0\). Spigot crushing and collar crushing meet at \(x=\lambda/2\), and rod-end shear and socket-end shear meet at \(x=\gamma\lambda/(\alpha+\gamma)\).

### Lemma 3 — Max-min rule for the transition

There is at most one \(x_t\in D\) with \(p_I(x_t)=p_D(x_t)\). When it exists,
\[
x_t=\max_{i\in I}\min_{j\in D}x_{ij},
\]
where \(x_{ij}\) is the intersection of increasing mode \(i\) and decreasing mode \(j\). Moreover \(p_I<p_D\) to the left of \(x_t\) and \(p_I>p_D\) to the right of \(x_t\). The inner minimum selects, for each spigot mode, the decreasing mode that it meets first, and the outer maximum selects the spigot mode that governs the spigot branch near the transition.

### Theorem 1 — Optimum without a binding cotter-shear limit

Let \(p_0=\min(p_I,p_D)\). Suppose \(p_{\mathrm{ct}}\ge p_0(x_t)\) and \([x_{\mathrm{lo}},x_{\mathrm{hi}}]\subset D\). The maximizer of \(p\) on the admissible interval is unique and equals
\[
x^{*}=\operatorname{median}(x_{\mathrm{lo}},x_t,x_{\mathrm{hi}}),
\]
and \(d_2^{*}=d_1 x^{*}\). The axial load therefore has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it.

### Theorem 2 — Plateau of maximizers

Suppose \(p_{\mathrm{ct}}<p_0(x_t)\). Let \(x_L<x_t\) be the unique point with \(p_I(x_L)=p_{\mathrm{ct}}\) and \(x_R>x_t\) the unique point with \(p_D(x_R)=p_{\mathrm{ct}}\). Then \(p(x)=p_{\mathrm{ct}}\) on \([x_L,x_R]\), and on an admissible interval the maximizers are \([x_L,x_R]\cap[x_{\mathrm{lo}},x_{\mathrm{hi}}]\) when that intersection is nonempty, otherwise the admissible bound nearest to the plateau. Inside the plateau the joint is limited only by double shear of the cotter, and changing the spigot diameter within the plateau does not change the load.

### Proposition 1 — Dependence on the prescribed dimensions

If a prescribed dimension or allowable stress raises a decreasing mode without lowering any other mode, then \(x_t\) does not decrease and the peak \(p_0(x_t)\) does not decrease. If it raises an increasing mode without lowering any other mode, then \(x_t\) does not increase. In particular, increasing \(d_4\) raises collar crushing, socket-end shear and cotter bending, so an interior transition moves toward a larger spigot diameter as the socket collar becomes larger, until cotter bending takes over. The plateau appears when the cotter is narrow or the collar is large enough for the peak to exceed the cotter-shear capacity.

Numerical maximization over the spigot diameter for a range of collar diameters, cotter widths, cotter thicknesses, bending allowables and admissible bounds, together with five illustrative dimensional cases, agrees with the analytical rules. Over 3000 random joints the max-min rule agreed with the direct root of \(p_I=p_D\) to within \(10^{-15}\), and 1318 of those joints had a plateau. In case A, the reference joint with \(d=30\,\mathrm{mm}\), \(d_1=52.5\,\mathrm{mm}\), \(d_4=60\,\mathrm{mm}\), \(t=9.3\,\mathrm{mm}\), \(b=39\,\mathrm{mm}\), \(\sigma_t=50\,\mathrm{MPa}\), \(\sigma_c=90\,\mathrm{MPa}\), \(\sigma_b=80\,\mathrm{MPa}\), \(\tau=35\,\mathrm{MPa}\) and bounds \([30,43.2]\,\mathrm{mm}\), one has \(d_2^{*}=31.337\,\mathrm{mm}\) and \(P^{*}=23.991\,\mathrm{kN}\). The conventional proportion \(d_2=1.21d=36.3\,\mathrm{mm}\) gives \(19.837\,\mathrm{kN}\), about \(17.3\%\) below the optimum. In case B, with the conventional collar \(d_4=72\,\mathrm{mm}\), the maximizers form the plateau \([32.028,34.286]\,\mathrm{mm}\) and \(P^{*}=25.389\,\mathrm{kN}\). In case E, with the reference joint and bounds \(33\le d_2\le 45\,\mathrm{mm}\), the transition lies below the lower bound, so \(d_2^{*}=33\,\mathrm{mm}\) and \(P^{*}=22.599\,\mathrm{kN}\). A spigot \(1\,\mathrm{mm}\) below the reference optimum loses \(8.2\%\) of the load, whereas a spigot \(1\,\mathrm{mm}\) above it loses \(3.5\%\).

## Abstract

In a socket-and-spigot cotter joint, the spigot diameter sets the tensile area of the spigot across the cotter slot and, at the same time, the socket wall left around the spigot, the bearing length of the socket collar and the bending moment arm of the cotter. Within an idealized nominal-stress model of a socket-and-spigot cotter joint with a prescribed socket outside diameter, a prescribed socket-collar diameter and prescribed cotter dimensions, this work determines the spigot diameter that maximizes the axial load when spigot and socket tension across the slot, spigot and collar crushing, rod-end and socket-end shear, cotter bending and cotter double shear are limited and the spigot diameter is restricted to admissible bounds. Evaluating the spigot branch shows that the load allowed by spigot tension, spigot crushing and rod-end shear increases with the spigot diameter, because a larger spigot provides a larger net tensile area, a larger crushing area and a larger shear area at the rod end. If the socket, the socket collar or the cotter in bending limits the load, the corresponding capacity decreases with the spigot diameter, because a larger spigot leaves a thinner socket wall, a shorter collar bearing length and a longer moment arm for cotter bending. The transition between the increasing spigot branch and the decreasing branch is characterized by a max-min rule over the pairwise intersections of the individual modes, and these intersections are roots of linear, quadratic or cubic equations. Solving the lower-envelope problem shows that, when the cotter-shear capacity is not below the peak of the other limits, the axial load has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it, whereas a cotter-shear capacity below the peak produces a plateau of maximizers on which the cotter fails in double shear. Examining the active pair of modes shows that an interior transition moves toward a larger spigot diameter as the socket collar becomes larger, until cotter bending takes over, and that the plateau appears when the cotter is narrow or the collar is large enough for the peak to exceed the cotter-shear capacity. Numerical maximization over the spigot diameter for a range of collar diameters, cotter widths, cotter thicknesses, bending allowables and admissible bounds, together with five illustrative dimensional cases, agrees with the analytical rules. Given the idealizations of uniform nominal stresses, the classical cotter-bending model, prescribed socket and collar diameters, and a CPU-only calculation, these relations describe the spigot-diameter optimum of this model rather than a design rule for a particular cotter joint.

## Related DOIs

- [10.1017/9781316822586.013](https://doi.org/10.1017/9781316822586.013)
- [10.1002/9781119276081.ch3](https://doi.org/10.1002/9781119276081.ch3)
- [10.17577/ijertv6is070202](https://doi.org/10.17577/ijertv6is070202)
- [10.22214/ijraset.2018.4733](https://doi.org/10.22214/ijraset.2018.4733)
- [10.31224/2675](https://doi.org/10.31224/2675)
- [10.1556/1848.2026.00980](https://doi.org/10.1556/1848.2026.00980)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 10 tables, 6 references (6 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review, the Semantic Scholar searches completed 3 of 13 queries, and the OpenAlex searches completed 5 of 13 queries because of rate limits; bibliographic metadata and DOIs were verified through Crossref, together with OpenAlex, Europe PMC, arXiv and GitHub searches (the GitHub code-search endpoint requires authentication and returned HTTP 401). Code and data are available from the author on request.

Verification: `rerun_check.py` 290/290 PASS, 6 Crossref-verified DOIs, `IWEITSENG` acrostic PASS, Gemini + IEEE pre-check PASS.

## Citation

TSENG, I-WEI. *Analytical Spigot-Diameter Optimum of a Socket-and-Spigot Cotter Joint for Maximum Axial Load at Prescribed Socket and Socket-Collar Diameters and Cotter Dimensions under Tension, Crushing, End-Shear, Cotter-Bending and Cotter-Shear Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25622414](https://doi.org/10.5281/zenodo.25622414)

```bibtex
@misc{tseng2026b272,
  author       = {TSENG, I-WEI},
  title        = {Analytical Spigot-Diameter Optimum of a Socket-and-Spigot Cotter Joint for Maximum Axial Load at Prescribed Socket and Socket-Collar Diameters and Cotter Dimensions under Tension, Crushing, End-Shear, Cotter-Bending and Cotter-Shear Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25622414},
  url          = {https://doi.org/10.5281/zenodo.25622414},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25622413. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
