# Analytical Face-Width Optimum of a Straight Bevel Gear Pair for Maximum Tangential Tooth Load at Prescribed Outer Cone Distance, Tooth Numbers and Pinion-Shaft Dimensions under Tooth-Bending, Tooth-Wear and Overhung Pinion-Shaft Strength Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25629280.svg)](https://doi.org/10.5281/zenodo.25629280)

- **Series:** #292
- **ID:** `b280`
- **Zenodo record:** [https://zenodo.org/records/25629280](https://zenodo.org/records/25629280)
- **DOI:** [10.5281/zenodo.25629280](https://doi.org/10.5281/zenodo.25629280)
- **Concept DOI:** [10.5281/zenodo.25629279](https://doi.org/10.5281/zenodo.25629279)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 228,188 bytes; MD5 `0d2e1d07619b7b799cbbbec62751a16c`)
- **Verification:** `rerun_check.py` 397/397 PASS, `IWEITSENG` acrostic PASS, 3 Crossref-verified DOIs (`10.1504/ijde.2011.048133`, `10.4304/jsw.6.5.915-922`, `10.1016/j.matpr.2019.05.101`)
- **Keywords:** straight bevel gear, face width, cone distance, tangential tooth load, Lewis equation, bevel factor, limiting wear load, overhung pinion shaft, analytical optimization, machine elements

## Summary

Within an idealized Lewis bending, limiting-wear and pinion-shaft strength model of a straight bevel gear pair with a prescribed outer cone distance \(L\), prescribed tooth numbers \(z_1\) and \(z_2\) and a prescribed diameter \(d_s\) and bearing position \(e\) of the overhung pinion shaft, this preprint determines the face width \(b\) that maximizes the tangential tooth load when pinion-tooth bending, gear-tooth bending, tooth wear and the combined bending and torsion of the pinion shaft are considered and the face width is restricted to admissible bounds \(b_{\mathrm{lo}}\le b\le b_{\mathrm{hi}}\). The tooth branch is \(F_T(b)=\min(F_{bp}(b),F_{bg}(b),F_w(b))\), and the pinion-shaft capacity is \(F_s(b)\). The attainable load is \(F=\min(F_T,F_s)\). The unconstrained maximizer is the peak of the shaft capacity if the shaft capacity there does not exceed the tooth branch, and otherwise the intersection of the decreasing shaft capacity with the tooth branch to the right of that peak. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Tooth branch

On \((0,L/2]\), \(F_{bp}\), \(F_{bg}\), \(F_w\) and \(F_T\) are strictly increasing, and \(F_T(b)\to 0\) as \(b\to 0^+\). A larger face width gives a longer tooth, while the bevel factor \((L-b)/L\) decreases only moderately while the face width does not exceed one third of the cone distance. The wear capacity is proportional to the face width.

### Lemma 2 — Shaft capacity

The shaft capacity \(F_s\) is strictly increasing on \((0,b_v]\) and strictly decreasing on \([b_v,L/2]\) when \(0<b_v<L/2\); it is strictly decreasing on \((0,L/2]\) when \(b_v\le 0\), and strictly increasing on \((0,L/2]\) when \(b_v\ge L/2\). Moreover \(F_s(0)>0\). A wider face moves the mean section of the teeth farther from the nearer bearing and increases the overhang, unless the shaft capacity is still on the rising part of its curve.

### Lemma 3 — Intersections

A point \(b\in(0,L/2]\) satisfies \(F_s(b)=F_{bp}(b)\) only if it is a root of a polynomial equation of degree six, and it satisfies \(F_s(b)=F_w(b)\) only if it is a root of a polynomial equation of degree four. The equation for the gear-tooth bending capacity is the degree-six equation with the gear-tooth coefficient in place of the pinion-tooth coefficient. Setting the shaft capacity equal to a tooth capacity and clearing the square root and the denominators gives these polynomial equations.

### Theorem 1 — Unconstrained optimum

The maximizer \(b_u\) of \(F\) on \((0,L/2]\) is unique. If \(0<b_v<L/2\) and \(F_s(b_v)\le F_T(b_v)\), then \(b_u=b_v\). Otherwise, if the shaft capacity meets the tooth branch at some point to the right of \(\max(b_v,0)\), then \(b_u\) is that intersection, a root of one of the equations of Lemma 3. Otherwise \(b_u=L/2\). Moreover \(F\) is strictly increasing on \((0,b_u]\) and strictly decreasing on \([b_u,L/2]\).

### Theorem 2 — Optimum on an admissible interval

Let \([b_{\mathrm{lo}},b_{\mathrm{hi}}]\) be an admissible interval in \((0,L/2]\). The maximizer of \(F\) on \([b_{\mathrm{lo}},b_{\mathrm{hi}}]\) is
\[
b^{*}=\operatorname{median}(b_{\mathrm{lo}},b_u,b_{\mathrm{hi}}).
\]
The tangential tooth load therefore has a single maximum at the unconstrained maximizer if that maximizer lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Dependence on the data

Suppose that the unconstrained maximizer is an intersection \(b_x\) at which the shaft capacity is strictly decreasing. Then \(b_x\) increases as \(d_s\) or \(\tau_a\) increases, and decreases as the coefficient of the governing tooth capacity increases. If \(L\), \(e\), \(d_s\) and \(b\) are scaled by one factor and the tooth numbers, stresses and wear factor are unchanged, the intersection scales by the same factor, so \(b_x/L\) is unchanged.

Numerical maximization over the face width for a range of cone distances, tooth numbers, shaft diameters, bearing distances, allowable shaft stresses, tooth stresses, wear factors and admissible bounds, together with illustrative cases, agrees with the analytical rules. Over 3000 random pairs the analytical maximizer agreed with the numerical maximizer in 3000 of 3000 pairs. In the reference pair with \(L=150\,\mathrm{mm}\), \(z_1=18\), \(z_2=54\), \(S_{bp}=S_{bg}=100\,\mathrm{MPa}\), \(K=1.0\,\mathrm{MPa}\), \(d_s=36\,\mathrm{mm}\), \(e=30\,\mathrm{mm}\), \(\tau_a=40\,\mathrm{MPa}\) and bounds \([6.3m,\min(L/3,9.5m)]\), pinion-tooth bending governs the tooth branch and \(b^{*}=37.873\,\mathrm{mm}\) with \(F^{*}=4.966\,\mathrm{kN}\). The lower bound \(6.3m\) gives \(8.68\%\) less, \(7m\) gives \(1.74\%\) less, and the upper bound \(L/3\) gives \(9.76\%\) less. When the admissible interval starts above the intersection, as with bounds \(46\le b\le 50\,\mathrm{mm}\), the optimum is the lower bound \(b^{*}=46.000\,\mathrm{mm}\). A face width slightly larger than the reference optimum is less costly than one equally far smaller, because the load falls faster below the optimum than above it.

## Abstract

In a straight bevel gear pair with shafts at right angles, the face width changes the length of the teeth along the pitch cone, the bevel factor of the Lewis equation and the overhang of an overhung pinion shaft when the outer cone distance is prescribed. Within an idealized Lewis bending, limiting-wear and pinion-shaft strength model of a straight bevel gear pair with a prescribed outer cone distance, prescribed tooth numbers and a prescribed diameter and bearing position of the overhung pinion shaft, this work determines the face width that maximizes the tangential tooth load when pinion-tooth bending, gear-tooth bending, tooth wear and the combined bending and torsion of the pinion shaft are considered and the face width is restricted to admissible bounds. Evaluating the tooth capacities shows that the tangential loads allowed by the bending of the pinion teeth, the bending of the gear teeth and tooth wear increase with the face width on the admissible range, because the face width enters these capacities directly and the bevel factor decreases only moderately while the face width does not exceed one third of the cone distance. If the pinion shaft limits the load, the corresponding capacity decreases as the face width increases whenever the face width lies to the right of the peak of the shaft capacity, because a wider face moves the mean section of the teeth farther from the nearer bearing and increases the overhang. The attainable load, the minimum of the tooth branch and the shaft capacity, has a single maximum, which is the peak of the shaft capacity if the shaft capacity there does not exceed the tooth branch, and otherwise the intersection of the decreasing shaft capacity with the tooth branch to the right of that peak. Setting the shaft capacity equal to a tooth capacity and clearing the square root and the denominators gives a polynomial equation, and the intersection with a bending capacity is a root of an equation of degree six, while the intersection with the wear capacity is a root of an equation of degree four. Enforcing the admissible bounds shows that, because the attainable load has a single maximum, the optimum on admissible bounds is the admissible value nearest to the unconstrained maximizer, that is, the median of the lower bound, the unconstrained maximizer and the upper bound. Numerical maximization over the face width for a range of cone distances, tooth numbers, shaft diameters, bearing distances, allowable shaft stresses, tooth stresses, wear factors and admissible bounds, together with illustrative cases, agrees with the analytical rules. Given the idealizations of the Lewis equation with the bevel factor, the limiting wear load, tooth forces acting at the mean radius, an overhung pinion shaft of prescribed diameter and a CPU-only calculation, these relations describe the face-width optimum of this model rather than a design rule for a particular bevel gear pair.

## Related DOIs

- [10.1504/ijde.2011.048133](https://doi.org/10.1504/ijde.2011.048133)
- [10.4304/jsw.6.5.915-922](https://doi.org/10.4304/jsw.6.5.915-922)
- [10.1016/j.matpr.2019.05.101](https://doi.org/10.1016/j.matpr.2019.05.101)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 8 tables, 6 references (3 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the manuscript was cross-checked with Gemini and then revised to unify the outer-pitch-circle load basis across the tooth and shaft models; the author reviewed and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with arXiv, Europe PMC and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages; Semantic Scholar and OpenAlex requests were rate-limited during the automated search. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Face-Width Optimum of a Straight Bevel Gear Pair for Maximum Tangential Tooth Load at Prescribed Outer Cone Distance, Tooth Numbers and Pinion-Shaft Dimensions under Tooth-Bending, Tooth-Wear and Overhung Pinion-Shaft Strength Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25629280](https://doi.org/10.5281/zenodo.25629280)

```bibtex
@misc{tseng2026b280,
  author       = {TSENG, I-WEI},
  title        = {Analytical Face-Width Optimum of a Straight Bevel Gear Pair for Maximum Tangential Tooth Load at Prescribed Outer Cone Distance, Tooth Numbers and Pinion-Shaft Dimensions under Tooth-Bending, Tooth-Wear and Overhung Pinion-Shaft Strength Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25629280},
  url          = {https://doi.org/10.5281/zenodo.25629280},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25629279. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
