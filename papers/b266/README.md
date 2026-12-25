# Analytical Groove-Angle Optimum of a V-Belt Drive for Maximum Transmitted Power under Belt-Tension and Flank-Pressure Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25619121.svg)](https://doi.org/10.5281/zenodo.25619121)

- **Series:** #278
- **ID:** `b266`
- **Zenodo record:** [https://zenodo.org/records/25619121](https://zenodo.org/records/25619121)
- **DOI:** [10.5281/zenodo.25619121](https://doi.org/10.5281/zenodo.25619121)
- **Concept DOI:** [10.5281/zenodo.25619120](https://doi.org/10.5281/zenodo.25619120)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (690,943 bytes; MD5 `bb1c60ffc8f5a714faee380c72c6630e`)
- **Keywords:** V-belt drive, pulley groove angle, wedge angle, flank pressure, belt tension, centrifugal tension, transmitted power, transition groove angle, analytical optimization, machine elements

## Summary

Within an idealized model of a matched V-belt and pulley groove, this preprint determines the groove semi-angle \(\beta\) that maximizes the transmitted power when the tight-side tension is limited by \(T_a\), the flank pressure is limited by \(p_a\), and the semi-angle is restricted to admissible bounds \(\beta_{\mathrm{lo}}\le\beta\le\beta_{\mathrm{hi}}\). The pressure scale is \(K=2w_f R p_a\), the centrifugal tension is \(T_c=mv^2\), and the normalized tension limit is \(\Lambda=(T_a-T_c)/K\). With \(s=\sin\beta\) and \(c=\mu\theta\), the normalized power is \(f(s)=\min(\Lambda,s)\bigl(1-\exp(-c/s)\bigr)\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Pressure-limited branch

For \(c>0\), the pressure-limited branch \(f_p(s)=s\bigl(1-\exp(-c/s)\bigr)\) is strictly increasing on \((0,1]\). A wider groove lowers the flank pressure produced by a given effective tension, so the effective tension allowed by the pressure limit increases in proportion to \(\sin\beta\). The tension ratio decreases as the groove widens, but the increase of the allowable tension dominates, and the pressure-limited power increases.

### Lemma 2 — Tension-limited branch

For \(c>0\) and \(\Lambda>0\), the tension-limited branch \(f_T(s)=\Lambda\bigl(1-\exp(-c/s)\bigr)\) is strictly decreasing on \((0,1]\). When the tension limit binds, the effective tight-side tension is fixed at \(T_a-T_c\). Widening the groove reduces the wedging action and the tension ratio, so the tension difference and the power decrease.

### Lemma 3 — Branch crossing

The branches satisfy \(f_p(s)<f_T(s)\) for \(s<\Lambda\), \(f_p(s)=f_T(s)\) for \(s=\Lambda\), and \(f_p(s)>f_T(s)\) for \(s>\Lambda\), whenever these values of \(s\) lie in \((0,1]\). The pressure limit therefore binds for \(s\le\Lambda\) and the tension limit binds for \(s\ge\Lambda\). At \(s=\Lambda\) the allowable belt tension and the allowable flank pressure are reached together.

### Theorem 1 — Shape of the lower envelope

Let \(c>0\) and \(\Lambda>0\). On \((0,1]\), the normalized power \(f(s)=\min(\Lambda,s)\bigl(1-\exp(-c/s)\bigr)\) is strictly increasing on \((0,\min(\Lambda,1)]\) and, if \(\Lambda<1\), strictly decreasing on \([\Lambda,1]\). Its maximum on \((0,1]\) is attained only at \(s=\min(\Lambda,1)\). On an admissible interval \([s_{\mathrm{lo}},s_{\mathrm{hi}}]\), the maximizer is the median of the bounds and this unconstrained maximizer:
\[
s^{*}=\operatorname{median}\bigl(s_{\mathrm{lo}},\min(\Lambda,1),s_{\mathrm{hi}}\bigr).
\]
Equivalently, \(\sin\beta^{*}=\operatorname{median}\bigl(\sin\beta_{\mathrm{lo}},\min(\Lambda,1),\sin\beta_{\mathrm{hi}}\bigr)\). When \(\Lambda<1\), the transition semi-angle is \(\beta_t=\arcsin\Lambda\). When \(\Lambda\ge 1\), the pressure limit does not bind for any \(\beta<\pi/2\), and \(\beta^{*}=\beta_{\mathrm{hi}}\).

### Proposition 1 — Independence of friction and wrap

If the transition is interior to the admissible interval, then \(\beta^{*}=\arcsin\Lambda\) depends only on \(\Lambda=(T_a-T_c)/K\) and is independent of \(\mu\) and \(\theta\). The value of the maximum power depends on \(\mu\theta\). The regime boundaries in \(\Lambda\) are therefore \(\Lambda=\sin\beta_{\mathrm{lo}}\) and \(\Lambda=\sin\beta_{\mathrm{hi}}\). Below the first boundary the optimum is the lower bound, between the boundaries it is the transition, and above the second boundary it is the upper bound.

### Proposition 2 — Belt speed and groove-angle error

The normalized limit \(\Lambda=(T_a-mv^2)/K\) decreases as the belt speed increases, as long as \(mv^2<T_a\). An interior optimum therefore moves toward a smaller semi-angle as the speed increases. When \(\Lambda\) falls to \(\sin\beta_{\mathrm{lo}}\), the optimum reaches the lower bound and remains there at higher speeds, until \(T_a\) is no longer larger than \(T_c\). If the semi-angle differs from \(\beta^{*}\), the power ratio \(P/P^{*}\) follows the lower envelope. Near an interior optimum the envelope has a corner, because the active branch changes from the pressure-limited branch to the tension-limited branch. A decrease of the semi-angle follows the pressure-limited branch, and an increase follows the tension-limited branch, so the loss is not symmetric in general.

Numerical maximization over the groove semi-angle for a range of tension limits, speeds and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Over 3000 random cases, the analytical optimum never fell short of the numerical maximum. In case A, with \(R=50\,\mathrm{mm}\), \(w_f=8\,\mathrm{mm}\), \(p_a=1.5\,\mathrm{MPa}\), \(m=0.12\,\mathrm{kg/m}\), \(v=15\,\mathrm{m/s}\), \(\mu=0.30\), \(\theta=180^{\circ}\), \(T_a=340\,\mathrm{N}\) and bounds \([17^{\circ},26^{\circ}]\), one has \(\Lambda=0.2608\) and \(\beta^{*}=17^{\circ}\), giving a transmitted power of \(4508.1\,\mathrm{W}\). In case B, with \(T_a=480\,\mathrm{N}\) and \(\Lambda=0.3775\), the optimum is the transition semi-angle \(\beta^{*}=22.18^{\circ}\), the power is \(6235.3\,\mathrm{W}\), and a semi-angle of \(18^{\circ}\) gives \(5298.9\,\mathrm{W}\), about \(85\%\) of the optimum.

## Abstract

In a V-belt drive, the groove angle of the pulley sets the wedging of the belt, the tension ratio that friction can sustain and the pressure on the belt flanks. Within an idealized model of a matched V-belt and pulley groove, this work determines the groove semi-angle that maximizes the transmitted power when the belt tension and the flank pressure are limited and the semi-angle is restricted to admissible bounds. Evaluating the pressure-limited branch shows that the transmitted power increases with the groove semi-angle, because a wider groove reduces the flank pressure produced by a given belt tension. If the belt tension is limited and the flank pressure is not, the tension-limited power decreases with the groove semi-angle, because a wider groove reduces the wedging action and the tension ratio. The transition between the two branches occurs where the allowable belt tension and the allowable flank pressure are reached together, at a semi-angle whose sine equals the ratio of the allowable effective tension to the pressure scale. Solving the lower-envelope problem shows that the transmitted power has a single maximum at this transition when the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it. Extending the comparison to belt speed shows that centrifugal tension lowers the allowable effective tension and moves an interior optimum toward a smaller groove semi-angle, while the interior optimum does not depend on the friction coefficient or the angle of wrap. Numerical maximization over the groove semi-angle for a range of tension limits, speeds and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Given the idealizations of a matched belt and groove, a constant Coulomb friction coefficient, negligible radial friction during seating and a CPU-only calculation, these relations describe the groove-angle optimum of this model rather than a design rule for a particular V-belt drive.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 7 tables, 9 references (9 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Groove-Angle Optimum of a V-Belt Drive for Maximum Transmitted Power under Belt-Tension and Flank-Pressure Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25619121](https://doi.org/10.5281/zenodo.25619121)

```bibtex
@misc{tseng2026b266,
  author       = {TSENG, I-WEI},
  title        = {Analytical Groove-Angle Optimum of a V-Belt Drive for Maximum Transmitted Power under Belt-Tension and Flank-Pressure Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25619121},
  url          = {https://doi.org/10.5281/zenodo.25619121},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25619120. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
