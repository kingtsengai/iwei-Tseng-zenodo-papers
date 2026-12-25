# Analytical Rivet-Diameter Optimum of a Single-Riveted Lap Joint for Maximum Load per Pitch at Prescribed Pitch and Plate Thickness under Plate Tearing, Rivet Shear and Rivet Crushing Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25626524.svg)](https://doi.org/10.5281/zenodo.25626524)

- **Series:** #289
- **ID:** `b277`
- **Zenodo record:** [https://zenodo.org/records/25626524](https://zenodo.org/records/25626524)
- **DOI:** [10.5281/zenodo.25626524](https://doi.org/10.5281/zenodo.25626524)
- **Concept DOI:** [10.5281/zenodo.25626523](https://doi.org/10.5281/zenodo.25626523)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (543,638 bytes; MD5 `5e9943c60d09be1bb34ae6e30d148f11`)
- **Keywords:** riveted lap joint, rivet diameter, joint efficiency, plate tearing, rivet shear, rivet crushing, transition diameter, equal-strength condition, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of a single-riveted lap joint with a prescribed pitch \(p\) and a prescribed plate thickness \(t\), this preprint determines the rivet-hole diameter \(d\) that maximizes the load carried per pitch when plate tearing along the rivet line, rivet shear and rivet crushing are considered and the diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}<p\). The decreasing plate branch is \(P_t(d)=\sigma_t(p-d)t\), and the increasing rivet branch is \(P_R(d)=\min(P_s(d),P_c(d))\) with \(P_s(d)=\pi d^2\tau/4\) and \(P_c(d)=\sigma_c d t\). The attainable load is \(P=\min(P_t,P_R)\). The transition \(d_T\) is the consistent pairwise intersection of plate tearing with one rivet mode, equal to \(\max(d_{ts},d_{tc})\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Monotonicity of the branches

For \(0<d<p\), plate tearing \(P_t\) is strictly decreasing, and rivet shear \(P_s\) and rivet crushing \(P_c\) are strictly increasing. Hence \(P_R\) is continuous and strictly increasing, \(P_R(0)=0\), and \(P_t(p)=0\). A larger hole leaves a smaller net width of plate within each pitch. At the same time a larger rivet has a larger shear area and a larger projected crushing area, the shear capacity growing quadratically and the crushing capacity linearly.

### Lemma 2 — Shape of the rivet branch

Rivet shear equals rivet crushing at \(d_{sc}=4\sigma_c t/(\pi\tau)\). For \(d<d_{sc}\) rivet shear is the smaller rivet mode, and for \(d>d_{sc}\) rivet crushing is the smaller rivet mode.

### Lemma 3 — Pairwise intersections

Plate tearing meets each rivet mode at one point in \((0,p)\). The intersection with rivet shear is the positive root of \(\pi\tau d^2/4+\sigma_t t\, d-\sigma_t t p=0\), given by the quadratic formula. The intersection with rivet crushing is \(d_{tc}=\sigma_t p/(\sigma_t+\sigma_c)\).

### Lemma 4 — Closed form of the transition

There is one \(d_T\in(0,p)\) with \(P_t(d_T)=P_R(d_T)\). A pairwise intersection \(d_j\) of plate tearing with a rivet mode \(j\) is consistent if mode \(j\) attains \(P_R(d_j)\). The transition is a consistent pairwise intersection, and every consistent pairwise intersection equals \(d_T\). Moreover \(P_R<P_t\) to the left of \(d_T\) and \(P_R>P_t\) to the right, and \(d_T=\max(d_{ts},d_{tc})\). The governing rivet mode is therefore identified by checking which rivet mode is the smaller at each candidate.

### Theorem 1 — Optimum on an admissible interval

Let \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) be an admissible interval with \(0<d_{\mathrm{lo}}\le d_{\mathrm{hi}}<p\). The maximizer of \(P\) on the admissible interval is unique and equals
\[
d^{*}=\operatorname{median}(d_{\mathrm{lo}},d_T,d_{\mathrm{hi}}).
\]
The load per pitch therefore has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it. No capacity is independent of the diameter, so the maximizer is unique.

### Proposition 1 — Switch between rivet modes and dependence on the prescribed dimensions

The transition is governed by rivet crushing if and only if \(d_{tc}\ge d_{sc}\), and otherwise by rivet shear. Consequently, rivet crushing governs when the plate is thin, when the allowable crushing stress is low, when the allowable shear stress of the rivet is high, or when the pitch is large, and rivet shear governs in the opposite cases. The transition \(d_T\) increases with \(p\), \(t\) and \(\sigma_t\), and decreases with \(\tau\) and \(\sigma_c\). While rivet shear governs, \(d_T\) does not depend on \(\sigma_c\); while rivet crushing governs, \(d_T\) does not depend on \(t\) or \(\tau\), and \(d_T/p=\sigma_t/(\sigma_t+\sigma_c)\).

Numerical maximization over the rivet-hole diameter for a range of plate thicknesses, pitches, allowable stresses and admissible bounds, together with seven illustrative cases, agrees with the analytical rules. Over 3000 random joints the closed form agreed with the direct root of \(P_R=P_t\) to within \(5.7\times 10^{-14}\), and the value and location of the analytical maximizer agreed with the numerical maximum for all 3000 joints. In case A, the reference joint with \(t=10\,\mathrm{mm}\), \(p=60\,\mathrm{mm}\), \(\sigma_t=80\,\mathrm{MPa}\), \(\tau=60\,\mathrm{MPa}\), \(\sigma_c=120\,\mathrm{MPa}\) and bounds \([8,30]\,\mathrm{mm}\), rivet shear governs and \(d^{*}=24.537\,\mathrm{mm}\) with \(P^{*}=28.371\,\mathrm{kN}\). The conventional diameter \(d=20\,\mathrm{mm}\) gives \(18.850\,\mathrm{kN}\), \(33.56\%\) below \(P^{*}\). In case B, with \(\sigma_c=80\,\mathrm{MPa}\), rivet crushing governs and \(d^{*}=30.000\,\mathrm{mm}\) with \(P^{*}=24.000\,\mathrm{kN}\). In case E, with the reference joint and bounds \(8\le d\le 22\,\mathrm{mm}\), the transition lies above the upper bound, so \(d^{*}=22\,\mathrm{mm}\) and \(P^{*}=22.808\,\mathrm{kN}\). A hole slightly larger than the reference transition is less costly than a hole equally far smaller, because the load falls faster below the transition than above it.

## Abstract

In a single-riveted lap joint, the diameter of the rivet hole sets the net section of the plate between neighbouring holes and, at the same time, the shear and crushing areas of the rivet. Within an idealized nominal-stress model of a single-riveted lap joint with a prescribed pitch and a prescribed plate thickness, this work determines the rivet-hole diameter that maximizes the load carried per pitch when plate tearing along the rivet line, rivet shear and rivet crushing are considered and the diameter is restricted to admissible bounds. Evaluating the plate branch shows that the load allowed by tearing of the plate decreases linearly with the rivet-hole diameter, because a larger hole leaves a smaller net width of plate within each pitch. If the rivet limits the load, the corresponding capacity increases with the diameter, because a larger rivet has a larger shear area and a larger projected crushing area, the shear capacity growing quadratically and the crushing capacity linearly. The transition between the decreasing plate branch and the increasing rivet branch is the consistent pairwise intersection of plate tearing with one rivet mode, where the intersection with rivet shear is the positive root of a quadratic equation and the intersection with rivet crushing is given by a linear equation, so the governing rivet mode is identified by checking which rivet mode is the smaller at each candidate. Solving the lower-envelope problem shows that the load per pitch has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it, and that no capacity is independent of the diameter, so the maximizer is unique. Examining the governing modes shows that the transition is governed by rivet shear for the usual allowables and thicker plates, and by rivet crushing when the allowable crushing stress is low or the plate is thin, in which case the transition diameter is independent of the plate thickness and of the allowable shear stress. Numerical maximization over the rivet-hole diameter for a range of plate thicknesses, pitches, allowable stresses and admissible bounds, together with seven illustrative cases, agrees with the analytical rules. Given the idealizations of uniform nominal stresses, equal load sharing among rivets, a rivet diameter equal to the hole diameter and a CPU-only calculation, these relations describe the rivet-diameter optimum of this model rather than a design rule for a particular joint.

## Related DOIs

- [10.3390/ma13163625](https://doi.org/10.3390/ma13163625)
- [10.22214/ijraset.2018.2105](https://doi.org/10.22214/ijraset.2018.2105)
- [10.4028/p-eejbe5](https://doi.org/10.4028/p-eejbe5)
- [10.1002/cepa.70133](https://doi.org/10.1002/cepa.70133)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 11 tables, 4 references (4 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with OpenAlex, Semantic Scholar, Europe PMC, arXiv and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Rivet-Diameter Optimum of a Single-Riveted Lap Joint for Maximum Load per Pitch at Prescribed Pitch and Plate Thickness under Plate Tearing, Rivet Shear and Rivet Crushing Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25626524](https://doi.org/10.5281/zenodo.25626524)

```bibtex
@misc{tseng2026b277,
  author       = {TSENG, I-WEI},
  title        = {Analytical Rivet-Diameter Optimum of a Single-Riveted Lap Joint for Maximum Load per Pitch at Prescribed Pitch and Plate Thickness under Plate Tearing, Rivet Shear and Rivet Crushing Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25626524},
  url          = {https://doi.org/10.5281/zenodo.25626524},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25626523. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
