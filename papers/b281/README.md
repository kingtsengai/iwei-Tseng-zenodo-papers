# Analytical Rope-Diameter Optimum of a Wire Rope Running over a Sheave for Maximum Axial Load at Prescribed Sheave Diameter and Rope Construction under the Combined Direct-Tension and Bending-Stress Limit

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25630132.svg)](https://doi.org/10.5281/zenodo.25630132)

- **Series:** #293
- **ID:** `b281`
- **Zenodo record:** [https://zenodo.org/records/25630132](https://zenodo.org/records/25630132)
- **DOI:** [10.5281/zenodo.25630132](https://doi.org/10.5281/zenodo.25630132)
- **Concept DOI:** [10.5281/zenodo.25630131](https://doi.org/10.5281/zenodo.25630131)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 205,548 bytes; MD5 `9061b0ffa42dddfae04dc864863892aa`)
- **Verification:** `rerun_check.py` 1448/1448 PASS, `IWEITSENG` acrostic PASS, 3 Crossref-verified DOIs (`10.1115/1.3259010`, `10.1115/1.2919327`, `10.1007/s12597-020-00468-3`)
- **Keywords:** wire rope, rope diameter, sheave diameter, bending stress, effective stress, Reuleaux formula, sheave-to-rope diameter ratio, rope self-weight, analytical optimization, machine elements

## Summary

Within an idealized effective-stress model of a wire rope of prescribed construction running over a sheave of prescribed tread diameter \(D\), this preprint determines the rope diameter \(d\) that maximizes the axial load when the sum of the direct tensile stress and the Reuleaux bending stress is limited by an allowable effective stress \(\sigma_a\) and the rope diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\) given by the suggested and minimum sheave-to-rope diameter ratios. For a given construction, the outer-wire diameter is \(d_w=kd\) and the metallic area is \(A=cd^2\). The allowed load is \(W(d)=cd^2(\sigma_a-\beta d)\) with \(\beta=E_rk/D\), on \(0<d<d_z=\sigma_a/\beta\). The unconstrained maximizer is \(d_u=2\sigma_a/(3\beta)=2\sigma_a D/(3E_rk)\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Shape of the allowed load

On \((0,d_z)\), \(W\) is positive, \(W(d)\to 0\) as \(d\to 0^+\) and as \(d\to d_z^-\), and \(W\) has only one stationary point \(d_u=2\sigma_a/(3\beta)=2d_z/3\). \(W\) is strictly increasing on \((0,d_u]\) and strictly decreasing on \([d_u,d_z)\). At \(d_u\) the bending stress is \(\sigma_b=2\sigma_a/3\) and the direct stress is \(\sigma_d=\sigma_a/3\). If the rope is thin, the metallic area is small, and if the rope is thick, the bending stress uses up a large part of the allowable effective stress, so the allowed load rises and then falls as the rope diameter increases.

### Theorem 1 — Unconstrained optimum

The maximizer \(d_u\) of \(W\) on \((0,d_z)\) is unique. The sheave-to-rope diameter ratio at this maximizer is \(D/d_u=3E_rk/(2\sigma_a)\), which does not depend on the sheave diameter \(D\). The maximum load is \(W(d_u)=\frac13 c\sigma_a d_u^2=4c\sigma_a^3 D^2/(27 E_r^2 k^2)\).

### Theorem 2 — Optimum on an admissible interval

Let \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) be an admissible interval in \((0,d_z)\). The maximizer of \(W\) on \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) is
\[
d^{*}=\operatorname{median}(d_{\mathrm{lo}},d_u,d_{\mathrm{hi}}).
\]
The axial load therefore has a single maximum at the unconstrained maximizer if that maximizer lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Dependence on the data

The unconstrained maximizer \(d_u\) increases in proportion to \(\sigma_a\) and to \(D\), and decreases in proportion to \(E_r\) and to \(k\). The ratio \(D/d_u\) increases as \(\sigma_a\) decreases. If a rope of suspended length \(\ell\) is considered, the lifted load is \(P(d)=W(d)-q\ell d^2\). If \(c\sigma_a>\mu\) with \(\mu=q\ell\), the lifted load has the unique unconstrained maximizer \(d_u=2(c\sigma_a-\mu)/(3c\beta)\), which decreases as the suspended length \(\ell\) increases, and the median rule applies on an admissible interval in \((0,(c\sigma_a-\mu)/(c\beta))\). If \(c\sigma_a\le\mu\), the lifted load is negative and decreasing on the admissible interval, and its maximum is at \(d_{\mathrm{lo}}\).

Numerical maximization over the rope diameter for a range of sheave diameters, allowable effective stresses, rope constructions, rope moduli, suspended rope lengths and admissible bounds, together with illustrative cases, agrees with the analytical rules. Over 3000 random cases the analytical maximizer agreed with the numerical maximizer in 3000 of 3000 cases. In the reference rope with \(D=800\,\mathrm{mm}\), \(\sigma_a=200\,\mathrm{MPa}\), \(E_r=84\,000\,\mathrm{MPa}\), \(k=0.063\), \(c=0.38\) and bounds \([D/51,D/34]\), \(d^{*}=20.156\,\mathrm{mm}\) with \(W^{*}=10.292\,\mathrm{kN}\) and \(D/d^{*}=39.69\). The lower bound \(D/51\) gives \(12.57\%\) less, and the upper bound \(D/34\) gives \(9.34\%\) less. When the admissible interval starts above the unconstrained maximizer, as with bounds \(21.000\le d\le 23.529\,\mathrm{mm}\), the optimum is the lower bound \(d^{*}=21.000\,\mathrm{mm}\). A diameter slightly smaller than the reference optimum is less costly than one equally far larger, because the load falls faster above the optimum than below it.

## Abstract

In a wire rope that runs over a sheave, the rope diameter changes the metallic area that carries the axial load and the bending stress induced in the wires when the rope bends over the sheave, if the sheave diameter is prescribed. Within an idealized effective-stress model of a wire rope of prescribed construction running over a sheave of prescribed diameter, this work determines the rope diameter that maximizes the axial load when the sum of the direct tensile stress and the Reuleaux bending stress is limited by an allowable effective stress and the rope diameter is restricted to admissible bounds given by the suggested and minimum sheave-to-rope diameter ratios. Evaluating the allowed load shows that it equals the metallic area times the difference between the allowable effective stress and the bending stress, so that it is proportional to the square of the rope diameter times a factor that decreases linearly with the rope diameter, because the wire diameter is proportional to the rope diameter. If the rope is thin, the metallic area is small, and if the rope is thick, the bending stress uses up a large part of the allowable effective stress, so the allowed load rises and then falls as the rope diameter increases. The allowed load has a single maximum, at the diameter equal to two thirds of the diameter at which the bending stress alone reaches the allowable effective stress, and at this maximum the bending stress is two thirds of the allowable effective stress. Solving the stationarity condition gives the unconstrained maximizer in closed form as two thirds of the allowable effective stress multiplied by the sheave diameter and divided by the product of the rope modulus and the wire-to-rope diameter ratio, so that the sheave-to-rope diameter ratio at the unconstrained maximizer does not depend on the sheave diameter. Enforcing the admissible bounds shows that, because the allowed load has a single maximum, the optimum on admissible bounds is the admissible value nearest to the unconstrained maximizer, that is, the median of the lower bound, the unconstrained maximizer and the upper bound. Numerical maximization over the rope diameter for a range of sheave diameters, allowable effective stresses, rope constructions, rope moduli, suspended rope lengths and admissible bounds, together with illustrative cases, agrees with the analytical rules. Given the idealizations of the Reuleaux bending stress, a metallic area proportional to the square of the rope diameter, an effective stress equal to the sum of the direct and bending stresses, a prescribed sheave diameter and a CPU-only calculation, these relations describe the rope-diameter optimum of this model rather than a design rule for a particular wire rope.

## Related DOIs

- [10.1115/1.3259010](https://doi.org/10.1115/1.3259010)
- [10.1115/1.2919327](https://doi.org/10.1115/1.2919327)
- [10.1007/s12597-020-00468-3](https://doi.org/10.1007/s12597-020-00468-3)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 9 tables, 6 references (3 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot); the manuscript was cross-checked with Gemini; the author reviewed the comments and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with arXiv, Europe PMC and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages; Semantic Scholar and OpenAlex requests were rate-limited during the automated search. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Rope-Diameter Optimum of a Wire Rope Running over a Sheave for Maximum Axial Load at Prescribed Sheave Diameter and Rope Construction under the Combined Direct-Tension and Bending-Stress Limit*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25630132](https://doi.org/10.5281/zenodo.25630132)

```bibtex
@misc{tseng2026b281,
  author       = {TSENG, I-WEI},
  title        = {Analytical Rope-Diameter Optimum of a Wire Rope Running over a Sheave for Maximum Axial Load at Prescribed Sheave Diameter and Rope Construction under the Combined Direct-Tension and Bending-Stress Limit},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25630132},
  url          = {https://doi.org/10.5281/zenodo.25630132},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25630131. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
