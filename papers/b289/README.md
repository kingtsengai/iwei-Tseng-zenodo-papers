# Analytical Shaft-Radius Optimum of a Shrink-Fit Shaft-and-Hub Joint for Maximum Transmitted Torque at Prescribed Hub Outer Diameter and Axial Length under Interface Slip, Hub Yielding and Shaft Combined-Stress Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25646367.svg)](https://doi.org/10.5281/zenodo.25646367)

- **Series:** #301
- **ID:** `b289`
- **Zenodo record:** [https://zenodo.org/records/25646367](https://zenodo.org/records/25646367)
- **DOI:** [10.5281/zenodo.25646367](https://doi.org/10.5281/zenodo.25646367)
- **Concept DOI:** [10.5281/zenodo.25646366](https://doi.org/10.5281/zenodo.25646366)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-26
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 301,634 bytes; MD5 `2dbd73fdfaaa809c1d0881a69d9ddb68`)
- **Verification:** `rerun_check.py` 210/210 PASS (10,000 random Monte Carlo combinations), 14 Crossref-verified DOIs (`10.1177/03093247261418762`, `10.1016/s0997-7538(01)01197-4`, `10.1177/108128659700200307`, `10.1016/j.engfailanal.2006.03.008`, `10.1177/0309324712439982`, `10.3390/app6060167`, `10.1007/s11340-017-0359-y`, `10.3390/app8050726`, `10.3390/machines6020016`, `10.1109/icma.2019.8816232`, `10.3390/designs7050119`, `10.3390/app13063606`, `10.3390/lubricants13050231`, `10.1243/030932405x7737`), `IWEITSENG` acrostic verified, cross-checked with Gemini
- **Keywords:** shrink-fit joint, interference fit, Lame thick-walled cylinder, shaft-and-hub coupling, torque optimization, Tresca yield criterion, von Mises yield criterion, combined stress, hollow shaft, centrifugal loosening

## Summary

Within an idealized Lamé thick-walled cylinder model of a cylindrical shrink-fit shaft-and-hub joint, a prescribed hub outer radius \(R\) and a prescribed axial engagement length \(L\), this preprint determines the shaft-to-hub radius ratio \(x=r/R\in(0,1)\) that maximizes the transmitted torque when interface slip, hub inner-bore yielding, hub outer-wall torsion and shaft combined stress under torsion and external contact pressure are limited and the radius ratio is restricted to admissible bounds \(x_{\mathrm{lo}}\le x\le x_{\mathrm{hi}}\). The dimensionless groups are \(\lambda=L/R\), \(a=1/(4\mu\lambda)\) and \(\Gamma=4\mu\lambda S_h/S_s\). Eliminating the radial interference through the minimum slip-threshold pressure \(p=T/(2\pi\mu\lambda R^3 x^2)\) reduces the two-variable problem \((x,\delta)\) to the one-dimensional envelope \(T^{(k)}(x)=\min\{T_s^{(k)}(x),T_h^{(k)}(x),T_{ht}^{(k)}(x)\}\) for \(k\in\{\mathrm{Tr},\mathrm{vM}\}\). The combined-stress shaft branch is strictly increasing, the hub outer-wall torsion branch is strictly decreasing, and the hub-bore branch is strictly unimodal, so the lower envelope is strictly unimodal on \((0,1)\) and attains a unique global maximizer \(x^*\). Intersecting the governing branches yields closed-form optima under both yield criteria, and projecting that maximizer onto admissible radius-ratio bounds gives the constrained optimum by the exact median rule. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Optimal-pressure reduction and strict unimodality

For any fixed radius ratio \(x\in(0,1)\), the maximum torque \(T(x)\) is achieved by choosing the minimum slip-threshold pressure. The reduced envelope \(T^{(k)}(x)\) is strictly unimodal (strictly quasiconcave) on \((0,1)\), vanishes as \(x\to 0^+\) and \(x\to 1^-\), and possesses a unique global maximizer \(x^*\in(0,1)\), with unique minimum required interference \(\delta^*=\delta\bigl(x^*,T^{(k)}(x^*)/(2\pi\mu\lambda R^3(x^*)^2)\bigr)\). The inside-hub combined-stress shaft limit strictly dominates the free-shaft pure-torsion limit for every \(x>0\).

### Theorem 2 — Closed-form optima and four-regime classification (Tresca)

Under Tresca, the pure hub-bore peak sits at \(x=1/\sqrt{2}\). The hub-only effective maximizer is \(x_{\mathrm{hub}}^{\mathrm{Tr}}=1/\sqrt{2}\) if \(\mu\lambda\le 3/4\) (Regime I: hub-bore peak) and \(x_{\mathrm{hub}}^{\mathrm{Tr}}=1/\sqrt{4\mu\lambda-1}\) if \(\mu\lambda>3/4\) (Regime III: hub-bore/hub-torsion). The unique global maximizer is \(x_{\mathrm{hub}}^{\mathrm{Tr}}\) when the shaft branch lies above the hub envelope at that point. Otherwise the shaft–hub-bore balance (Regime II) solves the cubic equation
\[
\frac{\Gamma^2 a^2}{4}u^3+\Gamma\Bigl(1-\frac{a^2}{2}\Bigr)u^2+\Bigl(\frac{\Gamma^2 a^2}{4}-2\Gamma-1\Bigr)u+\Gamma^2=0
\]
in \(u=x^2\), provided hub outer-wall torsion is inactive at that root; otherwise the shaft–hub-torsion balance (Regime IV) solves
\[
\frac{2x^3}{\sqrt{4+a^2 x^2}}=\frac{S_h}{S_s}(1-x^4).
\]
In the pure-torsion shaft approximation \(a\to 0\), the Regime II cubic collapses to the quadratic \(\Gamma x^2+x-\Gamma=0\).

### Remark 1 — Exact interference cancellation under Tresca hub yielding

Whenever hub inner-bore yielding is active under Tresca and the shaft and hub share identical elastic constants \((E,\nu)\), the optimal relative interference satisfies \(\delta^*/r^*=S_h/E\), a pure material strain ratio independent of both \(x^*\) and \(\mu\lambda\).

### Theorem 3 — Closed-form optima (von Mises)

Under von Mises, the pure hub-bore peak solves the depressed cubic \(u^3+6u-3=0\), with Cardano root \(u_h^{\mathrm{vM}}\approx 0.48140560\) and \(x_h^{\mathrm{vM}}\approx 0.69383399\). Hub outer-wall torsion begins to cap that peak at \((\mu\lambda)_{\mathrm{crit}}^{\mathrm{vM}}\approx 0.798475\). In Regime II, equating the shaft and hub-bore branches also reduces exactly to a cubic equation in \(u=x^2\). Switching from Tresca to von Mises shifts the hub-bore peak inward by \(1.88\%\) while increasing the attainable hub-bore peak torque by \(11.10\%\).

### Corollary 1 — Constrained admissible interval projection

If manufacturing tolerances, bearing seat dimensions or minimum wall-thickness rules restrict the shaft radius ratio to a closed interval \([x_{\mathrm{lo}},x_{\mathrm{hi}}]\subset(0,1)\), then by strict unimodality of \(T^{(k)}(x)\) the unique constrained maximizer is the exact median projection
\[
x_c^*=\operatorname{median}(x_{\mathrm{lo}},x^*,x_{\mathrm{hi}})=\min\bigl(\max(x^*,x_{\mathrm{lo}}),x_{\mathrm{hi}}\bigr).
\]

Numerical evaluation of a reference alloy-steel joint with \(R=60\,\mathrm{mm}\) (\(D=120\,\mathrm{mm}\)), \(L=120\,\mathrm{mm}\), \(\mu=0.20\), \(S_h=S_s=250\,\mathrm{MPa}\), \(E=210\,\mathrm{GPa}\) and \(\nu=0.30\) gives, under Tresca, \(x^*=0.7409\) (\(r^*=44.45\,\mathrm{mm}\)), \(T^*=16.802\,\mathrm{kN\,m}\) and \(\delta^*=52.92\,\mu\mathrm{m}\). Compared with the classical half-radius guideline \(x=0.50\) (\(T=5.238\,\mathrm{kN\,m}\)), the optimum increases torque capacity by \(220.8\%\). Under von Mises, \(x^*=0.7325\) (\(r^*=43.95\,\mathrm{mm}\)) and \(T^*=18.611\,\mathrm{kN\,m}\) (\(+10.8\%\) above Tresca). Including shaft combined stress and hub-bore interfacial shear changes \(T^*\) by less than \(0.4\%\) relative to the closed-form cubic baseline. Over 10,000 random parameter combinations the closed-form analytical roots agreed with direct numerical maximization to machine precision across all four regimes. Hollow-shaft and centrifugal extensions show that a \(50\%\) bore ratio retains \(98.3\%\) of solid-shaft torque after an outward shift of \(x^*\), while increasing rotational speed shifts \(x^*\) inward toward the exact lift-off speed.

## Abstract

In a cylindrical shrink-fit shaft-and-hub joint of prescribed hub outer radius and axial engagement length, choosing the shaft-to-hub radius ratio governs a direct competition between shaft torsional capacity and hub wall thickness. When interface slip, hub inner-bore yielding, hub outer-wall torsion and shaft combined stress under torsion and external contact pressure are enforced simultaneously, eliminating the radial interference through the minimum slip-threshold pressure reduces the two-variable problem to a strictly unimodal one-dimensional torque envelope. Establishing this reduced envelope proves that a unique global radius-ratio maximizer exists on the open unit interval and determines the corresponding minimum required radial interference directly from Lamé thick-walled cylinder compliance. Intersecting the governing branches yields closed-form optima under both yield criteria: for Tresca, the pure hub-bore peak sits at 1/√2 and the shaft–hub-bore balance solves a cubic equation in the squared radius ratio, whereas for von Mises the hub-bore peak solves the depressed cubic u³ + 6u − 3 = 0 at x = 0.6938 and the shaft–hub-bore balance also reduces to an exact cubic in u = x². These exact solutions partition the dimensionless design plane of friction-length product and hub-to-shaft allowable stress ratio into four analytical governing regimes covering the hub-bore peak, shaft–hub-bore balance, hub-bore–hub-torsion balance and shaft–hub-torsion balance. Subjecting the radius ratio to practical manufacturing or geometric bounds gives the constrained optimum by exact median projection of the unconstrained maximizer onto the admissible interval. Evaluating a reference alloy-steel joint with a 120 mm hub outer diameter and 120 mm engagement length gives an optimal shaft radius of 44.45 mm (x* = 0.7409), a torque of 16.80 kN m and a radial interference of 52.92 μm under Tresca, exceeding the classical half-radius rule (x = 0.50) by 220.8%, while von Mises raises the optimum to 18.61 kN m at 43.95 mm (+10.8%). Numerical verification over 10,000 random parameter combinations confirms agreement between the closed-form analytical roots and direct numerical maximization to machine precision across all four regimes. Generalizations to hollow shafts and high-speed rotating assemblies quantify how bore-ratio expansion shifts the optimum outward while retaining 98.3% of solid-shaft torque at 50% bore ratio, and how centrifugal loosening shifts the optimum inward toward an exact lift-off speed.

## Related DOIs

- [10.1177/03093247261418762](https://doi.org/10.1177/03093247261418762)
- [10.1016/s0997-7538(01)01197-4](https://doi.org/10.1016/s0997-7538(01)01197-4)
- [10.1177/108128659700200307](https://doi.org/10.1177/108128659700200307)
- [10.1016/j.engfailanal.2006.03.008](https://doi.org/10.1016/j.engfailanal.2006.03.008)
- [10.1177/0309324712439982](https://doi.org/10.1177/0309324712439982)
- [10.3390/app6060167](https://doi.org/10.3390/app6060167)
- [10.1007/s11340-017-0359-y](https://doi.org/10.1007/s11340-017-0359-y)
- [10.3390/app8050726](https://doi.org/10.3390/app8050726)
- [10.3390/machines6020016](https://doi.org/10.3390/machines6020016)
- [10.1109/icma.2019.8816232](https://doi.org/10.1109/icma.2019.8816232)
- [10.3390/designs7050119](https://doi.org/10.3390/designs7050119)
- [10.3390/app13063606](https://doi.org/10.3390/app13063606)
- [10.3390/lubricants13050231](https://doi.org/10.3390/lubricants13050231)
- [10.1243/030932405x7737](https://doi.org/10.1243/030932405x7737)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 5 tables, 14 references (14 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Drafting, code generation and verification were assisted by AI tools (Grok Bot), and an independent pre-upload technical review was conducted with Google Gemini; the author reviewed all comments, derivations, code and outputs and takes full responsibility for the content. IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar (2 of 13 queries succeeded), OpenAlex (13 of 13 queries succeeded), Crossref (13 of 13 queries succeeded), arXiv (13 of 13 queries succeeded), Europe PMC (13 of 13 queries succeeded), and GitHub searches (4 of 4 queries succeeded), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Shaft-Radius Optimum of a Shrink-Fit Shaft-and-Hub Joint for Maximum Transmitted Torque at Prescribed Hub Outer Diameter and Axial Length under Interface Slip, Hub Yielding and Shaft Combined-Stress Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25646367](https://doi.org/10.5281/zenodo.25646367)

```bibtex
@misc{tseng2026b289,
  author       = {TSENG, I-WEI},
  title        = {Analytical Shaft-Radius Optimum of a Shrink-Fit Shaft-and-Hub Joint for Maximum Transmitted Torque at Prescribed Hub Outer Diameter and Axial Length under Interface Slip, Hub Yielding and Shaft Combined-Stress Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25646367},
  url          = {https://doi.org/10.5281/zenodo.25646367},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25646366. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
