# Analytical Shaft-Diameter Optimum of a Clamp Coupling for Maximum Transmitted Torque at Prescribed Muff Outer Diameter, Muff Length and Clamping Bolts under Shaft-Torsion, Key-Shear, Key-Crushing, Friction and Muff-Torsion Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25634134.svg)](https://doi.org/10.5281/zenodo.25634134)

- **Series:** #297
- **ID:** `b285`
- **Zenodo record:** [https://zenodo.org/records/25634134](https://zenodo.org/records/25634134)
- **DOI:** [10.5281/zenodo.25634134](https://doi.org/10.5281/zenodo.25634134)
- **Concept DOI:** [10.5281/zenodo.25634133](https://doi.org/10.5281/zenodo.25634133)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-26
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 200,607 bytes; MD5 `81ef92cdac884f12408d27e0c823f88c`)
- **Verification:** 3000/3000 random-case agreement, 6 Crossref-verified DOIs (`10.1115/1.3423201`, `10.1201/9781482292275-12`, `10.1002/9781119276081.ch13`, `10.1017/9781316822586.021`, `10.1201/9781420009491-11`, `10.1201/9781420017878-9`)
- **Keywords:** clamp coupling, split muff coupling, compression coupling, shaft diameter, friction torque, clamping bolts, muff torsion, analytical optimization, closed form, machine elements

## Summary

Within an idealized nominal-stress model of a clamp coupling with a single rectangular key fitted in both shafts, a prescribed muff outer diameter \(D\), a prescribed muff length \(L\), a prescribed number of clamping bolts \(n\) and a prescribed bolt root diameter \(d_b\), this preprint determines the shaft diameter \(d\) that maximizes the transmitted torque when shaft torsion, key shear, key crushing, friction and muff torsion are limited and the shaft diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The torque allowed by shaft torsion is \(T_{\mathrm{sh}}(d)=(\pi/16)\tau_s d^3\). The key is proportioned to the shaft, with width \(w=d/4\), thickness \(t_k=d/6\) and length \(l=L\), so the torque allowed by key shear is \(T_{\mathrm{ks}}(d)=(L\tau_k/8)d^2\) and the torque allowed by key crushing is \(T_{\mathrm{kc}}(d)=(L\sigma_c/24)d^2\). The governing key limit is \(T_k(d)=A_k d^2\) with \(A_k=\min\{L\tau_k/8,L\sigma_c/24\}\). The torque allowed by friction is \(T_{\mathrm{fr}}(d)=A_f d\) with \(A_f=\mu(\pi^2/16)n d_b^2\sigma_t\). The muff is treated as a hollow shaft, and the torque allowed by muff torsion is \(T_m(d)=(\pi/16)\tau_m(D^4-d^4)/D\). The attainable torque is \(T(d)=\min\{T_{\mathrm{sh}}(d),T_{\mathrm{ks}}(d),T_{\mathrm{kc}}(d),T_{\mathrm{fr}}(d),T_m(d)\}\) on \(0<d<D\). The rising limits meet at \(d_{\mathrm{sk}}=16A_k/(\pi\tau_s)\), \(d_{\mathrm{sf}}=\sqrt{16A_f/(\pi\tau_s)}\) and \(d_{\mathrm{kf}}=A_f/A_k\). The unconstrained maximizer is the friction-muff intersection \(d_{\mathrm{fm}}\) if \(d_{\mathrm{fm}}\ge\max\{d_{\mathrm{sf}},d_{\mathrm{kf}}\}\), the key-muff intersection \(d_{\mathrm{km}}\) if friction does not govern at \(d_{\mathrm{fm}}\) and \(d_{\mathrm{sk}}\le d_{\mathrm{km}}\le d_{\mathrm{kf}}\), and otherwise the unique positive root \(d_{\mathrm{sm}}\) of \(\tau_m d^4+\tau_s D d^3-\tau_m D^4=0\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Transitions among the rising limits

The diameters at which two rising limits allow the same torque are \(d_{\mathrm{sk}}=16A_k/(\pi\tau_s)\), \(d_{\mathrm{sf}}=\sqrt{16A_f/(\pi\tau_s)}\) and \(d_{\mathrm{kf}}=A_f/A_k\), for shaft torsion and the key, shaft torsion and friction, and the key and friction. They satisfy \(d_{\mathrm{sf}}^2=d_{\mathrm{sk}}d_{\mathrm{kf}}\). Shaft torsion governs the rising part on \((0,\min\{d_{\mathrm{sk}},d_{\mathrm{sf}}\}]\), the key governs it on \([d_{\mathrm{sk}},d_{\mathrm{kf}}]\) when \(d_{\mathrm{sk}}\le d_{\mathrm{kf}}\), and friction governs it on \([\max\{d_{\mathrm{sf}},d_{\mathrm{kf}}\},D)\). The rising part \(T_r(d)=\min\{T_{\mathrm{sh}}(d),T_k(d),T_{\mathrm{fr}}(d)\}\) is continuous and strictly increasing.

### Lemma 2 — Shape of the attainable torque

Then \(T=\min\{T_r,T_m\}\) has a single maximum at the unique root \(d_u\) of \(T_r(d)=T_m(d)\). The root is \(d_u=d_{\mathrm{fm}}\) if \(d_{\mathrm{fm}}\ge\max\{d_{\mathrm{sf}},d_{\mathrm{kf}}\}\), \(d_u=d_{\mathrm{km}}\) if \(d_{\mathrm{fm}}<\max\{d_{\mathrm{sf}},d_{\mathrm{kf}}\}\) and \(d_{\mathrm{sk}}\le d_{\mathrm{km}}\le d_{\mathrm{kf}}\), and \(d_u=d_{\mathrm{sm}}\) otherwise. Here \(d_{\mathrm{fm}}\) is the unique positive root of \(\pi\tau_m d^4+16DA_f d-\pi\tau_m D^4=0\), and \(d_{\mathrm{km}}\) is the square root of the positive root of a quadratic equation in the squared shaft diameter. \(T\) is strictly increasing on \((0,d_u]\) and strictly decreasing on \([d_u,D)\). If the shaft diameter is small, the shafts are weak, and if the shaft diameter is large, the muff wall is thin, so the attainable torque rises and then falls as the shaft diameter increases.

### Theorem 1 — Unconstrained optimum

The maximizer \(d_u\) of \(T\) on \((0,D)\) is unique. The ratio \(d_{\mathrm{sm}}/D\) depends only on the stress ratio \(\tau_s/\tau_m\). At a friction-muff optimum the maximum torque is \(T(d_{\mathrm{fm}})=A_f d_{\mathrm{fm}}\), and at a shaft-muff optimum it is \(T(d_{\mathrm{sm}})=(\pi/16)\tau_s d_{\mathrm{sm}}^3\); in both cases the maximum torque does not depend on the muff length or on the key stresses. At a friction-muff optimum, \(d_{\mathrm{fm}}\) and \(T(d_{\mathrm{fm}})\) depend on the bolts only through the product \(A_f\), so the number of bolts, the square of the bolt root diameter, the allowable bolt stress and the coefficient of friction act through \(n d_b^2\sigma_t\mu\).

### Theorem 2 — Optimum on an admissible interval

Let \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) be an admissible interval with \(0<d_{\mathrm{lo}}\le d_{\mathrm{hi}}<D\). The maximizer of \(T\) on \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) is
\[
d^{*}=\operatorname{median}(d_{\mathrm{lo}},d_u,d_{\mathrm{hi}}).
\]
The transmitted torque therefore has a single maximum at the unconstrained maximizer if that maximizer lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Dependence on the data

The diameter \(d_{\mathrm{sf}}\) is proportional to the square root of \(A_f\) and inversely proportional to the square root of \(\tau_s\), and \(d_{\mathrm{kf}}\) is proportional to \(A_f\) and inversely proportional to \(A_k\). The friction-muff intersection \(d_{\mathrm{fm}}\) increases with \(D\) and \(\tau_m\) and decreases with \(A_f\). If \(A_f\) increases while the other data are fixed, \(d_u\) is nonincreasing, and \(d_u=d_{\mathrm{sm}}\) for all sufficiently large \(A_f\). If the muff length increases while the other data are fixed and the maximizer is a friction-muff or shaft-muff transition, the maximizer does not change.

### Proposition 2 — Constant limits

Suppose that another part of the drive imposes a torque limit \(T_0\) that does not depend on the shaft diameter, and that the transmitted torque is \(\min\{T(d),T_0\}\). If \(T_0\ge T(d^{*})\), the optimum is unchanged. If \(T_0<T(d^{*})\), the maximum transmitted torque is \(T_0\), and it is attained for every admissible shaft diameter at which \(T(d)\ge T_0\). These diameters form a closed interval, the plateau, whose smallest diameter is the smallest admissible solution of \(T_r(d)=T_0\) and whose largest diameter is the largest admissible solution of \(T_m(d)=T_0\).

Numerical maximization over the shaft diameter for a range of muff outer diameters, bolt root diameters, coefficients of friction, allowable stresses and admissible bounds, together with illustrative cases and standard shaft diameters, agrees with the analytical rules. Over 3000 random cases the analytical maximizer agreed with the numerical maximizer in 3000 of 3000 cases. In the reference coupling with \(D=165\,\mathrm{mm}\), \(L=262.5\,\mathrm{mm}\), \(n=6\), \(d_b=24\,\mathrm{mm}\), \(\mu=0.3\), \(\sigma_t=70\,\mathrm{MPa}\), \(\tau_s=40\,\mathrm{MPa}\), \(\tau_k=40\,\mathrm{MPa}\), \(\sigma_c=80\,\mathrm{MPa}\), \(\tau_m=15\,\mathrm{MPa}\) and bounds \([50,150]\,\mathrm{mm}\), \(d^{*}=140.437\,\mathrm{mm}\) with \(T^{*}=6.287\,\mathrm{kN\,m}\). The lower bound \(50\,\mathrm{mm}\) gives \(84.385\%\) less, and the nearest standard diameter \(140\,\mathrm{mm}\) gives \(0.311\%\) less. When the admissible interval ends below the unconstrained maximizer, as with \(D=180\,\mathrm{mm}\) and upper bound \(150\,\mathrm{mm}\), the optimum is the upper bound \(d^{*}=150.000\,\mathrm{mm}\). A diameter slightly larger than the reference optimum is more costly than one equally far smaller, because the torque falls faster above the optimum than below it.

## Abstract

In a clamp coupling, the shaft diameter changes the torsional strength of the shafts, the shear and crushing strength of the key that is proportioned to the shaft, the friction torque produced by the clamping bolts, and the torsional strength of the muff, when the muff outer diameter, the muff length and the clamping bolts are prescribed. Within an idealized nominal-stress model of a clamp coupling with a single rectangular key fitted in both shafts, this work determines the shaft diameter that maximizes the transmitted torque when shaft torsion, key shear, key crushing, friction and muff torsion are limited and the shaft diameter is restricted to admissible bounds. Evaluating the limits shows that the torque allowed by shaft torsion increases with the cube of the shaft diameter, the torque allowed by the key increases with the square of the shaft diameter, and the torque allowed by friction increases in proportion to the shaft diameter, whereas the torque allowed by muff torsion decreases as the shaft diameter increases because the bore of the muff grows. If the shaft diameter is small, the shafts are weak, and if the shaft diameter is large, the muff wall is thin, so the attainable torque rises and then falls as the shaft diameter increases. The attainable torque has a single maximum, at the shaft diameter where the smallest of the shaft-torsion, key and friction limits equals the muff-torsion limit, and the friction-muff transition is the unique positive root of a quartic equation without a cubic term. Solving the transition conditions gives the unconstrained maximizer in closed form, and shows that the governing rising limit at the transition is friction when the friction-muff transition lies beyond both the shaft-friction and key-friction transitions, the key limit when the key-muff transition lies in the interval where the key governs the rising envelope, and shaft torsion otherwise. Enforcing the admissible bounds shows that, because the attainable torque has a single maximum, the optimum on admissible bounds is the admissible value nearest to the unconstrained maximizer, that is, the median of the lower bound, the unconstrained maximizer and the upper bound. Numerical maximization over the shaft diameter for a range of muff outer diameters, bolt root diameters, coefficients of friction, allowable stresses and admissible bounds, together with illustrative cases and standard shaft diameters, agrees with the analytical rules. Given the idealizations of nominal torsional, shear, crushing and frictional stresses, a key proportioned to the shaft diameter, a muff treated as a hollow shaft, prescribed muff dimensions and clamping bolts, and a CPU-only calculation, these relations describe the shaft-diameter optimum of this model rather than a design rule for a particular clamp coupling.

## Related DOIs

- [10.1115/1.3423201](https://doi.org/10.1115/1.3423201)
- [10.1201/9781482292275-12](https://doi.org/10.1201/9781482292275-12)
- [10.1002/9781119276081.ch13](https://doi.org/10.1002/9781119276081.ch13)
- [10.1017/9781316822586.021](https://doi.org/10.1017/9781316822586.021)
- [10.1201/9781420009491-11](https://doi.org/10.1201/9781420009491-11)
- [10.1201/9781420017878-9](https://doi.org/10.1201/9781420017878-9)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 9 tables, 8 references (6 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot); the manuscript was cross-checked with Gemini; the author reviewed the comments and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar (1 of 13 queries succeeded; the rest were rate limited, HTTP 429), OpenAlex (0 of 13 queries; HTTP 429, rate limited), arXiv, Europe PMC and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Shaft-Diameter Optimum of a Clamp Coupling for Maximum Transmitted Torque at Prescribed Muff Outer Diameter, Muff Length and Clamping Bolts under Shaft-Torsion, Key-Shear, Key-Crushing, Friction and Muff-Torsion Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25634134](https://doi.org/10.5281/zenodo.25634134)

```bibtex
@misc{tseng2026b285,
  author       = {TSENG, I-WEI},
  title        = {Analytical Shaft-Diameter Optimum of a Clamp Coupling for Maximum Transmitted Torque at Prescribed Muff Outer Diameter, Muff Length and Clamping Bolts under Shaft-Torsion, Key-Shear, Key-Crushing, Friction and Muff-Torsion Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25634134},
  url          = {https://doi.org/10.5281/zenodo.25634134},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25634133. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
