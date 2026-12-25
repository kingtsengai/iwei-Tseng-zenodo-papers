# Analytical Diameter Optimum of a Boundary-Lubricated Journal Bearing for Maximum Radial Load at Prescribed Bearing Length under Pressure, Friction-Torque and pv Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25620636.svg)](https://doi.org/10.5281/zenodo.25620636)

- **Series:** #281
- **ID:** `b269`
- **Zenodo record:** [https://zenodo.org/records/25620636](https://zenodo.org/records/25620636)
- **DOI:** [10.5281/zenodo.25620636](https://doi.org/10.5281/zenodo.25620636)
- **Concept DOI:** [10.5281/zenodo.25620635](https://doi.org/10.5281/zenodo.25620635)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (836,365 bytes; MD5 `47610ecef68e71c3149856c6d6cbe556`)
- **Keywords:** journal bearing, plain bearing, boundary lubrication, journal diameter, projected pressure, friction torque, pv limit, transition diameter, analytical optimization, machine elements

## Summary

Within an idealized model of a boundary-lubricated plain journal bearing with a prescribed bearing length, this preprint determines the journal diameter \(d\) that maximizes the radial load when the projected bearing pressure is limited by \(p_a\), the friction torque is limited by \(M_a\), and the diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The diameter-to-length ratio is \(x=d/L\). The dimensionless torque limit is \(\Omega=2M_a/(\mu p_a L^{3})\), and the normalized branches are \(w_P(x)=x\) and \(w_T(x)=\Omega/x\). At a prescribed speed a \(pv\) limit is independent of the diameter and appears as a load ceiling \(\Pi\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Pressure-limited branch

The pressure-limited branch \(w_P(x)=x\) is strictly increasing on \((0,\infty)\). A larger journal diameter gives a larger projected area, so the radial load allowed by the pressure limit increases.

### Lemma 2 — Torque-limited branch

For \(\Omega>0\), the torque-limited branch \(w_T(x)=\Omega/x\) is strictly decreasing on \((0,\infty)\). When the friction-torque limit binds, a larger diameter increases the moment arm of the friction force, so the allowable radial load decreases.

### Lemma 3 — Branch crossing

Let \(\Omega>0\). There is a unique \(x_t>0\) with \(w_P(x_t)=w_T(x_t)\), namely
\[
x_t=\sqrt{\Omega}.
\]
Moreover \(w_P<w_T\) for \(0<x<x_t\) and \(w_P>w_T\) for \(x>x_t\), so the pressure limit binds for \(x\le x_t\) and the friction-torque limit binds for \(x\ge x_t\). The transition is the diameter at which the bearing pressure equals \(p_a\) and the friction torque equals \(M_a\) at the same time. The peak value is \(w(x_t)=\sqrt{\Omega}\).

### Theorem 1 — Shape of the lower envelope

Let \(\Omega>0\). Without a \(pv\) limit, on \((0,\infty)\) the normalized load \(w(x)=\min\bigl(x,\Omega/x\bigr)\) is strictly increasing on \((0,x_t]\) and strictly decreasing on \([x_t,\infty)\). Its maximum is attained only at \(x=x_t\). On an admissible interval \([x_{\mathrm{lo}},x_{\mathrm{hi}}]\), the maximizer is
\[
x^{*}=\operatorname{median}(x_{\mathrm{lo}},x_t,x_{\mathrm{hi}})=\operatorname{median}(x_{\mathrm{lo}},\sqrt{\Omega},x_{\mathrm{hi}}),
\]
and \(d^{*}=L x^{*}\). At an interior transition the optimum load is \(W^{*}=p_a L^{2}\sqrt{\Omega}=\sqrt{2p_a LM_a/\mu}\).

### Theorem 2 — Optimum with a \(pv\) limit

Let \(\Omega>0\), \(\Pi>0\) and \(0<x_{\mathrm{lo}}<x_{\mathrm{hi}}\), and let \(w(x)=\min(x,\Omega/x,\Pi)\). If \(\Pi\ge\sqrt{\Omega}\), the \(pv\) limit does not reduce the load at any diameter, and the maximizer is given by the median rule. If \(\Pi<\sqrt{\Omega}\), then \(w(x)=\Pi\) on the plateau \([\Pi,\Omega/\Pi]\), and \(w(x)<\Pi\) outside this interval. When the plateau meets the admissible interval, the maximum load is \(\Pi\), and the smallest maximizer \(\max(x_{\mathrm{lo}},\Pi)\) is selected because every plateau diameter carries the same load while the friction torque increases with the diameter.

### Proposition 1 — Dependence on the limits

The transition \(x_t=\sqrt{\Omega}\) is strictly increasing in the allowable friction torque \(M_a\) and strictly decreasing in the friction coefficient \(\mu\) and the allowable pressure \(p_a\). An interior optimum therefore moves toward a larger diameter as \(M_a\) increases, and toward a smaller diameter as \(\mu\) or \(p_a\) increases, until it reaches an admissible bound. A larger allowable pressure still increases the optimum load, because both dimensional branches are non-decreasing in \(p_a\).

### Proposition 2 — Diameter error

If the diameter differs from \(d^{*}\), the load ratio \(W/W^{*}\) follows the lower envelope. Near an interior transition the envelope has a corner, because the active branch changes from the pressure-limited branch to the torque-limited branch. The left derivative at the transition is \(1\), and the right derivative is \(-1\), so a small decrease and a small increase of the diameter reduce the normalized load at the same rate near the transition. Away from the transition the two sides differ: the pressure-limited branch falls linearly toward zero as \(x\) approaches \(0\), whereas the torque-limited branch \(\Omega/x\) decreases more slowly. For the reference values and \(M_a=50\,\mathrm{N\,m}\), reducing \(x\) by \(0.4\) leaves \(73.7\%\) of the optimum load, while increasing \(x\) by \(0.4\) leaves \(79.2\%\).

Numerical maximization over the diameter for a range of torque limits, friction coefficients, allowable pressures, \(pv\) limits and admissible bounds, together with five illustrative dimensional cases, agrees with the analytical rule. Over 3000 random cases without a \(pv\) limit and 3000 random cases with a \(pv\) limit, the analytical optimum never fell short of the numerical maximum. In case A, with \(L=60\,\mathrm{mm}\), \(p_a=2.0\,\mathrm{MPa}\), \(\mu=0.10\), \(M_a=10\,\mathrm{N\,m}\) and bounds \([0.5,2.0]\), one has \(x_t=0.6804\) and \(x^{*}=0.6804\), giving \(d^{*}=40.825\,\mathrm{mm}\) and a radial load of \(4899.0\,\mathrm{N}\). In case B, with \(M_a=50\,\mathrm{N\,m}\), the optimum is the transition \(x^{*}=1.5215\), \(d^{*}=91.287\,\mathrm{mm}\), the load is \(10954.5\,\mathrm{N}\), and \(x=1.0\) gives \(7200.0\,\mathrm{N}\), about \(65.7\%\) of the optimum. In case E, with the same torque limit and the \(pv\) limit \((pv)_a=1.5\,\mathrm{MPa\,m/s}\) at \(200\,\mathrm{rpm}\), the peak is clipped and the selected optimum is the smallest plateau diameter \(x^{*}=1.1937\), \(d^{*}=71.620\,\mathrm{mm}\), with load \(8594.4\,\mathrm{N}\).

## Abstract

In a boundary-lubricated journal bearing, the journal diameter sets the projected area that carries the radial load and the radius at which the friction force produces the friction torque. Within an idealized model of a boundary-lubricated journal bearing with a prescribed bearing length, this work determines the journal diameter that maximizes the radial load when the bearing pressure and the friction torque are limited and the diameter is restricted to admissible bounds. Evaluating the pressure-limited branch shows that the allowable radial load increases with the diameter, because a larger diameter gives a larger projected area. If the friction torque is limited and the pressure is not, the torque-limited load decreases with the diameter, because the friction torque of a given load grows with the journal radius. The transition between the two branches occurs where the allowable pressure and the allowable friction torque are reached together, at a ratio of diameter to length given by the square root of \(\Omega\), where \(\Omega\) compares the torque limit with the pressure limit. Solving the lower-envelope problem shows that the radial load has a single maximum at this transition when the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it. Extending the model to a \(pv\) limit at a prescribed speed shows that the \(pv\) limit is independent of the diameter and, when it clips the peak, the maximum load is attained on a plateau, whose smallest diameter is selected. Numerical maximization over the diameter for a range of torque limits, friction coefficients, allowable pressures, \(pv\) limits and admissible bounds, together with five illustrative dimensional cases, agrees with the analytical rule. Given the idealizations of a boundary-lubricated journal, constant Coulomb friction, the classical friction torque \(\mu W d/2\), and a CPU-only calculation, these relations describe the diameter optimum of this model rather than a design rule for a particular journal bearing.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 7 tables, 10 references (10 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review, the Semantic Scholar searches failed, the OpenAlex searches were partly rate-limited, and the arXiv searches completed only 3 of 13 queries because of timeouts; bibliographic metadata and DOIs were verified through Crossref, together with Europe PMC and GitHub searches. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Diameter Optimum of a Boundary-Lubricated Journal Bearing for Maximum Radial Load at Prescribed Bearing Length under Pressure, Friction-Torque and pv Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25620636](https://doi.org/10.5281/zenodo.25620636)

```bibtex
@misc{tseng2026b269,
  author       = {TSENG, I-WEI},
  title        = {Analytical Diameter Optimum of a Boundary-Lubricated Journal Bearing for Maximum Radial Load at Prescribed Bearing Length under Pressure, Friction-Torque and pv Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25620636},
  url          = {https://doi.org/10.5281/zenodo.25620636},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25620635. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
