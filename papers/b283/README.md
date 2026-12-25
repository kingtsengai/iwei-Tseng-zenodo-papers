# Analytical Bolt-Diameter Optimum of a Rigid Flange Coupling for Maximum Transmitted Torque at Prescribed Bolt Number, Bolt-Circle Diameter and Flange Thickness under Bolt-Shear, Bolt-Crushing and Flange-Shear Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25632266.svg)](https://doi.org/10.5281/zenodo.25632266)

- **Series:** #295
- **ID:** `b283`
- **Zenodo record:** [https://zenodo.org/records/25632266](https://zenodo.org/records/25632266)
- **DOI:** [10.5281/zenodo.25632266](https://doi.org/10.5281/zenodo.25632266)
- **Concept DOI:** [10.5281/zenodo.25632265](https://doi.org/10.5281/zenodo.25632265)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 190,481 bytes; MD5 `109976344435d7466f806a381a1689c0`)
- **Verification:** `rerun_check.py` 1080/1080 PASS, `IWEITSENG` acrostic PASS, 5 Crossref-verified DOIs (`10.5957/pss-1994-004`, `10.4028/www.scientific.net/amm.371.652`, `10.1063/5.0024913`, `10.3389/fmats.2022.1094596`, `10.70322/amsm.2025.10011`)
- **Keywords:** rigid flange coupling, bolt diameter, coupling bolts, bolt shear, bolt crushing, flange shear, bolt circle, net section, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of a rigid flange coupling with fitted bolts, a prescribed number of bolts \(n\), a prescribed bolt-circle diameter \(D\) and a prescribed flange thickness \(t\), this preprint determines the bolt diameter \(d\) that maximizes the torque transmitted by the bolted joint when bolt shear, bolt crushing and flange shear on the net section at the bolt circle are limited and the bolt diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The torque allowed by bolt shear is \(T_s(d)=A_s d^2\) with \(A_s=n\pi D\tau_b/8\), the torque allowed by bolt crushing is \(T_c(d)=A_c d\) with \(A_c=n D t\sigma_c/2\), and the torque allowed by flange shear is \(T_f(d)=A_f-B_f d\) with \(A_f=\pi D^2 t\tau_f/2\) and \(B_f=n D t\tau_f/2\). The attainable torque is \(T(d)=\min\{T_s(d),T_c(d),T_f(d)\}\) on \(0<d<\pi D/n\). Bolt shear allows the same torque as bolt crushing at \(d_{sc}=A_c/A_s=4t\sigma_c/(\pi\tau_b)\). The unconstrained maximizer is the crushing-flange transition \(d_{cf}=\pi D\tau_f/(n(\sigma_c+\tau_f))\) if \(d_{cf}\ge d_{sc}\), and otherwise the positive root \(d_{sf}\) of \(n\pi\tau_b d^2/4+n t\tau_f d-\pi D t\tau_f=0\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Shape of the attainable torque

Let \(T_b(d)=\min\{T_s(d),T_c(d)\}\). Then \(T_b\) is continuous and strictly increasing on \((0,\pi D/n)\), \(T_f\) is continuous and strictly decreasing, and \(T=\min\{T_b,T_f\}\) has a single maximum at the unique root \(d_u\) of \(T_b(d)=T_f(d)\). The root is \(d_u=d_{cf}\) if \(d_{cf}\ge d_{sc}\), and \(d_u=d_{sf}\) if \(d_{cf}<d_{sc}\). \(T\) is strictly increasing on \((0,d_u]\) and strictly decreasing on \([d_u,\pi D/n)\). At \(d_u\) the governing bolt limit equals the flange-shear limit, and the governing bolt limit is bolt crushing if \(d_{cf}\ge d_{sc}\) and bolt shear if \(d_{cf}<d_{sc}\). If the bolt diameter is small, the bolts are weak in shear or crushing, and if the bolt diameter is large, the holes remove a large part of the flange section at the bolt circle, so the attainable torque rises and then falls as the bolt diameter increases.

### Theorem 1 — Unconstrained optimum

The maximizer \(d_u\) of \(T\) on \((0,\pi D/n)\) is unique. If \(d_{cf}\ge d_{sc}\), the maximum torque is \(T(d_u)=\pi D^2 t\sigma_c\tau_f/(2(\sigma_c+\tau_f))\), which does not depend on the number of bolts, and the ratio \(d_u/D=\pi\tau_f/(n(\sigma_c+\tau_f))\) does not depend on \(D\), \(t\), or \(\tau_b\).

### Theorem 2 — Optimum on an admissible interval

Let \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) be an admissible interval with \(0<d_{\mathrm{lo}}\le d_{\mathrm{hi}}<\pi D/n\). The maximizer of \(T\) on \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) is
\[
d^{*}=\operatorname{median}(d_{\mathrm{lo}},d_u,d_{\mathrm{hi}}).
\]
The transmitted torque therefore has a single maximum at the unconstrained maximizer if that maximizer lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Dependence on the data

The crushing-flange transition \(d_{cf}\) is proportional to \(D\), inversely proportional to \(n\), independent of \(t\) and \(\tau_b\), and increasing in \(\tau_f/\sigma_c\). The shear-crushing diameter \(d_{sc}\) is proportional to \(t\sigma_c/\tau_b\). The shear-flange transition \(d_{sf}\) increases with \(t\), \(D\) and \(\tau_f\) and decreases with \(n\) and \(\tau_b\). If the flange thickness increases while the other data are fixed, the optimum is \(d_{cf}\) while \(t\le t_{tr}\), and \(d_{sf}\) while \(t>t_{tr}\), where \(t_{tr}=\pi\tau_b d_{cf}/(4\sigma_c)\).

### Proposition 2 — Constant limits

Suppose that the shaft, the key or the hub imposes a torque limit \(T_0\) that does not depend on the bolt diameter, and that the transmitted torque is \(\min\{T(d),T_0\}\). If \(T_0\ge T(d^{*})\), the optimum is unchanged. If \(T_0<T(d^{*})\), the maximum transmitted torque is \(T_0\), and it is attained for every admissible bolt diameter at which \(T(d)\ge T_0\). These diameters form a closed interval, the plateau, whose smallest diameter is the smallest admissible solution of \(T_b(d)=T_0\) and whose largest diameter is the largest admissible solution of \(T_f(d)=T_0\).

Numerical maximization over the bolt diameter for a range of bolt numbers, bolt-circle diameters, flange thicknesses, allowable stresses and admissible bounds, together with illustrative cases and standard bolt diameters, agrees with the analytical rules. Over 3000 random cases the analytical maximizer agreed with the numerical maximizer in 3000 of 3000 cases. In the reference coupling with \(n=6\), \(D=160\,\mathrm{mm}\), \(t=10\,\mathrm{mm}\), \(\tau_b=50\,\mathrm{MPa}\), \(\sigma_c=60\,\mathrm{MPa}\), \(\tau_f=20\,\mathrm{MPa}\) and bounds \([8,30]\,\mathrm{mm}\), \(d^{*}=20.944\,\mathrm{mm}\) with \(T^{*}=6.032\,\mathrm{kN\,m}\). The lower bound \(8\,\mathrm{mm}\) gives \(80.000\%\) less, and the nearest standard diameters \(20\,\mathrm{mm}\) and \(24\,\mathrm{mm}\) give \(4.507\%\) and \(4.864\%\) less. When the admissible interval starts above the unconstrained maximizer, as with bounds \(22\le d\le 30\,\mathrm{mm}\), the optimum is the lower bound \(d^{*}=22.000\,\mathrm{mm}\). A diameter slightly smaller than the reference optimum is more costly than one equally far larger, because the torque falls faster below the optimum than above it.

## Abstract

In a rigid flange coupling, the bolt diameter changes the shear area and the bearing area of the bolts and the material left in the flange between the bolt holes, when the number of bolts, the bolt-circle diameter and the flange thickness are prescribed. Within an idealized nominal-stress model of a rigid flange coupling with fitted bolts, this work determines the bolt diameter that maximizes the torque transmitted by the bolted joint when bolt shear, bolt crushing and flange shear on the net section at the bolt circle are limited and the bolt diameter is restricted to admissible bounds. Evaluating the bolt branches shows that the torque allowed by bolt shear increases with the square of the bolt diameter and the torque allowed by bolt crushing increases in proportion to the bolt diameter, whereas the torque allowed by flange shear decreases linearly with the bolt diameter because each hole removes a width equal to the bolt diameter. If the bolt diameter is small, the bolts are weak in shear or crushing, and if the bolt diameter is large, the holes remove a large part of the flange section at the bolt circle, so the attainable torque rises and then falls as the bolt diameter increases. The attainable torque has a single maximum, at the bolt diameter where the smaller of the bolt-shear and bolt-crushing limits equals the flange-shear limit, and this transition is either the positive root of a quadratic equation or a ratio of the bolt-circle circumference to the number of bolts. Solving the transition conditions gives the unconstrained maximizer in closed form, and shows that the governing bolt limit at the transition is bolt crushing when the crushing-flange transition lies beyond the bolt diameter at which bolt shear and bolt crushing are equal, and bolt shear otherwise. Enforcing the admissible bounds shows that, because the attainable torque has a single maximum, the optimum on admissible bounds is the admissible value nearest to the unconstrained maximizer, that is, the median of the lower bound, the unconstrained maximizer and the upper bound. Numerical maximization over the bolt diameter for a range of bolt numbers, bolt-circle diameters, flange thicknesses, allowable stresses and admissible bounds, together with illustrative cases and standard bolt diameters, agrees with the analytical rules. Given the idealizations of fitted bolts that share the torque equally, uniform nominal shear and crushing stresses, a flange section reduced by the bolt diameters, prescribed bolt number, bolt circle and flange thickness, and a CPU-only calculation, these relations describe the bolt-diameter optimum of this model rather than a design rule for a particular flange coupling.

## Related DOIs

- [10.5957/pss-1994-004](https://doi.org/10.5957/pss-1994-004)
- [10.4028/www.scientific.net/amm.371.652](https://doi.org/10.4028/www.scientific.net/amm.371.652)
- [10.1063/5.0024913](https://doi.org/10.1063/5.0024913)
- [10.3389/fmats.2022.1094596](https://doi.org/10.3389/fmats.2022.1094596)
- [10.70322/amsm.2025.10011](https://doi.org/10.70322/amsm.2025.10011)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 9 tables, 7 references (5 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot); the manuscript was cross-checked with Gemini; the author reviewed the comments and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar, OpenAlex, arXiv, Europe PMC and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Bolt-Diameter Optimum of a Rigid Flange Coupling for Maximum Transmitted Torque at Prescribed Bolt Number, Bolt-Circle Diameter and Flange Thickness under Bolt-Shear, Bolt-Crushing and Flange-Shear Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25632266](https://doi.org/10.5281/zenodo.25632266)

```bibtex
@misc{tseng2026b283,
  author       = {TSENG, I-WEI},
  title        = {Analytical Bolt-Diameter Optimum of a Rigid Flange Coupling for Maximum Transmitted Torque at Prescribed Bolt Number, Bolt-Circle Diameter and Flange Thickness under Bolt-Shear, Bolt-Crushing and Flange-Shear Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25632266},
  url          = {https://doi.org/10.5281/zenodo.25632266},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25632265. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
