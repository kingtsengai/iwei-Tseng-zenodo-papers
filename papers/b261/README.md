# Analytical Strip-Length Optimum of a Barrel-Wound Spiral Power Spring for Maximum Stored Energy at Prescribed Barrel, Arbor and Strip Thickness

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25616890.svg)](https://doi.org/10.5281/zenodo.25616890)

- **Series:** #273
- **ID:** `b261`
- **Zenodo record:** [https://zenodo.org/records/25616890](https://zenodo.org/records/25616890)
- **DOI:** [10.5281/zenodo.25616890](https://doi.org/10.5281/zenodo.25616890)
- **Concept DOI:** [10.5281/zenodo.25616889](https://doi.org/10.5281/zenodo.25616889)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (205,189 bytes; MD5 `9fcb5c026b1aa0e66500274138f3c36a`)
- **Keywords:** spiral power spring, mainspring, strip length, barrel, arbor, stored energy, fill factor, developing turns, allowable bending stress, analytical optimization

## Summary

Within an idealized model of concentric coils and linear bending, this preprint determines the active strip length \(L\) that maximizes the elastic energy stored when the barrel inner radius \(R\), the arbor radius \(r\) and the strip thickness \(t\) are prescribed, subject to an allowable bending stress. The arbor-to-barrel radius ratio is \(\rho = r/R\), the area fraction is \(\lambda = Lt/(\pi R^{2})\), and the fill factor is \(\phi = \lambda/(1-\rho^{2})\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Unconstrained stationarity condition \(\rho^{2}/\sqrt{\rho^{2}+\lambda}+1/\sqrt{1-\lambda}=1+\rho\)

If the stress limit does not bind, a stationary point of the stored energy satisfies
\[
\frac{\rho^{2}}{\sqrt{\rho^{2}+\lambda}}+\frac{1}{\sqrt{1-\lambda}}=1+\rho.
\]
For \(0<\rho<1\) this equation has a unique root \(\lambda_{\mathrm{u}}\) in \((0,1-\rho^{2})\), and that root is a maximum. The root depends on \(\rho\) only, not on the thickness ratio, the strip width, Young's modulus or the barrel radius. For \(\rho=1/3\), \(\lambda_{\mathrm{u}}\approx0.237398\) and \(\phi_{\mathrm{u}}\approx0.267073\), well below the half-area value \(\phi=1/2\).

### Lemma 1 — Monotonicity of \(g/\lambda\)

For \(0<\rho<1\), the ratio \(g(\lambda)/\lambda\) decreases from \((1-\rho)/(2\rho)\) as \(\lambda\to0^{+}\) to \(0\) as \(\lambda\to1-\rho^{2}\), where \(g\) is the dimensionless turn function. Consequently, for a fixed dimensionless allowable stress \(\Gamma=\sigma_{a}R/(Et)\) below \((1-\rho)/(2\rho)\), there is a unique transition \(\lambda_{\mathrm{c}}\) at which \(g(\lambda_{\mathrm{c}})/\lambda_{\mathrm{c}}=\Gamma\). The stress limit binds for \(\lambda<\lambda_{\mathrm{c}}\) and does not bind for \(\lambda\ge\lambda_{\mathrm{c}}\).

### Theorem 2 — Optimum with an allowable stress

Let \(\lambda_{\mathrm{u}}\) be the unconstrained maximizer of Theorem 1. If \(\lambda_{\mathrm{c}}\) does not exist, or if \(\lambda_{\mathrm{c}}\le\lambda_{\mathrm{u}}\), then \(\lambda^{*}=\lambda_{\mathrm{u}}\). If \(\lambda_{\mathrm{c}}>\lambda_{\mathrm{u}}\), then \(\lambda^{*}=\lambda_{\mathrm{c}}\). Thus \(\lambda^{*}=\max(\lambda_{\mathrm{u}},\lambda_{\mathrm{c}})\), with \(\lambda_{\mathrm{c}}\) omitted when the stress limit never binds. In the second case the optimum spring reaches the allowable stress precisely when it is fully wound. The switch occurs when \(\lambda_{\mathrm{c}}=\lambda_{\mathrm{u}}\). For \(\rho=1/3\) this value is \(\Gamma\approx0.548801\). As \(\Gamma\) decreases, \(\lambda_{\mathrm{c}}\) increases toward \(1-\rho^{2}\).

### Proposition 1 — Comparison with the half-area rule

The half-area rule chooses \(\lambda_{\mathrm{h}}=(1-\rho^{2})/2\) to maximize the developing turns. Without a stress limit, \(\lambda_{\mathrm{u}}<\lambda_{\mathrm{h}}\) for the arbor ratios considered here, so the energy-optimal strip is shorter than the half-area strip. For \(0.2\le\rho\le0.5\), the half-area spring stores about \(72\%\) to \(82\%\) of the unconstrained maximum energy. When the stress limit binds and \(\lambda_{\mathrm{c}}\) is near \(\lambda_{\mathrm{h}}\), the half-area length can be close to the optimum.

### Proposition 2 — Length-error penalty

If the length is \(L=qL^{*}\), the stored energy relative to the maximum is the ratio of the normalized energies at \(\lambda=q\lambda^{*}\) and at \(\lambda^{*}\). On the unconstrained branch the maximum is smooth, and a \(10\%\) length error costs less than \(0.5\%\) at \(\rho=1/3\). On the stress-limited branch the maximum is a corner: a length slightly smaller than \(L^{*}\) reduces the energy in proportion to the length reduction, while a length slightly larger than \(L^{*}\) can reduce the energy more sharply.

Numerical maximization over the strip length for several arbor ratios and allowable stresses, together with four illustrative dimensional cases, agrees with the analytical conditions to the precision of the numerical search. In case A, with \(R=5.5\,\mathrm{mm}\), \(r=1.8\,\mathrm{mm}\), \(t=0.12\,\mathrm{mm}\) and \(\sigma_{a}=1500\,\mathrm{MPa}\), one has \(\Gamma=0.3438\) and \(\phi^{*}=0.523\), giving \(L^{*}=369.8\,\mathrm{mm}\) and a stored energy of \(0.0998\,\mathrm{J}\).

## Abstract

In a barrel-wound spiral power spring, the strip length sets both the rotational stiffness and the number of turns that can be developed between the fully wound and the fully let-down states. Within an idealized model of concentric coils and linear bending, this work determines the strip length that maximizes the elastic energy stored when the barrel radius, the arbor radius and the strip thickness are prescribed, subject to an allowable bending stress. Evaluating the stationarity condition shows that, when the stress limit does not bind, the optimum area fraction $\lambda=Lt/(\pi R^{2})$ satisfies $\rho^{2}/\sqrt{\rho^{2}+\lambda}+1/\sqrt{1-\lambda}=1+\rho$, where $\rho$ is the arbor-to-barrel radius ratio, and that the corresponding fill factor lies below the half-area value that maximizes the number of turns. If the allowable stress is reached before the spring is fully wound at that length, the stored energy rises with length while the stress limit binds and falls after the full winding becomes admissible, so the optimum is the length at which the fully wound stress equals the allowable stress. The transition length is defined by $g(\lambda)/\lambda=\sigma_a R/(Et)$, with $g$ the dimensionless turn function, and it depends on the arbor ratio and on the ratio of the allowable strain to the thickness ratio. Solving the transition condition shows that the optimum fill factor increases as the allowable stress decreases and returns to the unconstrained value once the stress limit no longer binds. Extending the comparison to the half-area length shows that, for arbor ratios from $0.2$ to $0.5$, the half-area spring stores about $72\%$ to $82\%$ of the unconstrained maximum energy. Numerical maximization over the strip length for several arbor ratios and allowable stresses, together with four illustrative dimensional cases, agrees with the analytical conditions to the precision of the numerical search. Given the idealizations of concentric coils, linear torque, negligible friction and inactive ends, and a CPU-only calculation, these relations describe the strip-length optimum of this model rather than a design rule for a particular spring.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 6 tables, 10 references of which 9 are Crossref-verified, and a 271/271 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (cross-checked with Gemini), and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

Verification: automated verification 271/271 PASS, 9 Crossref-verified DOIs.

## Citation

TSENG, I-WEI. *Analytical Strip-Length Optimum of a Barrel-Wound Spiral Power Spring for Maximum Stored Energy at Prescribed Barrel, Arbor and Strip Thickness*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25616890](https://doi.org/10.5281/zenodo.25616890)

```bibtex
@misc{tseng2026b261,
  author       = {TSENG, I-WEI},
  title        = {Analytical Strip-Length Optimum of a Barrel-Wound Spiral Power Spring for Maximum Stored Energy at Prescribed Barrel, Arbor and Strip Thickness},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25616890},
  url          = {https://doi.org/10.5281/zenodo.25616890},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25616889. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
