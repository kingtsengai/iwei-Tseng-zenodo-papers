# Analytical Helix-Angle Optimum of a Helical Gear Pair for Maximum Tangential Tooth Load at Prescribed Pitch Diameter, Tooth Numbers and Face Width under Tooth-Bending, Tooth-Wear and Axial-Thrust Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25627361.svg)](https://doi.org/10.5281/zenodo.25627361)

- **Series:** #290
- **ID:** `b278`
- **Zenodo record:** [https://zenodo.org/records/25627361](https://zenodo.org/records/25627361)
- **DOI:** [10.5281/zenodo.25627361](https://doi.org/10.5281/zenodo.25627361)
- **Concept DOI:** [10.5281/zenodo.25627360](https://doi.org/10.5281/zenodo.25627360)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (478,274 bytes; MD5 `8aa20d16e90e940adbf7442b202589e6`)
- **Keywords:** helical gear, helix angle, tangential tooth load, Lewis equation, limiting wear load, axial thrust, formative number of teeth, face overlap, analytical optimization, machine elements

## Summary

Within an idealized Lewis bending and limiting-wear model of a helical gear pair with a prescribed pinion pitch diameter \(D\), prescribed tooth numbers \(z\) and \(Z\) and a prescribed face width \(b\), this preprint determines the helix angle \(\beta\) that maximizes the tangential tooth load when tooth bending, tooth wear and the axial-thrust capacity of the bearing are considered and the helix angle is restricted to admissible bounds \(\beta_{\mathrm{lo}}\le\beta\le\beta_{\mathrm{hi}}\). The bending capacity is \(F_b(\beta)=S b\pi\cos\beta\, y'(z/\cos^3\beta)\), the wear capacity is \(F_w(\beta)=DbQK/\cos^2\beta\), and the axial-thrust capacity is \(F_A(\beta)=F_A/\tan\beta\). The tooth branch is \(F_T=\min(F_b,F_w)\), and the attainable load is \(F=\min(F_T,F_A)\). The unconstrained maximizer is the tooth-branch peak when the axial capacity is not below that peak, and otherwise the intersection of the axial-thrust branch with the increasing part of the tooth branch. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Wear and axial thrust

On \((0,\pi/2)\), the wear capacity \(F_w\) is strictly increasing and the axial-thrust capacity \(F_A(\beta)\) is strictly decreasing. A larger helix angle reduces \(\cos\beta\), so the limiting wear load, which is inversely proportional to \(\cos^2\beta\), increases. At the same time a larger helix angle increases \(\tan\beta\), so a prescribed allowable axial thrust allows a smaller tangential load.

### Lemma 2 — Shape of the bending capacity

Let \(x=\cos\beta\) and \(q=C_L/z\). Then \(F_b=C_b(A_L x-qx^4)\) with \(C_b=Sb\pi D/z\). If \(z\ge 4C_L/A_L=23.69\), \(F_b\) is strictly decreasing on \((0,\pi/2)\). If \(z<4C_L/A_L\), \(F_b\) increases on \((0,\beta_p]\) and decreases on \([\beta_p,\pi/2)\), where \(\cos^3\beta_p=A_L z/(4C_L)\). In the first case set \(\beta_p=0\). For pinions with at least twenty-four teeth the reduction of the normal module outweighs the increase of the Lewis form factor from \(\beta=0\).

### Lemma 3 — Wear-bending crossings

The equation \(F_w(\beta)=F_b(\beta)\) is equivalent to the quadratic equation \(qC_b u^2-A_L C_b u+K_w=0\) in \(u=\cos^3\beta\), with \(K_w=DbQK\). It has at most two roots in \((0,\pi/2)\).

### Lemma 4 — Tooth branch

The tooth branch \(F_T\) is unimodal on \((0,\pi/2)\): it is non-decreasing up to a peak \(\beta_M\) and non-increasing after it. If \(F_b(\beta_p)\le F_w(\beta_p)\), then \(\beta_M=\beta_p\). Otherwise \(\beta_M\) is the smallest wear-bending crossing larger than \(\beta_p\) if such a crossing exists, and \(F_T\) is increasing on \((0,\pi/2)\) if it does not.

### Lemma 5 — Wear-axial intersection

The equation \(F_w(\beta)=F_A(\beta)\) has one root \(\beta_{wa}\in(0,\pi/2)\), and \(u=\cos^2\beta_{wa}\) is the real root of the cubic equation \(F_A^2 u^3+K_w^2 u-K_w^2=0\). The cubic is depressed and is solved by Cardano's formula.

### Lemma 6 — Bending-axial intersection

If \(C_b A_L>F_A\), the equation \(F_b(\beta)=F_A(\beta)\) has one root \(\beta_{ba}\in(0,\pi/2)\); otherwise \(F_b\le F_A\) on \((0,\pi/2)\).

### Theorem 1 — Unconstrained optimum

Let \(\beta_M\) be the peak of the tooth branch. The maximizer of \(F\) on \((0,\pi/2)\) is unique. If \(F_A(\beta_M)\ge F_T(\beta_M)\), it is \(\beta_M\). Otherwise it is the unique intersection \(\beta_I\) of \(F_A\) with \(F_T\) on \((0,\beta_M)\), which equals \(\beta_{wa}\) if wear governs there and \(\beta_{ba}\) if bending governs there.

### Theorem 2 — Optimum on an admissible interval

Let \([\beta_{\mathrm{lo}},\beta_{\mathrm{hi}}]\) be an admissible interval in \((0,\pi/2)\), and let \(\beta^\circ\) be the unconstrained maximizer of Theorem 1. The maximizer of \(F\) on \([\beta_{\mathrm{lo}},\beta_{\mathrm{hi}}]\) is
\[
\beta^{*}=\operatorname{median}(\beta_{\mathrm{lo}},\beta^\circ,\beta_{\mathrm{hi}}).
\]
The tangential load therefore has a single maximum at the unconstrained maximizer if that maximizer lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Independence of the bending data

If the unconstrained maximizer is the wear-axial intersection, it does not depend on \(S\), and it does not depend on \(z\) except through the ratio factor \(Q\). It increases with \(F_A\) and decreases with \(D\), \(b\), \(Q\) and \(K\).

Numerical maximization over the helix angle for a range of axial-thrust capacities, wear factors, bending stresses, tooth numbers, face widths and admissible bounds, together with seven illustrative cases, agrees with the analytical rules. Over 3000 random pairs the analytical maximizer agreed with the numerical maximum for all 3000 pairs, and the Cardano root of the wear-axial cubic satisfied the wear-axial equality with a relative residual of at most \(9.6\times 10^{-11}\). In case A, the reference pair with \(D=120\,\mathrm{mm}\), \(z=24\), \(Z=72\), \(b=120\,\mathrm{mm}\), \(S=100\,\mathrm{MPa}\), \(K=0.35\,\mathrm{MPa}\), \(F_A=8000\,\mathrm{N}\) and bounds \([19.890^\circ,45^\circ]\), wear governs the axial-tooth intersection and \(\beta^{*}=35.227^\circ\) with \(F^{*}=11.329\,\mathrm{kN}\). The comparison helix angle \(20^\circ\) gives \(8.562\,\mathrm{kN}\), \(24.43\%\) below \(F^{*}\). In case B, with \(S=40\,\mathrm{MPa}\), the tooth-branch peak governs and \(\beta^{*}=20.921^\circ\) with \(F^{*}=8.665\,\mathrm{kN}\). In case E, with the reference pair and bounds \(36^\circ\le\beta\le 45^\circ\), the admissible interval starts above the intersection, so \(\beta^{*}=36^\circ\) and \(F^{*}=11.011\,\mathrm{kN}\). A helix angle slightly smaller than the reference optimum is less costly than a helix angle equally far larger, because the load falls faster above the optimum than below it.

## Abstract

In a parallel-shaft helical gear pair, the helix angle changes the normal module, the formative number of teeth and the axial thrust that the shaft bearing must carry. Within an idealized Lewis bending and limiting-wear model of a helical gear pair with a prescribed pinion pitch diameter, prescribed tooth numbers and a prescribed face width, this work determines the helix angle that maximizes the tangential tooth load when tooth bending, tooth wear and the axial-thrust capacity of the bearing are considered and the helix angle is restricted to admissible bounds. Evaluating the wear branch shows that the tangential load allowed by tooth wear increases with the helix angle, because the limiting wear load is inversely proportional to the square of the cosine of the helix angle. If tooth bending limits the load, the corresponding capacity decreases with the helix angle when the pinion has at least twenty-four teeth, because the reduction of the normal module outweighs the increase of the Lewis form factor, whereas for fewer teeth the bending capacity first increases and then decreases. The tooth branch, the minimum of bending and wear, is unimodal, and its peak is the bending peak when bending is not larger than wear there, and otherwise the wear-bending crossing on the decreasing side of bending, which follows from a quadratic equation in the cube of the cosine. Solving the lower-envelope problem shows that the tangential load has a single maximum at the intersection of the axial-thrust branch with the increasing part of the tooth branch if the axial capacity is below the tooth-branch peak there, and otherwise at the tooth-branch peak, and on admissible bounds at the admissible point nearest to that unconstrained maximizer. Examining the governing modes shows that the intersection with the axial-thrust branch is governed by wear when wear is the smaller tooth capacity there, in which case the squared cosine of the helix angle is the real root of a cubic equation, and by bending otherwise. Numerical maximization over the helix angle for a range of axial-thrust capacities, wear factors, bending stresses, tooth numbers, face widths and admissible bounds, together with seven illustrative cases, agrees with the analytical rules. Given the idealizations of the Lewis and limiting-wear formulas, a constant velocity factor, a prescribed axial-thrust capacity and a CPU-only calculation, these relations describe the helix-angle optimum of this model rather than a design rule for a particular gear pair.

## Related DOIs

- [10.4236/wjet.2018.64055](https://doi.org/10.4236/wjet.2018.64055)
- [10.1007/s12206-008-0804-z](https://doi.org/10.1007/s12206-008-0804-z)
- [10.1108/wje-06-2017-0134](https://doi.org/10.1108/wje-06-2017-0134)
- [10.1016/j.mspro.2014.07.217](https://doi.org/10.1016/j.mspro.2014.07.217)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 11 tables, 4 references (4 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Europe PMC, arXiv and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages; the automated OpenAlex searches (0 of 13 queries) and Semantic Scholar searches (1 of 13 queries) were not completed because of rate limits. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Helix-Angle Optimum of a Helical Gear Pair for Maximum Tangential Tooth Load at Prescribed Pitch Diameter, Tooth Numbers and Face Width under Tooth-Bending, Tooth-Wear and Axial-Thrust Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25627361](https://doi.org/10.5281/zenodo.25627361)

```bibtex
@misc{tseng2026b278,
  author       = {TSENG, I-WEI},
  title        = {Analytical Helix-Angle Optimum of a Helical Gear Pair for Maximum Tangential Tooth Load at Prescribed Pitch Diameter, Tooth Numbers and Face Width under Tooth-Bending, Tooth-Wear and Axial-Thrust Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25627361},
  url          = {https://doi.org/10.5281/zenodo.25627361},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25627360. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
