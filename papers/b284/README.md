# Analytical Shaft-Diameter Optimum of a Muff Coupling for Maximum Transmitted Torque at Prescribed Sleeve Outer Diameter and Sleeve Length under Shaft-Torsion, Key-Shear, Key-Crushing and Sleeve-Torsion Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25633099.svg)](https://doi.org/10.5281/zenodo.25633099)

- **Series:** #296
- **ID:** `b284`
- **Zenodo record:** [https://zenodo.org/records/25633099](https://zenodo.org/records/25633099)
- **DOI:** [10.5281/zenodo.25633099](https://doi.org/10.5281/zenodo.25633099)
- **Concept DOI:** [10.5281/zenodo.25633098](https://doi.org/10.5281/zenodo.25633098)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 202,988 bytes; MD5 `26b4c05d7dd748b012ffe10314770155`)
- **Verification:** 3000/3000 random-case agreement, 5 Crossref-verified DOIs (`10.1115/1.3423201`, `10.1201/9781482292275-12`, `10.1002/9781119276081.ch13`, `10.1017/9781316822586.021`, `10.1201/9781420009491-11`)
- **Keywords:** muff coupling, sleeve coupling, shaft diameter, sleeve torsion, key crushing, key shear, hollow shaft, analytical optimization, closed form, machine elements

## Summary

Within an idealized nominal-stress model of a muff coupling with a rectangular sunk key in each shaft, a prescribed sleeve outer diameter \(D\) and a prescribed sleeve length \(L\), this preprint determines the shaft diameter \(d\) that maximizes the transmitted torque when shaft torsion, key shear, key crushing and sleeve torsion are limited and the shaft diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The torque allowed by shaft torsion is \(T_{\mathrm{sh}}(d)=(\pi/16)\tau_s d^3\). The keys are proportioned to the shaft, with width \(w=d/4\), thickness \(t_k=d/6\) and length \(l=L/2\) in each shaft, so the torque allowed by key shear is \(T_{\mathrm{ks}}(d)=(L\tau_k/16)d^2\) and the torque allowed by key crushing is \(T_{\mathrm{kc}}(d)=(L\sigma_c/48)d^2\). The governing key limit is \(T_k(d)=A_k d^2\) with \(A_k=\min\{L\tau_k/16,L\sigma_c/48\}\). The sleeve is treated as a hollow shaft, and the torque allowed by sleeve torsion is \(T_m(d)=(\pi/16)\tau_m(D^4-d^4)/D\). The attainable torque is \(T(d)=\min\{T_{\mathrm{sh}}(d),T_{\mathrm{ks}}(d),T_{\mathrm{kc}}(d),T_m(d)\}\) on \(0<d<D\). Shaft torsion allows the same torque as the governing key limit at \(d_{\mathrm{sk}}=16A_k/(\pi\tau_s)\). The unconstrained maximizer is the key-sleeve intersection \(d_{\mathrm{km}}\) if \(d_{\mathrm{km}}\ge d_{\mathrm{sk}}\), and otherwise the unique positive root \(d_{\mathrm{sm}}\) of \(\tau_m d^4+\tau_s D d^3-\tau_m D^4=0\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Shape of the attainable torque

Let \(T_r(d)=\min\{T_{\mathrm{sh}}(d),T_k(d)\}\). Then \(T_r\) is continuous and strictly increasing on \((0,D)\), \(T_m\) is continuous and strictly decreasing, and \(T=\min\{T_r,T_m\}\) has a single maximum at the unique root \(d_u\) of \(T_r(d)=T_m(d)\). The root is \(d_u=d_{\mathrm{km}}\) if \(d_{\mathrm{km}}\ge d_{\mathrm{sk}}\), and \(d_u=d_{\mathrm{sm}}\) if \(d_{\mathrm{km}}<d_{\mathrm{sk}}\). \(T\) is strictly increasing on \((0,d_u]\) and strictly decreasing on \([d_u,D)\). At \(d_u\) the governing rising limit equals the sleeve-torsion limit, and the governing rising limit is the governing key limit if \(d_{\mathrm{km}}\ge d_{\mathrm{sk}}\) and shaft torsion if \(d_{\mathrm{km}}<d_{\mathrm{sk}}\). If the shaft diameter is small, the shafts or the keys are weak, and if the shaft diameter is large, the sleeve wall is thin, so the attainable torque rises and then falls as the shaft diameter increases.

### Theorem 1 — Unconstrained optimum

The maximizer \(d_u\) of \(T\) on \((0,D)\) is unique. The ratio \(d_{\mathrm{sm}}/D\) depends only on the stress ratio \(\tau_s/\tau_m\). At a shaft-sleeve optimum the maximum torque is \(T(d_{\mathrm{sm}})=(\pi/16)\tau_s d_{\mathrm{sm}}^3\), which does not depend on the sleeve length or on the key stresses.

### Theorem 2 — Optimum on an admissible interval

Let \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) be an admissible interval with \(0<d_{\mathrm{lo}}\le d_{\mathrm{hi}}<D\). The maximizer of \(T\) on \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) is
\[
d^{*}=\operatorname{median}(d_{\mathrm{lo}},d_u,d_{\mathrm{hi}}).
\]
The transmitted torque therefore has a single maximum at the unconstrained maximizer if that maximizer lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Dependence on the data

The diameter \(d_{\mathrm{sk}}\) is proportional to \(A_k\) and inversely proportional to \(\tau_s\), and \(A_k\) is proportional to \(L\). The key-sleeve intersection \(d_{\mathrm{km}}\) increases with \(D\) and \(\tau_m\) and decreases with \(A_k\). The shaft-sleeve intersection \(d_{\mathrm{sm}}\) is proportional to \(D\) and increases with \(\tau_m/\tau_s\). If the sleeve length increases while the other data are fixed, the optimum is \(d_{\mathrm{km}}\) while \(L\le L_{\mathrm{tr}}\), and \(d_{\mathrm{sm}}\) while \(L>L_{\mathrm{tr}}\), where \(L_{\mathrm{tr}}\) is the sleeve length at which \(d_{\mathrm{km}}=d_{\mathrm{sm}}\).

### Proposition 2 — Constant limits

Suppose that another part of the drive imposes a torque limit \(T_0\) that does not depend on the shaft diameter, and that the transmitted torque is \(\min\{T(d),T_0\}\). If \(T_0\ge T(d^{*})\), the optimum is unchanged. If \(T_0<T(d^{*})\), the maximum transmitted torque is \(T_0\), and it is attained for every admissible shaft diameter at which \(T(d)\ge T_0\). These diameters form a closed interval, the plateau, whose smallest diameter is the smallest admissible solution of \(T_r(d)=T_0\) and whose largest diameter is the largest admissible solution of \(T_m(d)=T_0\).

Numerical maximization over the shaft diameter for a range of sleeve outer diameters, sleeve lengths, allowable stresses and admissible bounds, together with illustrative cases and standard shaft diameters, agrees with the analytical rules. Over 3000 random cases the analytical maximizer agreed with the numerical maximizer in 3000 of 3000 cases. In the reference coupling with \(D=100\,\mathrm{mm}\), \(L=300\,\mathrm{mm}\), \(\tau_s=40\,\mathrm{MPa}\), \(\tau_k=40\,\mathrm{MPa}\), \(\sigma_c=60\,\mathrm{MPa}\), \(\tau_m=12\,\mathrm{MPa}\) and bounds \([30,85]\,\mathrm{mm}\), \(d^{*}=69.442\,\mathrm{mm}\) with \(T^{*}=1.808\,\mathrm{kN\,m}\). The lower bound \(30\,\mathrm{mm}\) gives \(88.273\%\) less, and the nearest standard diameters \(70\,\mathrm{mm}\) and \(65\,\mathrm{mm}\) give \(0.986\%\) and \(12.383\%\) less. When the admissible interval ends below the unconstrained maximizer, as with \(D=120\,\mathrm{mm}\) and upper bound \(85\,\mathrm{mm}\), the optimum is the upper bound \(d^{*}=85.000\,\mathrm{mm}\). A diameter slightly smaller than the reference optimum is more costly than one equally far larger, because the torque falls faster below the optimum than above it.

## Abstract

In a muff coupling, the shaft diameter changes the torsional strength of the shafts, the shear and crushing strength of the keys that are proportioned to the shaft, and the torsional strength of the sleeve, when the sleeve outer diameter and the sleeve length are prescribed. Within an idealized nominal-stress model of a muff coupling with a rectangular sunk key in each shaft, this work determines the shaft diameter that maximizes the transmitted torque when shaft torsion, key shear, key crushing and sleeve torsion are limited and the shaft diameter is restricted to admissible bounds. Evaluating the limits shows that the torque allowed by shaft torsion increases with the cube of the shaft diameter and the torque allowed by the keys increases with the square of the shaft diameter, whereas the torque allowed by sleeve torsion decreases as the shaft diameter increases because the bore of the sleeve grows. If the shaft diameter is small, the shafts or the keys are weak, and if the shaft diameter is large, the sleeve wall is thin, so the attainable torque rises and then falls as the shaft diameter increases. The attainable torque has a single maximum, at the shaft diameter where the smaller of the shaft-torsion and key limits equals the sleeve-torsion limit, and this transition is either the square root of a positive root of a quadratic equation in the squared shaft diameter or the unique positive root of a quartic equation. Solving the transition conditions gives the unconstrained maximizer in closed form, and shows that the governing rising limit at the transition is the key limit when the key-sleeve transition lies beyond the shaft diameter at which shaft torsion and the governing key limit are equal, and shaft torsion otherwise. Enforcing the admissible bounds shows that, because the attainable torque has a single maximum, the optimum on admissible bounds is the admissible value nearest to the unconstrained maximizer, that is, the median of the lower bound, the unconstrained maximizer and the upper bound. Numerical maximization over the shaft diameter for a range of sleeve outer diameters, sleeve lengths, allowable stresses and admissible bounds, together with illustrative cases and standard shaft diameters, agrees with the analytical rules. Given the idealizations of nominal torsional, shear and crushing stresses, keys proportioned to the shaft diameter, a sleeve treated as a hollow shaft, prescribed sleeve outer diameter and sleeve length, and a CPU-only calculation, these relations describe the shaft-diameter optimum of this model rather than a design rule for a particular muff coupling.

## Related DOIs

- [10.1115/1.3423201](https://doi.org/10.1115/1.3423201)
- [10.1201/9781482292275-12](https://doi.org/10.1201/9781482292275-12)
- [10.1002/9781119276081.ch13](https://doi.org/10.1002/9781119276081.ch13)
- [10.1017/9781316822586.021](https://doi.org/10.1017/9781316822586.021)
- [10.1201/9781420009491-11](https://doi.org/10.1201/9781420009491-11)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 8 tables, 8 references (5 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot); the manuscript was cross-checked with Gemini; the author reviewed the comments and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar (3 of 13 queries succeeded; the rest were rate limited, HTTP 429), OpenAlex (0 of 13 queries; HTTP 429, rate limited), arXiv, Europe PMC and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Shaft-Diameter Optimum of a Muff Coupling for Maximum Transmitted Torque at Prescribed Sleeve Outer Diameter and Sleeve Length under Shaft-Torsion, Key-Shear, Key-Crushing and Sleeve-Torsion Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25633099](https://doi.org/10.5281/zenodo.25633099)

```bibtex
@misc{tseng2026b284,
  author       = {TSENG, I-WEI},
  title        = {Analytical Shaft-Diameter Optimum of a Muff Coupling for Maximum Transmitted Torque at Prescribed Sleeve Outer Diameter and Sleeve Length under Shaft-Torsion, Key-Shear, Key-Crushing and Sleeve-Torsion Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25633099},
  url          = {https://doi.org/10.5281/zenodo.25633099},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25633098. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
