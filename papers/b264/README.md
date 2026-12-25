# Analytical Inner-Radius Optimum of a Disc Clutch for Maximum Torque Capacity at Prescribed Outer Radius under Pressure and Axial-Force Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25618341.svg)](https://doi.org/10.5281/zenodo.25618341)

- **Series:** #276
- **ID:** `b264`
- **Zenodo record:** [https://zenodo.org/records/25618341](https://zenodo.org/records/25618341)
- **DOI:** [10.5281/zenodo.25618341](https://doi.org/10.5281/zenodo.25618341)
- **Concept DOI:** [10.5281/zenodo.25618340](https://doi.org/10.5281/zenodo.25618340)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (851,572 bytes; MD5 `c54b9aca356823872fbc5c68ec2320b6`)
- **Keywords:** disc clutch, inner-radius ratio, uniform wear, torque capacity, allowable normal pressure, axial clamping force, outer radius, transition radius ratio, analytical optimization, mechanical design

## Summary

Within an idealized model of the engaged state under the uniform-wear assumption, this preprint determines the inner radius \(r_i\) that maximizes the torque capacity when the outer radius \(R_o\) is prescribed, subject to an allowable normal pressure \(p_a\), a limit \(W_a\) on the axial clamping force and admissible bounds \(r_{\min}\le r_i\le r_{\max}\). The inner-radius ratio is \(x=r_i/R_o\), and the dimensionless axial-force limit is \(\Omega=W_a/(2\pi p_a R_o^{2})\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Pressure-limited branch

The normalized pressure-limited torque \(f_p(x)=x(1-x^{2})\) increases on \((0,1/\sqrt{3}]\) and decreases on \([1/\sqrt{3},1)\). Its maximum value is
\[
f_p(1/\sqrt{3})=\frac{2}{3\sqrt{3}}\approx 0.38490.
\]
If the clamping force is not limited and \(1/\sqrt{3}\) lies in the admissible interval, the optimum ratio is the classical value \(1/\sqrt{3}\).

### Lemma 2 — Axial-force-limited branch

For \(\Omega>0\), the normalized axial-force-limited torque \(f_W(x)=\Omega(1+x)\) increases on \((0,1)\). On an interval where the axial-force limit binds, the torque capacity therefore increases with the inner radius, and the largest value on that interval is attained at its right endpoint. Since \(g(x)=x(1-x)\le 1/4\), the axial-force limit never binds when \(\Omega\ge 1/4\).

### Lemma 3 — Threshold for the upper transition

When \(\Omega<1/4\), the equation \(g(x)=\Omega\) has two roots
\[
x_L=\frac{1-\sqrt{1-4\Omega}}{2},\qquad x_R=\frac{1+\sqrt{1-4\Omega}}{2}.
\]
The axial-force limit binds on \((x_L,x_R)\), and the pressure limit binds on \((0,x_L]\) and \([x_R,1)\). Let \(\Omega_c=(\sqrt{3}-1)/3\approx 0.244017\). For \(0<\Omega<1/4\), \(x_R\ge 1/\sqrt{3}\) if and only if \(\Omega\le\Omega_c\), with equality at \(\Omega=\Omega_c\).

### Theorem 1 — Unimodality and optimum inner-radius ratio

For \(\Omega>0\), the normalized torque capacity \(f(x)=\min\bigl(f_p(x),f_W(x)\bigr)\) increases on \((0,m(\Omega)]\) and decreases on \([m(\Omega),1)\), where
\[
m(\Omega)=\begin{cases}
x_R=\dfrac{1+\sqrt{1-4\Omega}}{2}, & 0<\Omega\le\Omega_c,\\[1mm]
1/\sqrt{3}, & \Omega>\Omega_c.
\end{cases}
\]
On an admissible interval \([x_{\min},x_{\max}]\), the optimum ratio is the unconstrained maximizer \(m(\Omega)\) projected onto that interval:
\[
x^{*}=\min\bigl(\max\bigl(m(\Omega),x_{\min}\bigr),x_{\max}\bigr).
\]
Equivalently, \(x^{*}\) is \(x_{\min}\) if \(m(\Omega)\le x_{\min}\), \(x_{\max}\) if \(m(\Omega)\ge x_{\max}\), and otherwise \(m(\Omega)\), which is the upper transition ratio \(x_R\) if \(\Omega\le\Omega_c\) and \(1/\sqrt{3}\) if \(\Omega>\Omega_c\). The same optimum is obtained by comparing the torque capacity at the bounds, the classical ratio \(1/\sqrt{3}\) if it is admissible and pressure-limited there, and the admissible transition ratios.

### Proposition 1 — Comparison with the classical ratio

The classical ratio \(1/\sqrt{3}\) is the optimum when the clamping force can produce the allowable pressure at that ratio, that is, when \(\Omega\ge\Omega_c\), and when \(1/\sqrt{3}\) is admissible. When \(\Omega<\Omega_c\), the clamping force cannot produce the allowable pressure at \(x=1/\sqrt{3}\). If \(x_R\) is admissible and \(\Omega\le\Omega_c\), the ratio of the torque at the classical ratio to the optimum is
\[
\frac{f(1/\sqrt{3})}{f(x_R)}=\frac{1+1/\sqrt{3}}{1+x_R}.
\]
As \(\Omega\to 0\), this ratio approaches \((1+1/\sqrt{3})/2\approx 0.7887\). Thus, when the clamping force is small, choosing the classical ratio instead of the optimum can lose up to about \(21\%\) of the torque capacity, unless the upper bound \(x_{\max}\) limits the optimum. For example, at \(\Omega=0.15\) and bounds \([0.30,0.90]\), \(x^{*}=x_R\approx 0.8162\), and the classical ratio gives about \(86.8\%\) of the optimum torque.

### Proposition 2 — Radius-ratio error penalty

If the inner-radius ratio differs from \(x^{*}\), the torque capacity relative to the maximum is the ratio of the normalized torque capacities. At the classical ratio the curve is smooth, so a small error loses little torque. At the upper transition ratio the curve has a corner: on the left the torque follows the axial-force-limited branch, which increases with \(x\), and on the right it follows the pressure-limited branch, which decreases with \(x\). An increase of the ratio beyond a transition optimum can therefore lose more torque than a decrease of the same size. For \(\Omega=0.15\) and bounds \([0.30,0.90]\), increasing the ratio by \(0.05\) reduces the torque to about \(79.4\%\) of the optimum, whereas decreasing it by \(0.05\) reduces it to about \(97.3\%\).

Numerical maximization over the inner radius for a range of axial-force limits and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. In case A, with \(R_o=100\,\mathrm{mm}\), \(W_a=8800\,\mathrm{N}\), \(p_a=0.35\,\mathrm{MPa}\), \(\mu=0.30\) and bounds \([0.30,0.90]\), one has \(\Omega\approx 0.4002\) and \(x^{*}=0.5774\), giving \(r_i^{*}=57.735\,\mathrm{mm}\) and a torque capacity of \(126.966\,\mathrm{N\,m}\). In case B, with \(W_a=3300\,\mathrm{N}\) and \(\Omega\approx 0.1501\), the optimum is the upper transition ratio \(x^{*}=0.8161\), and a clutch with the classical ratio transmits \(78.079\,\mathrm{N\,m}\), about \(13\%\) less.

## Abstract

In a disc clutch, the inner radius of the annular friction surface sets the contact area, the mean friction radius and the normal pressure produced by the axial clamping force. Within an idealized model of the engaged state under the uniform-wear assumption, this work determines the inner radius that maximizes the torque capacity when the outer radius is prescribed, subject to an allowable normal pressure, a limit on the axial clamping force and admissible bounds on the inner radius. Evaluating the pressure-limited branch shows that its maximum occurs at the classical inner-to-outer radius ratio $1/\sqrt{3}$, provided that ratio is admissible and the axial clamping force is not limiting. If the axial clamping force is limited, the axial-force-limited torque increases as the inner radius increases, so that branch favours a larger inner radius. The transition between the two branches occurs where the allowable pressure and the axial-force limit are reached together, at radius ratios $(1\pm\sqrt{1-4\Omega})/2$. Solving the lower-envelope problem shows that the torque capacity is unimodal in the inner-radius ratio, and that the optimum is the classical ratio $1/\sqrt{3}$, the upper transition ratio, or one of the admissible bounds. Extending the comparison to a limited clamping force shows that the classical ratio remains optimal only when the normalized axial-force limit is at least $(\sqrt{3}-1)/3$, whereas a smaller limit moves the optimum toward a larger inner radius. Numerical maximization over the inner radius for a range of axial-force limits and admissible bounds, together with four illustrative dimensional cases, agrees with the analytical rule. Given the idealizations of the engaged state, uniform wear, rigid plates and Coulomb friction, and a CPU-only calculation, these relations describe the inner-radius optimum of this model rather than a design rule for a particular clutch.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 5 tables, 9 references (9 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Inner-Radius Optimum of a Disc Clutch for Maximum Torque Capacity at Prescribed Outer Radius under Pressure and Axial-Force Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25618341](https://doi.org/10.5281/zenodo.25618341)

```bibtex
@misc{tseng2026b264,
  author       = {TSENG, I-WEI},
  title        = {Analytical Inner-Radius Optimum of a Disc Clutch for Maximum Torque Capacity at Prescribed Outer Radius under Pressure and Axial-Force Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25618341},
  url          = {https://doi.org/10.5281/zenodo.25618341},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25618340. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
