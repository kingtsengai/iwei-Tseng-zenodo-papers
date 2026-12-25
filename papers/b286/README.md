# Analytical Minor-Diameter Optimum of a Straight-Sided Splined Shaft for Maximum Transmitted Torque at Prescribed Major Diameter, Spline Length, Number of Splines and Spline Width under Shaft-Torsion, Spline-Shear, Spline-Bending and Flank-Bearing Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25635232.svg)](https://doi.org/10.5281/zenodo.25635232)

- **Series:** #298
- **ID:** `b286`
- **Zenodo record:** [https://zenodo.org/records/25635232](https://zenodo.org/records/25635232)
- **DOI:** [10.5281/zenodo.25635232](https://doi.org/10.5281/zenodo.25635232)
- **Concept DOI:** [10.5281/zenodo.25635231](https://doi.org/10.5281/zenodo.25635231)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-26
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 208,830 bytes; MD5 `9461dfbb25e3bd269b054b9922eda6a7`)
- **Verification:** 3000/3000 random-case agreement, 9 Crossref-verified DOIs (`10.1038/s41598-023-27615-2`, `10.1115/1.3256385`, `10.1016/j.matdes.2013.08.020`, `10.1201/9781439895313-15`, `10.1201/9781420009491-11`, `10.1016/j.mechmachtheory.2006.01.012`, `10.1115/1.4011417`, `10.1016/s0261-3069(00)00094-7`, `10.1007/978-3-031-04329-1_9`)
- **Keywords:** splined shaft, straight-sided spline, minor diameter, flank bearing, spline bending, spline shear, shaft torsion, analytical optimization, closed form, machine elements

## Summary

Within an idealized nominal-stress model of a straight-sided splined connection in which all splines share the torque equally, a prescribed major diameter \(D\), a prescribed spline length \(L\), a prescribed number of splines \(z\) and a prescribed spline width \(b\), this preprint determines the minor diameter \(d\) that maximizes the transmitted torque when shaft torsion, spline shear, spline bending and flank bearing are limited and the minor diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The radial contact height of a flank is \(h=(D-d)/2\), and the mean radius of the contact is \(r_m=(D+d)/4\). The torque allowed by shaft torsion is \(T_s(d)=(\pi/16)\tau_s d^3\). The torque allowed by spline shear is \(T_q(d)=(\tau_q z b L/4)(D+d)\). The torque allowed by spline bending is \(T_b(d)=(\sigma_b z L b^2/6)(D+d)/(D-d)\). The torque allowed by flank bearing is \(T_c(d)=(\sigma_c z L/8)(D^2-d^2)\). The attainable torque is \(T(d)=\min\{T_s(d),T_q(d),T_b(d),T_c(d)\}\) on \(0<d<D\). Shaft torsion equals flank bearing at the unique root \(d_{sc}\) in \((0,D)\) of \((\pi/16)\tau_s d^3+(\sigma_c z L/8)d^2-(\sigma_c z L/8)D^2=0\). Spline shear equals flank bearing at \(d_{qc}=D-2\tau_q b/\sigma_c\) when that diameter is positive, and spline bending equals flank bearing at \(d_{bc}=D-2b\sqrt{\sigma_b/(3\sigma_c)}\) when that diameter is positive. The unconstrained maximizer is \(d_{sc}\) if \(T_s(d_{sc})\le\min\{T_q(d_{sc}),T_b(d_{sc})\}\), \(d_{qc}\) if that condition fails, \(d_{qc}>0\) and \(T_q(d_{qc})\le\min\{T_s(d_{qc}),T_b(d_{qc})\}\), and \(d_{bc}\) otherwise. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Rising and falling limits

On \((0,D)\), \(T_s\), \(T_q\) and \(T_b\) are strictly increasing and \(T_c\) is strictly decreasing. Hence the rising part \(T_r(d)=\min\{T_s(d),T_q(d),T_b(d)\}\) is continuous and strictly increasing, with \(T_r(d)\to 0\) as \(d\to 0^+\) and \(T_r(d)\to\min\{T_s(D),T_q(D)\}>0\) as \(d\to D^-\), while \(T_c\) is continuous and strictly decreasing, with \(T_c(0)=\sigma_c z L D^2/8\) and \(T_c(d)\to 0\) as \(d\to D^-\).

### Lemma 2 — Intersections with flank bearing

Shaft torsion and flank bearing are equal at only one diameter \(d_{sc}\in(0,D)\). Spline shear and flank bearing are equal at a diameter in \((0,D)\) if and only if \(d_{qc}>0\), and then at \(d_{qc}\); if \(d_{qc}\le 0\), spline shear exceeds flank bearing on \((0,D)\). Spline bending and flank bearing are equal at a diameter in \((0,D)\) if and only if \(d_{bc}>0\), and then at \(d_{bc}\); if \(d_{bc}\le 0\), spline bending exceeds flank bearing on \((0,D)\).

### Lemma 3 — Shape of the attainable torque

Then \(T=\min\{T_r,T_c\}\) has a single maximum at the unique root \(d_u\) of \(T_r(d)=T_c(d)\). The root is \(d_u=d_{sc}\) if \(T_s(d_{sc})\le\min\{T_q(d_{sc}),T_b(d_{sc})\}\), \(d_u=d_{qc}\) if the first condition fails, \(d_{qc}>0\) and \(T_q(d_{qc})\le\min\{T_s(d_{qc}),T_b(d_{qc})\}\), and \(d_u=d_{bc}\) otherwise. \(T\) is strictly increasing on \((0,d_u]\) and strictly decreasing on \([d_u,D)\). If the minor diameter is small, the shaft section under the splines is weak, and if the minor diameter is close to the major diameter, the spline flanks are shallow, so the attainable torque rises and then falls as the minor diameter increases.

### Theorem 1 — Unconstrained optimum

The maximizer \(d_u\) of \(T\) on \((0,D)\) is unique. At a shear-bearing optimum, \(d_u=d_{qc}\) does not depend on \(L\), \(z\), \(\tau_s\) or \(\sigma_b\), and \(T(d_u)=\sigma_c z L(D^2-d_{qc}^2)/8\). At a bending-bearing optimum, \(d_u=d_{bc}\) does not depend on \(L\), \(z\), \(\tau_s\) or \(\tau_q\), and \(T(d_u)=\sigma_c z L(D^2-d_{bc}^2)/8\). At a shaft-bearing optimum, \(d_u=d_{sc}\) depends on the spline length \(L\) and on the allowable bearing stress \(\sigma_c\) only through the product \(\sigma_c L\), and it does not depend on \(b\), \(\tau_q\) or \(\sigma_b\).

### Theorem 2 — Optimum on an admissible interval

Let \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) be an admissible interval with \(0<d_{\mathrm{lo}}\le d_{\mathrm{hi}}<D\). The maximizer of \(T\) on \([d_{\mathrm{lo}},d_{\mathrm{hi}}]\) is
\[
d^{*}=\operatorname{median}(d_{\mathrm{lo}},d_u,d_{\mathrm{hi}}).
\]
The transmitted torque therefore has a single maximum at the unconstrained maximizer if that maximizer lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Transitions between regimes

Suppose the shaft-bearing intersection lies inside \((0,D)\). The unconstrained maximizer is a bending-bearing transition if \(d_{bc}>d_{sc}\) and spline bending is no larger than spline shear at \(d_{bc}\); it is a shear-bearing transition if \(d_{qc}>d_{sc}\) and spline shear is no larger than spline bending at \(d_{qc}\); otherwise it is a shaft-bearing transition. With the other data fixed, spline bending governs at the optimum when the spline width is below a threshold, because \(d_{bc}\) decreases as \(b\) increases while \(d_{sc}\) does not depend on \(b\).

### Proposition 2 — Constant limits

Suppose that another part of the drive imposes a torque limit \(T_{\mathrm{cap}}\) that does not depend on the minor diameter, and that the transmitted torque is \(\min\{T(d),T_{\mathrm{cap}}\}\). If \(T_{\mathrm{cap}}\ge T(d^{*})\), the optimum is unchanged. If \(T_{\mathrm{cap}}<T(d^{*})\), the maximum transmitted torque is \(T_{\mathrm{cap}}\), and it is attained for every admissible minor diameter at which \(T(d)\ge T_{\mathrm{cap}}\). These diameters form a closed interval, the plateau, containing \(d^{*}\).

### Corollary 1 — Scaling

If all lengths \(D\), \(L\), \(b\), \(d\), \(d_{\mathrm{lo}}\) and \(d_{\mathrm{hi}}\) are multiplied by \(k>0\) and \(z\) and the allowable stresses are unchanged, then every torque limit at \(kd\) is \(k^3\) times the corresponding limit at \(d\), and \(d_u\) and \(d^{*}\) are multiplied by \(k\). If only \(L\) and \(z\) change, the ratios of the spline limits to one another do not change, but the shaft-bearing intersection changes.

Numerical maximization over the minor diameter for a range of major diameters, spline lengths, spline widths, allowable stresses and admissible bounds, together with illustrative cases, agrees with the analytical rules. Over 3000 random cases the analytical maximizer agreed with the numerical maximizer in 3000 of 3000 cases. In the reference joint with \(D=60\,\mathrm{mm}\), \(L=75\,\mathrm{mm}\), \(z=8\), \(b=10\,\mathrm{mm}\), \(\tau_s=40\,\mathrm{MPa}\), \(\tau_q=40\,\mathrm{MPa}\), \(\sigma_b=70\,\mathrm{MPa}\), \(\sigma_c=25\,\mathrm{MPa}\) and bounds \([30,58]\,\mathrm{mm}\), \(d^{*}=54.168\,\mathrm{mm}\) with \(T^{*}=1.248\,\mathrm{kN\,m}\). The lower bound \(30\,\mathrm{mm}\) gives \(83.013\%\) less, and the standard minor diameter \(52\,\mathrm{mm}\) of the joint \(8\times 52\times 60\) gives \(11.535\%\) less. When the admissible interval ends below the unconstrained maximizer, as with upper bound \(52\,\mathrm{mm}\), the optimum is the upper bound \(d^{*}=52.000\,\mathrm{mm}\). A minor diameter slightly larger than the reference optimum is more costly than one equally far smaller, because the torque falls faster above the optimum than below it.

## Abstract

In a straight-sided splined shaft, the minor diameter changes the torsional strength of the shaft at the roots of the splines, the shear and bending strength of the splines, and the bearing strength of the spline flanks, when the major diameter, the spline length, the number of splines and the spline width are prescribed. Within an idealized nominal-stress model of a straight-sided splined connection in which all splines share the torque equally, this work determines the minor diameter that maximizes the transmitted torque when shaft torsion, spline shear, spline bending and flank bearing are limited and the minor diameter is restricted to admissible bounds. Evaluating the limits shows that the torque allowed by shaft torsion increases with the cube of the minor diameter, and the torques allowed by spline shear and spline bending increase as the minor diameter increases, whereas the torque allowed by flank bearing decreases as the minor diameter increases because the contact height of the flanks decreases. If the minor diameter is small, the shaft section under the splines is weak, and if the minor diameter is close to the major diameter, the spline flanks are shallow, so the attainable torque rises and then falls as the minor diameter increases. The attainable torque has a single maximum, at the minor diameter where the smallest of the shaft-torsion, spline-shear and spline-bending limits equals the flank-bearing limit, and the shear-bearing and bending-bearing transitions are given in closed form. Solving the transition conditions gives the unconstrained maximizer in closed form or as the unique positive root of a cubic equation, and shows that the governing rising limit at the transition is shaft torsion, spline shear or spline bending according to explicit comparisons of the candidate intersections. Enforcing the admissible bounds shows that, because the attainable torque has a single maximum, the optimum on admissible bounds is the admissible value nearest to the unconstrained maximizer, that is, the median of the lower bound, the unconstrained maximizer and the upper bound. Numerical maximization over the minor diameter for a range of major diameters, spline lengths, spline widths, allowable stresses and admissible bounds, together with illustrative cases, agrees with the analytical rules. Given the idealizations of nominal torsional, shear, bending and bearing stresses, equal load sharing among the splines, a resultant flank force acting at the mean radius, neglected chamfers and fillets, prescribed major diameter, spline length, number of splines and spline width, and a CPU-only calculation, these relations describe the minor-diameter optimum of this model rather than a design rule for a particular splined shaft.

## Related DOIs

- [10.1038/s41598-023-27615-2](https://doi.org/10.1038/s41598-023-27615-2)
- [10.1115/1.3256385](https://doi.org/10.1115/1.3256385)
- [10.1016/j.matdes.2013.08.020](https://doi.org/10.1016/j.matdes.2013.08.020)
- [10.1201/9781439895313-15](https://doi.org/10.1201/9781439895313-15)
- [10.1201/9781420009491-11](https://doi.org/10.1201/9781420009491-11)
- [10.1016/j.mechmachtheory.2006.01.012](https://doi.org/10.1016/j.mechmachtheory.2006.01.012)
- [10.1115/1.4011417](https://doi.org/10.1115/1.4011417)
- [10.1016/s0261-3069(00)00094-7](https://doi.org/10.1016/s0261-3069(00)00094-7)
- [10.1007/978-3-031-04329-1_9](https://doi.org/10.1007/978-3-031-04329-1_9)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 10 tables, 9 references (9 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot); the manuscript was cross-checked with Gemini; the author reviewed the comments and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar (11 of 13 queries succeeded; the rest were rate limited, HTTP 429), OpenAlex (13 of 13 queries succeeded), arXiv, Europe PMC and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Minor-Diameter Optimum of a Straight-Sided Splined Shaft for Maximum Transmitted Torque at Prescribed Major Diameter, Spline Length, Number of Splines and Spline Width under Shaft-Torsion, Spline-Shear, Spline-Bending and Flank-Bearing Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25635232](https://doi.org/10.5281/zenodo.25635232)

```bibtex
@misc{tseng2026b286,
  author       = {TSENG, I-WEI},
  title        = {Analytical Minor-Diameter Optimum of a Straight-Sided Splined Shaft for Maximum Transmitted Torque at Prescribed Major Diameter, Spline Length, Number of Splines and Spline Width under Shaft-Torsion, Spline-Shear, Spline-Bending and Flank-Bearing Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25635232},
  url          = {https://doi.org/10.5281/zenodo.25635232},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25635231. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
