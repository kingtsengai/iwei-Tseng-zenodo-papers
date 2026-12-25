# Analytical Outer-Radius Optimum of a Flat Collar Thrust Bearing for Maximum Axial Load at Prescribed Inner Radius under Pressure and Friction-Torque Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25620191.svg)](https://doi.org/10.5281/zenodo.25620191)

- **Series:** #280
- **ID:** `b268`
- **Zenodo record:** [https://zenodo.org/records/25620191](https://zenodo.org/records/25620191)
- **DOI:** [10.5281/zenodo.25620191](https://doi.org/10.5281/zenodo.25620191)
- **Concept DOI:** [10.5281/zenodo.25620190](https://doi.org/10.5281/zenodo.25620190)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (946,776 bytes; MD5 `966d7070dafa24ddebca6b4cecac0fb4`)
- **Keywords:** collar bearing, thrust bearing, outer radius, collar friction, uniform wear, uniform pressure, friction torque, transition radius, analytical optimization, machine elements

## Summary

Within an idealized model of a flat collar thrust bearing with a prescribed inner radius, this preprint determines the outer radius \(r_o\) that maximizes the axial load when the contact pressure is limited by \(p_a\), the friction torque is limited by \(T_a\), and the outer radius is restricted to admissible bounds \(r_{\mathrm{lo}}\le r_o\le r_{\mathrm{hi}}\). The outer-to-inner radius ratio is \(x=r_o/r_i\). Under uniform wear the dimensionless torque limit is \(\Omega=T_a/(\mu\pi p_a r_i^{3})\), and the normalized branches are \(w_P(x)=x-1\) and \(w_T(x)=\Omega/(x+1)\). Under uniform pressure the corresponding limit is \(\Omega_p=3T_a/(2\mu\pi p_a r_i^{3})=\frac{3}{2}\Omega\), and the normalized branches are \(w_P(x)=x^{2}-1\) and \(w_T(x)=\Omega_p(x+1)/(x^{2}+x+1)\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Pressure-limited branch

Under uniform wear, \(w_P(x)=x-1\) is strictly increasing on \([1,\infty)\). Under uniform pressure, \(w_P(x)=x^{2}-1\) is strictly increasing on \([1,\infty)\). A larger outer radius gives a larger contact area, so the axial load allowed by the pressure limit increases. Under uniform wear the largest pressure occurs at the inner radius.

### Lemma 2 — Torque-limited branch

Under uniform wear, \(w_T(x)=\Omega/(x+1)\) is strictly decreasing on \([1,\infty)\). Under uniform pressure, \(w_T(x)=\Omega_p(x+1)/(x^{2}+x+1)\) is strictly decreasing on \([1,\infty)\). When the friction-torque limit binds, a larger outer radius increases the moment arm of the friction force, so the allowable axial load decreases.

### Lemma 3 — Branch crossing

Let \(\Omega>0\). Under uniform wear there is a unique \(x_t>1\) with \(w_P(x_t)=w_T(x_t)\), namely
\[
x_t=\sqrt{1+\Omega}.
\]
Under uniform pressure there is a unique \(x_t>1\) with \(w_P(x_t)=w_T(x_t)\), namely
\[
x_t=(1+\Omega_p)^{1/3}.
\]
In both cases \(w_P<w_T\) for \(1<x<x_t\) and \(w_P>w_T\) for \(x>x_t\), so the pressure limit binds for \(x\le x_t\) and the friction-torque limit binds for \(x\ge x_t\). The transition is the outer radius at which the largest pressure equals \(p_a\) and the friction torque equals \(T_a\) at the same time.

### Theorem 1 — Shape of the lower envelope

Let \(\Omega>0\) (or \(\Omega_p>0\)). Under either assumption, on \((1,\infty)\) the normalized load \(w(x)=\min\bigl(w_P(x),w_T(x)\bigr)\) is strictly increasing on \((1,x_t]\) and strictly decreasing on \([x_t,\infty)\). Its maximum is attained only at \(x=x_t\). On an admissible interval \([x_{\mathrm{lo}},x_{\mathrm{hi}}]\), the maximizer is
\[
x^{*}=\operatorname{median}(x_{\mathrm{lo}},x_t,x_{\mathrm{hi}}),
\]
and \(r_o^{*}=r_i x^{*}\). At an interior transition the optimum load is \(W^{*}=2\pi p_a r_i^{2}\bigl(\sqrt{1+\Omega}-1\bigr)\) under uniform wear and \(W^{*}=p_a\pi r_i^{2}\bigl((1+\Omega_p)^{2/3}-1\bigr)\) under uniform pressure.

### Proposition 1 — Dependence on the limits

Under either assumption, the transition \(x_t\) is strictly increasing in the allowable friction torque \(T_a\) and strictly decreasing in the friction coefficient \(\mu\) and the allowable pressure \(p_a\). An interior optimum therefore moves toward a larger outer radius as \(T_a\) increases, and toward a smaller outer radius as \(\mu\) or \(p_a\) increases, until it reaches an admissible bound. A larger allowable pressure still increases the optimum load, because both dimensional branches are non-decreasing in \(p_a\).

### Proposition 2 — Outer-radius error

If the outer radius differs from \(r_o^{*}\), the load ratio \(W/W^{*}\) follows the lower envelope. Near an interior transition the envelope has a corner, because the active branch changes from the pressure-limited branch to the torque-limited branch. Under uniform wear the left derivative at the transition is \(1\), while the magnitude of the right derivative is \((x_t-1)/(x_t+1)<1\). A small decrease of the outer radius below the transition therefore reduces the normalized load faster than a small increase above it. For the reference values and \(T_a=10\,\mathrm{N\,m}\), reducing \(x\) by \(0.4\) leaves \(68.1\%\) of the optimum load, while increasing \(x\) by \(0.4\) leaves \(89.0\%\).

Numerical maximization over the outer radius for a range of torque limits, friction coefficients, allowable pressures and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Over 3000 random cases under uniform wear and 3000 random cases under uniform pressure, the analytical optimum never fell short of the numerical maximum. In case A, with \(r_i=25\,\mathrm{mm}\), \(p_a=0.5\,\mathrm{MPa}\), \(\mu=0.10\), \(T_a=1.5\,\mathrm{N\,m}\) and bounds \([1.3,3.0]\), one has \(x_t=1.2693\) and \(x^{*}=1.3\), giving \(r_o^{*}=32.500\,\mathrm{mm}\) and an axial load of \(521.7\,\mathrm{N}\). In case B, with \(T_a=10\,\mathrm{N\,m}\), the optimum is the transition \(x^{*}=2.2526\), \(r_o^{*}=56.316\,\mathrm{mm}\), the load is \(2459.5\,\mathrm{N}\), and \(x=2.0\) gives \(1963.5\,\mathrm{N}\), about \(79.8\%\) of the optimum.

## Abstract

In a flat collar thrust bearing, the outer radius sets the annular area that carries the axial load and the moment arm of the friction force that produces the friction torque. Within an idealized model of a flat collar thrust bearing with a prescribed inner radius, this work determines the outer radius that maximizes the axial load when the contact pressure and the friction torque are limited and the outer radius is restricted to admissible bounds. Evaluating the pressure-limited branch shows that the allowable axial load increases with the outer radius, because a larger outer radius gives a larger contact area, and under uniform wear the largest pressure occurs at the inner radius. If the friction torque is limited and the pressure is not, the torque-limited load decreases with the outer radius, because the friction torque of a given load grows with the mean radius of the collar. The transition between the two branches occurs where the allowable pressure and the allowable friction torque are reached together, at a ratio of outer to inner radius given by the square root of one plus \(\Omega\) under uniform wear and by the cube root of one plus \(\Omega_p\) under uniform pressure, where \(\Omega\) and \(\Omega_p\) compare the torque limit with the pressure limit. Solving the lower-envelope problem shows that the axial load has a single maximum at this transition when the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it. Extending the comparison to the friction coefficient and the allowable pressure shows that a larger friction coefficient or a smaller allowable pressure moves an interior transition toward a smaller outer radius, while increasing the allowable friction torque moves it toward a larger outer radius. Numerical maximization over the outer radius for a range of torque limits, friction coefficients, allowable pressures and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Given the idealizations of a flat rigid collar, constant Coulomb friction, the uniform-wear or uniform-pressure assumption, and a CPU-only calculation, these relations describe the outer-radius optimum of this model rather than a design rule for a particular thrust bearing.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 7 tables, 9 references (9 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review, and the Semantic Scholar and OpenAlex searches were unavailable or rate-limited. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Outer-Radius Optimum of a Flat Collar Thrust Bearing for Maximum Axial Load at Prescribed Inner Radius under Pressure and Friction-Torque Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25620191](https://doi.org/10.5281/zenodo.25620191)

```bibtex
@misc{tseng2026b268,
  author       = {TSENG, I-WEI},
  title        = {Analytical Outer-Radius Optimum of a Flat Collar Thrust Bearing for Maximum Axial Load at Prescribed Inner Radius under Pressure and Friction-Torque Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25620191},
  url          = {https://doi.org/10.5281/zenodo.25620191},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25620190. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
