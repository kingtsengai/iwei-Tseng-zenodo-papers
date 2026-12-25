# Analytical Pin-Diameter Optimum of a Knuckle Joint for Maximum Axial Load at Prescribed Outer Diameter and Eye and Fork Thicknesses under Pin Shear, Crushing and Bending and Eye and Fork Ligament Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25621408.svg)](https://doi.org/10.5281/zenodo.25621408)

- **Series:** #283
- **ID:** `b271`
- **Zenodo record:** [https://zenodo.org/records/25621408](https://zenodo.org/records/25621408)
- **DOI:** [10.5281/zenodo.25621408](https://doi.org/10.5281/zenodo.25621408)
- **Concept DOI:** [10.5281/zenodo.25621407](https://doi.org/10.5281/zenodo.25621407)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (850,503 bytes; MD5 `115571023b35b2eeea3f00f4fcc88b3b`)
- **Keywords:** knuckle joint, knuckle pin, pin joint, eye and fork ends, pin diameter, pin bending, ligament strength, transition diameter, analytical optimization, machine elements

## Summary

Within an idealized model of a knuckle joint with a prescribed common outer diameter \(D\) of the eye and the fork and prescribed eye and fork thicknesses \(t\) and \(t_1\), this preprint determines the pin diameter \(d\) that maximizes the axial tensile load when pin double shear is limited by \(\tau_p\), pin crushing is limited by \(\sigma_c\), pin bending is limited by \(\sigma_b\), the tension and shear-out of the eye and fork ligaments are limited by \(\sigma_{te}\) and \(\tau_e\), and the pin diameter is restricted to admissible bounds \(d_{\mathrm{lo}}\le d\le d_{\mathrm{hi}}\). The pin-diameter-to-outer-diameter ratio is \(x=d/D\). The ligament coefficient is \(K_L=\min(\sigma_{te},\tau_e)\min(t,2t_1)\), the dimensionless pin parameters are \(\alpha=\pi\tau_p D/(2K_L)\), \(\beta=\sigma_c\min(t,2t_1)/K_L\) and \(\gamma=\sigma_b\pi D^{2}/(32\ell K_L)\) with moment arm \(\ell=t/8+t_1/6\), and the normalized branches are \(p_P(x)=\min(\alpha x^{2},\beta x,\gamma x^{3})\) and \(p_L(x)=1-x\). The transition is \(x_t=\max(x_s,x_c,x_b)\), where \(x_s\) is given by a quadratic formula, \(x_c=1/(1+\beta)\), and \(x_b\) is the unique root in \((0,1)\) of the depressed cubic \(x^{3}+x/\gamma-1/\gamma=0\), given in closed form by Cardano's formula. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Pin-limited branch

For \(\alpha,\beta,\gamma>0\), each of \(\alpha x^{2}\), \(\beta x\) and \(\gamma x^{3}\) is strictly increasing on \((0,1)\), and so is the pin branch \(p_P(x)=\min(\alpha x^{2},\beta x,\gamma x^{3})\). A larger pin has a larger shear area, a larger projected crushing area and a larger bending section modulus, so the load allowed by the pin increases with the pin diameter.

### Lemma 2 — Ligament-limited branch

The branch \(p_L(x)=1-x\) is strictly decreasing on \((0,1)\), from \(1\) at \(x=0\) to \(0\) at \(x=1\). If the common outer diameter of the eye and the fork is prescribed, a larger pin leaves a narrower ligament between the pin hole and the outer surface, so the load allowed by the eye and the fork decreases.

### Lemma 3 — Candidate intersections

Let \(\alpha,\beta,\gamma>0\). Each pin mode meets the ligament branch at a unique point of \((0,1)\):
\[
x_s=\frac{-1+\sqrt{1+4\alpha}}{2\alpha},\qquad x_c=\frac{1}{1+\beta},
\]
and \(x_b\) is the unique root in \((0,1)\) of \(x^{3}+x/\gamma-1/\gamma=0\). With \(p=1/\gamma\), Cardano's formula gives
\[
x_b=\sqrt[3]{\frac{p}{2}+\sqrt{\Bigl(\frac{p}{2}\Bigr)^{2}+\Bigl(\frac{p}{3}\Bigr)^{3}}}+\sqrt[3]{\frac{p}{2}-\sqrt{\Bigl(\frac{p}{2}\Bigr)^{2}+\Bigl(\frac{p}{3}\Bigr)^{3}}}.
\]

### Lemma 4 — Branch crossing

Let \(\alpha,\beta,\gamma>0\). There is a unique \(x_t\in(0,1)\) with \(p_P(x_t)=1-x_t\), namely
\[
x_t=\max(x_s,x_c,x_b).
\]
Moreover \(p_P(x)<1-x\) for \(0<x<x_t\) and \(p_P(x)>1-x\) for \(x_t<x<1\), so the pin limit binds for \(x\le x_t\) and the ligament limit binds for \(x\ge x_t\). The transition is the pin diameter at which the governing pin stress and the governing ligament stress reach their allowable values at the same time. The peak value is \(p(x_t)=1-x_t\).

### Theorem 1 — Shape of the lower envelope

Let \(\alpha,\beta,\gamma>0\). On \((0,1)\) the normalized load \(p(x)=\min\bigl(p_P(x),1-x\bigr)\) is strictly increasing on \((0,x_t]\) and strictly decreasing on \([x_t,1)\). Its maximum is attained only at \(x=x_t\). On an admissible interval \([x_{\mathrm{lo}},x_{\mathrm{hi}}]\), the maximizer is
\[
x^{*}=\operatorname{median}(x_{\mathrm{lo}},x_t,x_{\mathrm{hi}}),
\]
and \(d^{*}=D x^{*}\). At an interior transition the optimum load is \(P^{*}=K_L D(1-x_t)\).

### Proposition 1 — Dependence on the limits

The candidate \(x_s\) is strictly decreasing in \(\alpha\), \(x_c\) is strictly decreasing in \(\beta\), and \(x_b\) is strictly decreasing in \(\gamma\). Hence the transition \(x_t=\max(x_s,x_c,x_b)\) is non-increasing in each of \(\alpha\), \(\beta\) and \(\gamma\). An interior optimum therefore moves toward a smaller pin diameter as the allowable pin shear, crushing or bending stress increases, and toward a larger pin diameter as the ligament allowable \(\min(\sigma_{te},\tau_e)\) increases, until another candidate takes over or an admissible bound is reached. A stronger pin still increases the optimum load, because the pin branch is non-decreasing in each pin allowable and the ligament branch does not depend on them.

### Proposition 2 — Diameter error and elasticity

If the diameter differs from \(d^{*}\), the load ratio \(P/P^{*}\) follows the lower envelope. Near an interior transition the envelope has a corner, because the active branch changes from the pin-limited branch to the ligament-limited branch. The right derivative at the transition is always \(-1\). The left derivative depends on the governing pin mode: if bending governs it is \(3(1-x_t)/x_t\), if shear governs it is \(2(1-x_t)/x_t\), and if crushing governs it is \((1-x_t)/x_t\). For the reference case, which is governed by bending with \(x_t=0.57509\), the left slope is \(2.217\), so a small diameter decrease below the optimum is penalized more, per unit diameter, than a small diameter increase above it. A diameter \(1\,\mathrm{mm}\) below the optimum \(d^{*}=57.509\,\mathrm{mm}\) reduces the load by \(5.1\%\), whereas a diameter \(1\,\mathrm{mm}\) above it reduces the load by \(2.4\%\). The shear elasticity of \(x_s\) lies strictly between \(-1/2\) and \(0\), the crushing elasticity of \(x_c\) strictly between \(-1\) and \(0\), and the bending elasticity of \(x_b\) strictly between \(-1/3\) and \(0\).

Numerical maximization over the pin diameter for a range of allowable stresses, thicknesses and admissible bounds, together with five illustrative dimensional cases, agrees with the analytical rule. Over 4000 random cases, with \(\alpha\) and \(\beta\) between \(0.2\) and \(20\), \(\gamma\) between \(0.1\) and \(60\), and random admissible bounds between \(0.05\) and \(0.95\), the analytical optimum never fell short of the numerical maximum. The Cardano root agreed with a bisection root of the cubic to within \(9.7\times 10^{-16}\). In case A, with \(D=100\,\mathrm{mm}\), \(t=62.5\,\mathrm{mm}\), \(t_1=37.5\,\mathrm{mm}\), \(\tau_p=45\,\mathrm{MPa}\), \(\sigma_c=120\,\mathrm{MPa}\), \(\sigma_b=90\,\mathrm{MPa}\), \(\sigma_{te}=75\,\mathrm{MPa}\), \(\tau_e=45\,\mathrm{MPa}\) and bounds \([0.25,0.75]\), one has \(x^{*}=0.57509\), giving \(d^{*}=57.509\,\mathrm{mm}\) and a load of \(119.506\,\mathrm{kN}\). The proportion \(d=D/2=50\,\mathrm{mm}\) gives \(78.540\,\mathrm{kN}\), about \(65.7\%\) of the optimum. In case B, with \(\sigma_b=200\,\mathrm{MPa}\), the optimum is \(d^{*}=47.338\,\mathrm{mm}\) and the load is \(148.112\,\mathrm{kN}\). In case E, with the reference joint and bounds \(0.25\le x\le 0.55\), the transition lies above the upper bound, so \(d^{*}=55\,\mathrm{mm}\) and \(P^{*}=104.536\,\mathrm{kN}\).

## Abstract

In a knuckle joint, the pin diameter sets the shear, crushing and bending capacities of the pin and, at the same time, the ligament that remains in the eye and the fork around the pin hole. Within an idealized model of a knuckle joint with a prescribed common outer diameter of the eye and the fork and prescribed eye and fork thicknesses, this work determines the pin diameter that maximizes the axial tensile load when pin double shear, pin crushing, pin bending and the tension and shear-out of the eye and fork ligaments are limited and the pin diameter is restricted to admissible bounds. Evaluating the pin-limited branch shows that the allowable load increases with the pin diameter, because a larger pin provides larger shear, crushing and bending capacities. If the ligaments are limited and the pin is not, the ligament-limited load decreases with the pin diameter, because a larger pin leaves a narrower ligament between the pin hole and the outer surface of the eye and the fork. The transition between the two branches occurs where the governing pin limit and the ligament limit are reached together, and it is the largest of three candidate intersections, which are given by a quadratic formula, a linear equation and the root of a depressed cubic. Solving the lower-envelope problem shows that the axial load has a single maximum at this transition when the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it. Expressing the transition through the active candidate shows that an interior optimum pin diameter decreases as the pin becomes stronger in bending or shear relative to the ligaments, while it increases as the ligament allowable increases. Numerical maximization over the pin diameter for a range of allowable stresses, thicknesses and admissible bounds, together with five illustrative dimensional cases, agrees with the analytical rule. Given the idealizations of uniform nominal stresses, the classical pin-bending moment, a common outer diameter of the eye and the fork, and a CPU-only calculation, these relations describe the pin-diameter optimum of this model rather than a design rule for a particular knuckle joint.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 8 tables, 9 references (9 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review, the Semantic Scholar searches completed 11 of 13 queries, and the arXiv searches completed 3 of 13 queries because of rate limits and timeouts; bibliographic metadata and DOIs were verified through Crossref, together with OpenAlex, Europe PMC and GitHub searches. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Pin-Diameter Optimum of a Knuckle Joint for Maximum Axial Load at Prescribed Outer Diameter and Eye and Fork Thicknesses under Pin Shear, Crushing and Bending and Eye and Fork Ligament Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25621408](https://doi.org/10.5281/zenodo.25621408)

```bibtex
@misc{tseng2026b271,
  author       = {TSENG, I-WEI},
  title        = {Analytical Pin-Diameter Optimum of a Knuckle Joint for Maximum Axial Load at Prescribed Outer Diameter and Eye and Fork Thicknesses under Pin Shear, Crushing and Bending and Eye and Fork Ligament Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25621408},
  url          = {https://doi.org/10.5281/zenodo.25621408},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25621407. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
