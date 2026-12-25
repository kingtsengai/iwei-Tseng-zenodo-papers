# Analytical Toe-Angle Optimum of a Trailing Internal Expanding Shoe of a Drum Brake for Maximum Braking Torque at Prescribed Heel Angle under Lining-Pressure and Actuating-Force Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25618756.svg)](https://doi.org/10.5281/zenodo.25618756)

- **Series:** #277
- **ID:** `b265`
- **Zenodo record:** [https://zenodo.org/records/25618756](https://zenodo.org/records/25618756)
- **DOI:** [10.5281/zenodo.25618756](https://doi.org/10.5281/zenodo.25618756)
- **Concept DOI:** [10.5281/zenodo.25618755](https://doi.org/10.5281/zenodo.25618755)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (702,076 bytes; MD5 `a7bce7b74315df28dc986aac464b6e6e`)
- **Keywords:** drum brake, trailing shoe, internal expanding shoe, toe angle, lining arc, braking torque, actuating force, allowable lining pressure, transition toe angle, analytical optimization

## Summary

Within an idealized long-shoe model of a trailing internal expanding shoe, this preprint determines the toe angle \(\theta_2\) that maximizes the braking torque when the heel angle \(\theta_1\) is prescribed, subject to an allowable lining pressure \(p_a\), a limit \(F_a\) on the actuating force and admissible bounds \(\theta_{\mathrm{lo}}\le\theta_2\le\theta_{\mathrm{hi}}\). The pivot ratio is \(\delta=a/r\), and the dimensionless actuating-force limit is \(\Omega=F_a l/(b r^{2} p_a)\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Pressure-limited branch

For fixed \(\theta_1\in(0,\pi/2)\), the normalized pressure-limited torque \(f_p(\theta_2)=A(\theta_2)/s_a\) increases on \((\theta_1,\pi)\). If the actuating force is not limited and the largest lining pressure is limited, the optimum toe angle is therefore the largest admissible toe angle.

### Lemma 2 — Force-limited branch

For fixed \(\theta_1\), \(\mu\) and \(\delta\) with \(0<\delta<1\), the force-limited branch \(f_w(\theta_2)=A(\theta_2)/D(\theta_2)\) of the trailing shoe decreases with the toe angle over most of the admissible range, because a longer lining requires a larger actuating moment for a given peak pressure. The sign of \(f_w'\) is the sign of a function \(\psi(\theta_2)\) that does not depend on \(\delta\). For the friction coefficients typical of brake linings, \(\psi(\pi)>0\), so \(f_w\) decreases on \((\theta_1,\theta_m]\) and increases on \([\theta_m,\pi)\). For example, with \(\theta_1=15^{\circ}\) and \(\mu=0.35\), \(\theta_m\approx 149.25^{\circ}\), and \(f_w(165^{\circ})/f_w(\theta_m)\approx 1.004\).

### Lemma 3 — Transition toe angle

The branch ratio \(q(\theta_2)=D(\theta_2)/s_a\) increases on \((\theta_1,\pi)\). Hence there is at most one toe angle \(\theta_t\) at which \(q(\theta_t)=\Omega\). The pressure limit binds on \((\theta_1,\theta_t]\) and the actuating-force limit binds on \([\theta_t,\pi)\). At \(\theta_t\) the allowable pressure and the actuating-force limit are reached together.

### Theorem 1 — Optimum toe angle

The normalized braking torque \(f=\min(f_p,\Omega f_w)\) has at most one interior maximum, at the transition toe angle \(\theta_t\). On an admissible interval \([\theta_{\mathrm{lo}},\theta_{\mathrm{hi}}]\), the optimum \(\theta_2^{*}\) is the candidate with the largest torque among
\[
\theta_{\mathrm{lo}},\qquad\theta_{\mathrm{hi}},\qquad\theta_t\text{ if }\theta_{\mathrm{lo}}<\theta_t<\theta_{\mathrm{hi}}.
\]
The upper admissible bound can overtake this transition when the force-limited branch rises again near the end of the lining range.

### Proposition 1 — Comparison with a long lining

A common design choice is a long lining, with the toe angle well beyond \(90^{\circ}\). For a trailing shoe with a limited actuating force, a long lining can be far from optimal. For \(\theta_1=15^{\circ}\), \(\mu=0.35\), \(\delta=0.80\) and bounds \([30^{\circ},165^{\circ}]\), a toe angle of \(120^{\circ}\) gives about \(42.1\%\) of the optimum torque when \(\Omega\le 0.08\), and the upper bound \(165^{\circ}\) gives about \(41.1\%\). A small actuating-force limit therefore moves the optimum toward a smaller toe angle.

### Proposition 2 — Toe-angle error penalty

If the toe angle differs from \(\theta_2^{*}\), the braking torque relative to the maximum is the ratio of the normalized torques. At a transition optimum the torque curve has a corner: on the left it follows the pressure-limited branch, which increases with \(\theta_2\), and on the right it follows the force-limited branch, which decreases with \(\theta_2\) when \(\theta_t<\theta_m\). A decrease of the toe angle below a transition optimum can therefore lose more torque than an increase of the same size. At \(\Omega=0.20\), where \(\theta_2^{*}=45.31^{\circ}\), decreasing the toe angle by \(10^{\circ}\) leaves about \(70.2\%\) of the optimum torque, while increasing it by \(10^{\circ}\) leaves about \(86.7\%\).

Numerical maximization over the toe angle for a range of actuating-force limits and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Over 3000 random cases, the analytical optimum never fell short of the numerical maximum. In case A, with \(r=100\,\mathrm{mm}\), \(b=50\,\mathrm{mm}\), \(p_a=1.0\,\mathrm{MPa}\), \(\mu=0.35\), \(\delta=0.80\), \(l=160\,\mathrm{mm}\), \(\theta_1=15^{\circ}\), \(F_a=156.25\,\mathrm{N}\) and bounds \([30^{\circ},165^{\circ}]\), one has \(\Omega=0.0500\) and \(\theta_2^{*}=30^{\circ}\), giving a braking torque of \(21.394\,\mathrm{N\,m}\). A shoe with a toe angle of \(120^{\circ}\) would produce \(9.010\,\mathrm{N\,m}\), about \(42\%\) of the optimum. In case B, with \(F_a=1250\,\mathrm{N}\) and \(\Omega=0.4000\), the optimum is the transition toe angle \(\theta_2^{*}=63.50^{\circ}\), and the braking torque is \(101.621\,\mathrm{N\,m}\).

## Abstract

In a drum brake, the toe angle of the lining of an internal expanding shoe sets the arc of contact, the pressure distribution and the actuating moment needed to press the shoe against the drum. Within an idealized long-shoe model of a trailing shoe, this work determines the toe angle that maximizes the braking torque when the heel angle is prescribed, subject to an allowable lining pressure, a limit on the actuating force and admissible bounds on the toe angle. Evaluating the pressure-limited branch shows that the braking torque increases with the toe angle, so that a pressure limit alone favours the largest admissible toe angle. If the actuating force is limited, the force-limited torque of the trailing shoe decreases with the toe angle over most of the admissible range, because a longer lining requires a larger actuating moment for a given peak pressure. The transition between the two branches occurs where the allowable pressure and the actuating-force limit are reached together, at a toe angle defined by equality of the two branches. Solving the lower-envelope problem shows that the braking torque has at most one interior maximum, at the transition toe angle, and that the upper admissible bound can overtake this transition when the force-limited branch rises again near the end of the lining range. Extending the comparison to a limited actuating force shows that a long lining is not always preferable for a trailing shoe, and that a small actuating-force limit moves the optimum toward a smaller toe angle. Numerical maximization over the toe angle for a range of actuating-force limits and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Given the idealizations of rigid shoes, a constant Coulomb friction coefficient and a sinusoidal pressure distribution, and a CPU-only calculation, these relations describe the toe-angle optimum of this model rather than a design rule for a particular drum brake.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 6 tables, 9 references (9 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Toe-Angle Optimum of a Trailing Internal Expanding Shoe of a Drum Brake for Maximum Braking Torque at Prescribed Heel Angle under Lining-Pressure and Actuating-Force Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25618756](https://doi.org/10.5281/zenodo.25618756)

```bibtex
@misc{tseng2026b265,
  author       = {TSENG, I-WEI},
  title        = {Analytical Toe-Angle Optimum of a Trailing Internal Expanding Shoe of a Drum Brake for Maximum Braking Torque at Prescribed Heel Angle under Lining-Pressure and Actuating-Force Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25618756},
  url          = {https://doi.org/10.5281/zenodo.25618756},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25618755. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
