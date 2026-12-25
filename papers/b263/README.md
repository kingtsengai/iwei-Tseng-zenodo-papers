# Analytical Cone-Angle Optimum of a Cone Clutch for Maximum Torque Capacity at Prescribed Outer Radius and Axial Length

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25617909.svg)](https://doi.org/10.5281/zenodo.25617909)

- **Series:** #275
- **ID:** `b263`
- **Zenodo record:** [https://zenodo.org/records/25617909](https://zenodo.org/records/25617909)
- **DOI:** [10.5281/zenodo.25617909](https://doi.org/10.5281/zenodo.25617909)
- **Concept DOI:** [10.5281/zenodo.25617908](https://doi.org/10.5281/zenodo.25617908)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (848,977 bytes; MD5 `4aa48ea40a6cb7bb1661fca87d48082c`)
- **Keywords:** cone clutch, semi-cone angle, uniform wear, torque capacity, allowable normal pressure, axial engaging force, outer radius, axial length, analytical optimization, mechanical design

## Summary

Within an idealized model of the engaged state under the uniform-wear assumption, this preprint determines the semi-cone angle \(\alpha\) that maximizes the torque capacity when the outer radius \(R_o\) and the axial length \(L\) of the friction surface are prescribed, subject to an allowable normal pressure \(p_a\), a limit \(W_a\) on the axial engaging force and a minimum semi-cone angle \(\alpha_{\min}\). The length ratio is \(\lambda = L/R_o\), the inner-radius ratio is \(x_2 = r_2/R_o = 1-\lambda\tan\alpha\), and the dimensionless axial-force limit is \(\Omega = W_a/(2\pi p_a R_o^{2})\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Stationary points of the pressure-limited branch

Let \(t = \tan\alpha\). The derivative of the normalized pressure-limited torque \(f_p\) with respect to \(t\) has the sign of
\[
p(t) = 3\lambda^{2}t^{3}-6\lambda t^{2}+(2\lambda^{2}+2)t-3\lambda.
\]
The cubic has a pair of admissible positive roots, corresponding to a local minimum followed by a local maximum of \(f_p\), only when \(\lambda < \lambda_c\), where \(\lambda_c\approx 0.266476\) is the positive root of
\[
32\lambda^{6}+129\lambda^{4}+216\lambda^{2}-16=0.
\]
For \(\lambda\ge\lambda_c\), \(f_p\) has no local maximum in the admissible range. For small \(\lambda\) the local maximum lies at a large angle: for \(\lambda=0.05\) it is at \(83.19^{\circ}\), for \(\lambda=0.10\) at \(76.21^{\circ}\), and for \(\lambda=0.20\) at \(60.37^{\circ}\).

### Lemma 2 — Axial-force-limited branch

For \(\Omega>0\), the normalized axial-force-limited torque \(f_W\) decreases with \(\alpha\) on the admissible range. On an interval where the axial-force limit binds, the torque capacity therefore decreases with \(\alpha\), and the largest value on that interval is attained at its left endpoint. Since \(x_2(1-x_2)\le 1/4\), the axial-force limit never binds when \(\Omega\ge 1/4\).

### Theorem 1 — Optimum semi-cone angle

Let \(\alpha_{\min}<\alpha_{\max}\). The semi-cone angle \(\alpha^{*}\) that maximizes the torque capacity is the candidate with the largest torque capacity among the following angles, each retained only if it is admissible:
1. the minimum angle \(\alpha_{\min}\);
2. the local maximum of \(f_p\), if it exists, is at least \(\alpha_{\min}\), and is pressure-limited, that is \(g\le\Omega\) there;
3. the transition angles
\[
\tan\alpha=\frac{1-\sqrt{1-4\Omega}}{2\lambda},\qquad\tan\alpha=\frac{1+\sqrt{1-4\Omega}}{2\lambda},
\]
that are at least \(\alpha_{\min}\).
At a transition angle the allowable pressure is reached at the inner radius at the same axial force as the axial-force limit. The candidate set contains at most four angles. If \(\Omega\ge 1/4\), there are no transition angles, and the optimum is \(\alpha_{\min}\) or the local maximum of \(f_p\), whichever gives the larger pressure-limited torque.

### Proposition 1 — Comparison with the minimum angle

Design guidance that keeps the semi-cone angle small, near \(\alpha_{\min}\), is consistent with easy disengagement and with the axial-force-limited branch, which decreases with \(\alpha\). It is not always consistent with the pressure-limited torque when the axial length is short. When \(\Omega\ge 1/4\) and \(\lambda<\lambda_c\), the local maximum of \(f_p\) can exceed \(f_p(\alpha_{\min})\). For \(\lambda=0.10\) and \(\alpha_{\min}=12^{\circ}\), \(f_p(12^{\circ})\approx 0.1980\) and the local maximum is \(f_p\approx 0.3959\) at \(76.21^{\circ}\), so the minimum angle gives about half of the pressure-limited optimum. When \(\lambda\) is larger, \(f_p\) decreases from \(\alpha_{\min}\), and the minimum angle is the pressure-limited optimum.

### Proposition 2 — Angle-error penalty

If the semi-cone angle differs from \(\alpha^{*}\), the torque capacity relative to the maximum is the ratio of the normalized torque capacities. At a local maximum the curve is smooth, so a small angle error loses little torque. At a transition angle the curve has a corner: on one side the torque follows the pressure-limited branch and on the other side the axial-force-limited branch, which decreases with \(\alpha\). For \(\lambda=0.10\) and \(\Omega=0.03\), an angle \(5^{\circ}\) below \(\alpha^{*}\) keeps \(99.1\%\) of the optimum torque, while an angle \(5^{\circ}\) above \(\alpha^{*}\) keeps \(77.9\%\).

Numerical maximization over the semi-cone angle for a range of length ratios and axial-force limits, together with four illustrative dimensional cases, agrees with the analytical candidate rule. In case A, with \(R_o=100\,\mathrm{mm}\), \(L=10\,\mathrm{mm}\), \(W_a=6600\,\mathrm{N}\), \(p_a=0.35\,\mathrm{MPa}\), \(\mu=0.30\) and \(\alpha_{\min}=12^{\circ}\), one has \(\lambda=0.100\), \(\Omega\approx 0.3001\) and \(\alpha^{*}=76.208^{\circ}\), giving \(r_2^{*}=59.263\,\mathrm{mm}\) and a torque capacity of \(130.597\,\mathrm{N\,m}\). A clutch with \(\alpha=12^{\circ}\) transmits \(65.312\,\mathrm{N\,m}\), about half as much.

## Abstract

In a cone clutch, the semi-cone angle sets the inner radius of the conical friction surface and the normal pressure that an axial engaging force produces. Within an idealized model of the engaged state under the uniform-wear assumption, this work determines the semi-cone angle that maximizes the torque capacity when the outer radius and the axial length of the friction surface are prescribed, subject to an allowable normal pressure, a limit on the axial engaging force and a minimum semi-cone angle. Evaluating the pressure-limited branch shows that its stationary points are roots of a cubic equation in the tangent of the semi-cone angle, and that a local maximum exists only when the axial-length-to-outer-radius ratio is below about $0.26648$. If the axial engaging force is limited, the axial-force-limited torque decreases as the semi-cone angle increases, so that branch favours the smallest admissible angle. The transition between the two branches occurs where the allowable pressure and the axial-force limit are reached together, at tangent values given by $(1\pm\sqrt{1-4\Omega})/(2\lambda)$. Solving the lower-envelope problem shows that the optimum is the minimum admissible angle, a transition angle, or the local maximum of the pressure-limited branch. Extending the comparison to larger angles shows that a large semi-cone angle can raise the pressure-limited torque when the axial length is short, whereas a limited axial force can move the optimum back toward smaller angles. Numerical maximization over the semi-cone angle for a range of length ratios and axial-force limits, together with four illustrative dimensional cases, agrees with the analytical candidate rule. Given the idealizations of the engaged state, uniform wear, rigid members and Coulomb friction, and a CPU-only calculation, these relations describe the cone-angle optimum of this model rather than a design rule for a particular clutch.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 5 tables, 8 Crossref-verified references, and a 390/390 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (cross-checked with Gemini), and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

Verification: automated verification 390/390 PASS, 8 Crossref-verified DOIs.

## Citation

TSENG, I-WEI. *Analytical Cone-Angle Optimum of a Cone Clutch for Maximum Torque Capacity at Prescribed Outer Radius and Axial Length*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25617909](https://doi.org/10.5281/zenodo.25617909)

```bibtex
@misc{tseng2026b263,
  author       = {TSENG, I-WEI},
  title        = {Analytical Cone-Angle Optimum of a Cone Clutch for Maximum Torque Capacity at Prescribed Outer Radius and Axial Length},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25617909},
  url          = {https://doi.org/10.5281/zenodo.25617909},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25617908. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
