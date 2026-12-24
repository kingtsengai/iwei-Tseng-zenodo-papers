# Analytical Thickness Optimum of a Belleville Disc Spring for Maximum Stored Energy at Prescribed Outside Diameter and Overall Height

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25616138.svg)](https://doi.org/10.5281/zenodo.25616138)

- **Series:** #272
- **ID:** `b260`
- **Zenodo record:** [https://zenodo.org/records/25616138](https://zenodo.org/records/25616138)
- **DOI:** [10.5281/zenodo.25616138](https://doi.org/10.5281/zenodo.25616138)
- **Concept DOI:** [10.5281/zenodo.25616137](https://doi.org/10.5281/zenodo.25616137)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (214,099 bytes; MD5 `b34c5f752be36a5cbef8535ba9ddbfa1`)
- **Keywords:** Belleville disc spring, thickness, overall unloaded height, stored energy, Almen-Laszlo model, allowable stress, cone-height-to-thickness ratio, diameter ratio, cubic stationarity condition, analytical optimization

## Summary

Within the Almen–Laszlo model of a uniform Belleville disc spring without contact flats, this preprint determines the thickness \(t\) that maximizes the elastic energy stored up to the flat position, or until an allowable stress is reached, when the outside diameter \(D\), the inside diameter \(d\) and the overall unloaded height \(H = h + t\) are prescribed. The thickness ratio is \(\tau = t/H\), the diameter ratio is \(\delta = D/d\), and the cone-height-to-thickness ratio is \(\alpha = h/t = (1-\tau)/\tau\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Cubic stationarity condition \(25\tau^{3}-23\tau^{2}+7\tau-1=0\)

If the stress limit does not bind and the disc is deflected to a fraction \(f\) of the cone height, a stationary point of the stored energy in \((0,1)\) satisfies
\[
(5f^{2}-20f+40)\tau^{3}+(-11f^{2}+44f-56)\tau^{2}+(7f^{2}-28f+28)\tau+(-f^{2}+4f-4)=0.
\]
For deflection to the flat position, \(f=1\), this reduces to
\[
25\tau^{3}-23\tau^{2}+7\tau-1=0.
\]
The cubic has discriminant \(-1472\) and therefore one real root, \(\tau_{\mathrm{u}}\approx0.537542\), which is a maximum. The corresponding cone-height-to-thickness ratio is \(\alpha_{\mathrm{u}}=(1-\tau_{\mathrm{u}})/\tau_{\mathrm{u}}\approx0.860319\). Both values are independent of \(\delta\), \(D\), \(H\), \(E\) and \(\nu\).

### Lemma 1 — Stress-limited branch

On the interval where the allowable stress is reached before \(s=fh\), the stored energy is an increasing function of \(\tau\). The statement was checked on a dense grid of thickness ratios for \(1.2\le\delta\le4\), \(10^{-4}\le\Lambda\le2\) and \(f\in\{0.5,0.75,0.9,1\}\).

### Theorem 2 — Optimum with an allowable stress

Let \(\tau_{\mathrm{c}}\) be the largest thickness ratio at which the stress at \(s=fh\) equals the allowable stress, when such a ratio exists, and let \(\tau_{\mathrm{u}}\) be the unconstrained maximizer of Theorem 1. If \(\tau_{\mathrm{c}}\) does not exist or \(\tau_{\mathrm{c}}\le\tau_{\mathrm{u}}\), then \(\tau^{*}=\tau_{\mathrm{u}}\). If \(\tau_{\mathrm{c}}>\tau_{\mathrm{u}}\), then \(\tau^{*}=\tau_{\mathrm{c}}\). Thus \(\tau^{*}=\max(\tau_{\mathrm{u}},\tau_{\mathrm{c}})\), with \(\tau_{\mathrm{c}}\) omitted when the stress limit never binds. For \(f=1\), the transition satisfies the quadratic
\[
\bigl(K_{3}-K_{2}/2\bigr)z^{2}-K_{3}z+\Lambda=0,\qquad z=1-\tau,
\]
whose coefficients depend on the diameter ratio through \(K_{2}\) and \(K_{3}\) and on the dimensionless allowable stress \(\Lambda\). When the discriminant is non-negative and the root lies on the decreasing branch of the flat-position stress,
\[
z_{\mathrm{c}}=\frac{K_{3}-\sqrt{K_{3}^{2}-4\bigl(K_{3}-K_{2}/2\bigr)\Lambda}}{2\bigl(K_{3}-K_{2}/2\bigr)},\qquad\tau_{\mathrm{c}}=1-z_{\mathrm{c}}.
\]
The switch occurs when \(\tau_{\mathrm{c}}=\tau_{\mathrm{u}}\). For \(\delta=1.7\) this value is \(\Lambda\approx0.4360\). For small \(\Lambda\), \(1-\tau_{\mathrm{c}}\sim\Lambda/K_{3}\), so the optimum disc is nearly flat.

### Proposition 1 — Deflection limited to a fraction of the cone height

Extending the deflection limit from the flat position to \(s=fh\) leaves the same structure. The unconstrained root \(\tau_{\mathrm{u}}(f)\) decreases as \(f\) decreases: \(\tau_{\mathrm{u}}(0.5)\approx0.2948\), \(\tau_{\mathrm{u}}(0.75)\approx0.4601\) and \(\tau_{\mathrm{u}}(1)\approx0.5375\), with corresponding cone-height ratios about \(2.392\), \(1.173\) and \(0.860\).

### Proposition 2 — Thickness-error penalty

If the thickness is \(t=rt^{*}\), the stored energy relative to the maximum is the ratio of the normalized energies at \(\tau=r\tau^{*}\) and at \(\tau^{*}\). On the unconstrained branch the maximum is smooth, and a \(10\%\) thickness error costs less than \(2\%\). On the stress-limited branch the maximum is a corner: a thickness slightly larger than \(t^{*}\) reduces the cone height and can reduce the energy much more sharply than a thickness slightly smaller than \(t^{*}\).

Numerical maximization for several diameter ratios, allowable stresses and deflection limits, together with four illustrative dimensional cases, agrees with the analytical conditions to the precision of the numerical search. In case A, with \(D=50\,\mathrm{mm}\), \(\delta=1.7\), \(H=3.0\,\mathrm{mm}\) and \(\sigma_{a}=1400\,\mathrm{MPa}\), one has \(\Lambda=0.2633\) and \(\tau^{*}=0.7595\), giving \(t^{*}=2.279\,\mathrm{mm}\), \((h/t)^{*}=0.317\) and a stored energy of \(1.864\,\mathrm{J}\).

## Abstract

In a Belleville disc spring whose outside diameter and overall unloaded height are prescribed, the thickness fixes both the cone height and the deflection available before the disc becomes flat. Within the Almen--Laszlo model of a uniform disc without contact flats, this work determines the thickness that maximizes the elastic energy stored up to the flat position or until an allowable stress is reached, whichever occurs first. Evaluating the stationarity condition for deflection to the flat position shows that, when the stress limit does not bind, the optimum thickness ratio $\tau=t/H$ is independent of the diameter ratio and is the unique root in $(0,1)$ of $25\tau^{3}-23\tau^{2}+7\tau-1=0$, namely $\tau_{\mathrm{u}}\approx0.5375$, which corresponds to a cone-height-to-thickness ratio of about $0.860$. If the allowable stress prevents the disc from being flattened at this thickness, the stored energy increases with thickness while the stress limit binds and decreases after the disc can be flattened, so the optimum is the transition thickness at which the stress in the flat position equals the allowable stress. The transition thickness satisfies a quadratic equation obtained from the flat-position stress, and its coefficients depend on the diameter ratio and on a dimensionless allowable stress. Solving this quadratic shows that the optimum cone-height-to-thickness ratio increases with the allowable stress until it reaches about $0.860$, and remains at that value when the stress limit no longer binds. Extending the deflection limit from the flat position to a fraction $f$ of the cone height leaves the same structure, and for $f=0.75$ the unconstrained optimum thickness ratio is about $0.4601$. Numerical maximization for several diameter ratios, allowable stresses and deflection limits, together with four illustrative dimensional cases, agrees with the analytical conditions to the precision of the numerical search. Given the idealizations of the Almen--Laszlo theory, the neglect of contact flats, friction, residual stress and fatigue, and a CPU-only calculation, these relations describe the thickness optimum of this model rather than a design rule for a particular spring.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 6 tables, 9 Crossref-verified references, and a 319/319 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (cross-checked with Gemini), and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

Verification: automated verification 319/319 PASS, 9 Crossref-verified DOIs, `IWEITSENG` acrostic PASS.

## Citation

TSENG, I-WEI. *Analytical Thickness Optimum of a Belleville Disc Spring for Maximum Stored Energy at Prescribed Outside Diameter and Overall Height*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25616138](https://doi.org/10.5281/zenodo.25616138)

```bibtex
@misc{tseng2026b260,
  author       = {TSENG, I-WEI},
  title        = {Analytical Thickness Optimum of a Belleville Disc Spring for Maximum Stored Energy at Prescribed Outside Diameter and Overall Height},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25616138},
  url          = {https://doi.org/10.5281/zenodo.25616138},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25616137. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
