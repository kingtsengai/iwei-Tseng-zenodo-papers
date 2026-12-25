# Analytical Nominal-Diameter Optimum of a Closed-Body Turnbuckle for Maximum Axial Load at Prescribed Coupler-Nut, Coupler and Thread Dimensions under Rod-Thread Tearing, Thread Shear, Thread Crushing, Coupler-Nut Tearing and Coupler Tearing Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25624946.svg)](https://doi.org/10.5281/zenodo.25624946)

- **Series:** #287
- **ID:** `b275`
- **Zenodo record:** [https://zenodo.org/records/25624946](https://zenodo.org/records/25624946)
- **DOI:** [10.5281/zenodo.25624946](https://doi.org/10.5281/zenodo.25624946)
- **Concept DOI:** [10.5281/zenodo.25624945](https://doi.org/10.5281/zenodo.25624945)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (543,281 bytes; MD5 `4343671a371e468475414c3f5d6cc3e0`)
- **Keywords:** turnbuckle, adjustable screwed joint, nominal diameter, coupler nut, thread shear, coupler tearing, transition diameter, governing pair, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of a closed-body turnbuckle with a prescribed coupler-nut outside diameter \(D\), a prescribed coupler outside diameter \(D_2\), a prescribed coupler-nut length \(l\), a prescribed thread pitch \(p\), a prescribed thread depth \(\delta\) and a prescribed radial clearance \(g\), this preprint determines the nominal diameter \(d\) that maximizes the axial load when rod-thread tearing, thread shear, thread crushing, coupler-nut tearing and coupler tearing are limited and the nominal diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The increasing thread branch is \(P_I=\min(P_{\mathrm{rod}},P_{\mathrm{sh}},P_{\mathrm{cr}})\), and the decreasing body branch is \(P_D=\min(P_{\mathrm{nut}},P_{\mathrm{cpl}})\). The attainable load is \(P=\min(P_I,P_D)\). The transition \(d_t\) is the consistent pairwise crossing of one increasing thread mode with one decreasing body mode, and each of the six crossings is a root of a quadratic equation. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Monotonicity of the branches

On the feasible interval, rod-thread tearing \(P_{\mathrm{rod}}=\pi(d-\delta)^2\sigma_t/(4k)\), thread shear \(P_{\mathrm{sh}}=\pi(d-\delta)l\tau/k\) and thread crushing \(P_{\mathrm{cr}}=\pi(2\delta d-\delta^2)l\sigma_c/(4pk)\) are strictly increasing, and coupler-nut tearing \(P_{\mathrm{nut}}=\pi(D^2-d^2)\sigma_{tn}/4\) and coupler tearing \(P_{\mathrm{cpl}}=\pi[D_2^2-(d+g)^2]\sigma_{tc}/4\) are strictly decreasing. Hence \(P_I\) is strictly increasing and \(P_D\) is strictly decreasing. A larger nominal diameter has a larger core area and larger engaged thread areas. At the same time a larger threaded hole removes material from the coupler nut and a larger coupler bore removes material from the coupler.

### Lemma 2 — Pairwise crossings

Each increasing mode meets each decreasing mode at most once in the feasible interval, and the crossing is a root of a quadratic equation. With the coefficients \(a_r=\pi\sigma_t/(4k)\), \(a_s=\pi l\tau/k\), \(a_c=\pi l\sigma_c/(4pk)\), \(a_n=\pi\sigma_{tn}/4\) and \(a_p=\pi\sigma_{tc}/4\), the six equations \(P_{\mathrm{rod}}=P_{\mathrm{nut}}\), \(P_{\mathrm{rod}}=P_{\mathrm{cpl}}\), \(P_{\mathrm{sh}}=P_{\mathrm{nut}}\), \(P_{\mathrm{sh}}=P_{\mathrm{cpl}}\), \(P_{\mathrm{cr}}=P_{\mathrm{nut}}\) and \(P_{\mathrm{cr}}=P_{\mathrm{cpl}}\) each take the form \(Ad^2+Bd+C=0\) with \(A>0\), and the root in the feasible interval, if it exists, is given by the quadratic formula.

### Lemma 3 — Closed form of the transition

There is one \(d_t\) in the feasible interval with \(P_I(d_t)=P_D(d_t)\). A pairwise crossing \(d_{ij}\) of an increasing mode \(i\) with a decreasing mode \(j\) is consistent if mode \(i\) attains \(P_I(d_{ij})\) and mode \(j\) attains \(P_D(d_{ij})\). The transition is a consistent pairwise crossing, and every consistent pairwise crossing equals \(d_t\). Moreover \(P_I<P_D\) to the left of \(d_t\) and \(P_I>P_D\) to the right. The governing pair is therefore identified by checking which modes are the branch minima at each candidate.

### Theorem 1 — Optimum on an admissible interval

Let \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) lie inside the feasible interval. The maximizer of \(P\) on the admissible interval is unique and equals
\[
d^{*}=\operatorname{median}(d_{\mathrm{lo}},d_t,d_{\mathrm{hi}}).
\]
The axial load therefore has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it. No mode in this model is independent of the nominal diameter, so the attainable load has no flat portion and the maximizer is always unique.

### Proposition 1 — Dependence on the prescribed dimensions

The transition \(d_t\) does not decrease when any increasing mode is weakened, and it does not increase when any decreasing mode is weakened. While rod-thread tearing governs the thread branch at the transition, \(d_t\) does not depend on \(l\), \(\tau\) or \(\sigma_c\); while thread shear or thread crushing governs it, \(d_t\) decreases with \(l\). While coupler-nut tearing governs the body branch at the transition, \(d_t\) increases with \(D\) and does not depend on \(D_2\); while coupler tearing governs it, \(d_t\) increases with \(D_2\) and does not depend on \(D\). An interior transition is governed by thread shear when the coupler nut is short, by thread crushing when the allowable crushing stress is low, and by coupler tearing when the coupler is thin.

Numerical maximization over the nominal diameter for a range of coupler-nut lengths, coupler-nut diameters, coupler diameters, crushing allowables and admissible bounds, together with six illustrative dimensional cases, agrees with the analytical rules. Over 3000 random turnbuckles the closed form agreed with the direct root of \(P_I=P_D\) to within \(1.1\times 10^{-13}\), and the value and location of the analytical maximizer agreed with the numerical maximum for all 3000 turnbuckles. In case A, the reference turnbuckle with \(D=50\,\mathrm{mm}\), \(D_2=60\,\mathrm{mm}\), \(l=39\,\mathrm{mm}\), \(p=4\,\mathrm{mm}\), \(\delta=4.907\,\mathrm{mm}\), \(g=6\,\mathrm{mm}\), \(\sigma_t=75\,\mathrm{MPa}\), \(\tau=37.5\,\mathrm{MPa}\), \(\sigma_c=90\,\mathrm{MPa}\) and bounds \([20,48]\,\mathrm{mm}\), one has \(d^{*}=39.645\,\mathrm{mm}\) and \(P^{*}=54.678\,\mathrm{kN}\). The conventional nominal diameter \(d=39\,\mathrm{mm}\) gives \(52.665\,\mathrm{kN}\), \(3.68\%\) below the optimum. In case B, with \(l=10\,\mathrm{mm}\), thread shear governs and \(d^{*}=43.637\,\mathrm{mm}\) with \(P^{*}=35.098\,\mathrm{kN}\). In case E, with the reference turnbuckle and bounds \(42\le d\le 46\,\mathrm{mm}\), the transition lies below the lower bound, so \(d^{*}=42\,\mathrm{mm}\) and \(P^{*}=43.354\,\mathrm{kN}\). A diameter slightly below the reference optimum is less costly than a diameter equally far above it, because the magnitude of the right slope \(4671\,\mathrm{N/mm}\) is larger than the left slope \(3148\,\mathrm{N/mm}\).

## Abstract

In a closed-body turnbuckle, the nominal diameter of the threaded rods sets the core area of the rod threads, the shear area and the crushing area of the engaged threads and, at the same time, the net tensile areas of the coupler nut and of the coupler. Within an idealized nominal-stress model of a closed-body turnbuckle with a prescribed coupler-nut outside diameter, a prescribed coupler outside diameter, a prescribed coupler-nut length and a prescribed thread pitch, this work determines the nominal diameter that maximizes the axial load when rod-thread tearing, thread shear, thread crushing, coupler-nut tearing and coupler tearing are limited and the nominal diameter is restricted to admissible bounds. Evaluating the thread branch shows that the load allowed by rod-thread tearing, thread shear and thread crushing increases with the nominal diameter, because a larger thread has a larger core area and larger engaged thread areas. If the coupler nut or the coupler limits the load, the corresponding capacity decreases with the nominal diameter, because a larger threaded hole removes material from the coupler nut and a larger coupler bore removes material from the coupler. The transition between the increasing thread branch and the decreasing body branch is the consistent pairwise crossing, obtained in closed form from quadratic equations, of one increasing thread mode with one decreasing body mode, so the governing pair is identified by checking which modes are the branch minima at each candidate. Solving the lower-envelope problem shows that the axial load has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it. Examining the governing modes shows that an interior transition is governed by thread shear when the coupler nut is short, by thread crushing when the allowable crushing stress is low, and by coupler tearing when the coupler is thin. Numerical maximization over the nominal diameter for a range of coupler-nut lengths, coupler-nut diameters, coupler diameters, crushing allowables and admissible bounds, together with six illustrative dimensional cases, agrees with the analytical rules. Given the idealizations of uniform nominal stresses, a prescribed thread depth, prescribed body dimensions and a CPU-only calculation, these relations describe the nominal-diameter optimum of this model rather than a design rule for a particular turnbuckle.

## Related DOIs

- [10.1002/9781119276081.ch3](https://doi.org/10.1002/9781119276081.ch3)
- [10.1007/s13296-021-00461-6](https://doi.org/10.1007/s13296-021-00461-6)
- [10.21090/ijaerd.03025](https://doi.org/10.21090/ijaerd.03025)
- [10.4095/323822](https://doi.org/10.4095/323822)
- [10.1243/pime_proc_1948_159_030_02](https://doi.org/10.1243/pime_proc_1948_159_030_02)
- [10.14257/astl.2016.140.13](https://doi.org/10.14257/astl.2016.140.13)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 10 tables, 6 references (6 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review, and the Semantic Scholar searches completed 12 of 13 queries because of rate limits; bibliographic metadata and DOIs were verified through Crossref, together with OpenAlex, Europe PMC, arXiv and GitHub searches (the automated GitHub repository and issue search completed 1 of 4 queries because of rate limits, and the remaining keywords were checked manually; the GitHub code-search endpoint requires authentication and returned HTTP 401). Code and data are available from the author on request.

Verification: `rerun_check.py` 699/699 PASS, 6 Crossref-verified DOIs, `IWEITSENG` acrostic PASS, Gemini + IEEE pre-check PASS.

## Citation

TSENG, I-WEI. *Analytical Nominal-Diameter Optimum of a Closed-Body Turnbuckle for Maximum Axial Load at Prescribed Coupler-Nut, Coupler and Thread Dimensions under Rod-Thread Tearing, Thread Shear, Thread Crushing, Coupler-Nut Tearing and Coupler Tearing Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25624946](https://doi.org/10.5281/zenodo.25624946)

```bibtex
@misc{tseng2026b275,
  author       = {TSENG, I-WEI},
  title        = {Analytical Nominal-Diameter Optimum of a Closed-Body Turnbuckle for Maximum Axial Load at Prescribed Coupler-Nut, Coupler and Thread Dimensions under Rod-Thread Tearing, Thread Shear, Thread Crushing, Coupler-Nut Tearing and Coupler Tearing Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25624946},
  url          = {https://doi.org/10.5281/zenodo.25624946},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25624945. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
