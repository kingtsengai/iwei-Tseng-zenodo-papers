# Analytical Spring-Index Optimum of a Helical Torsion Spring on an Arbor for Maximum Stored Energy at Prescribed Outside Diameter and Axial Length

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25617368.svg)](https://doi.org/10.5281/zenodo.25617368)

- **Series:** #274
- **ID:** `b262`
- **Zenodo record:** [https://zenodo.org/records/25617368](https://zenodo.org/records/25617368)
- **DOI:** [10.5281/zenodo.25617368](https://doi.org/10.5281/zenodo.25617368)
- **Concept DOI:** [10.5281/zenodo.25617367](https://doi.org/10.5281/zenodo.25617367)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (209,364 bytes; MD5 `406ce16da43c25d93cd27898816ac02b`)
- **Keywords:** helical torsion spring, spring index, arbor, stored energy, allowable bending stress, coil contraction, outside diameter, axial length, analytical optimization, mechanical design

## Summary

Within an idealized model of close-wound body coils, this preprint determines the spring index \(C = D/d\) that maximizes the elastic energy stored when the outside diameter \(D_o\), the axial body length \(L_b\) and the arbor diameter \(D_a\) are prescribed, subject to an allowable bending stress and to arbor clearance. The arbor ratio is \(\rho = D_a/D_o\), the dimensionless allowable strain is \(\Sigma = \sigma_a/E\), and the admissible indices on the outer boundary satisfy \(C > C_{\min} = (1+\rho)/(1-\rho)\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Unconstrained stationarity condition \(4C^{4}-15C^{3}+3C^{2}+3C-3=0\)

If neither the stress limit nor the arbor limit binds at the unconstrained optimum, the stored energy is maximized when the spring fills the prescribed outside diameter, \(D+d=D_o\). The stress-limited normalized energy then has a unique maximum for \(C>1\), at the unique root greater than one of
\[
4C^{4}-15C^{3}+3C^{2}+3C-3=0,
\]
namely \(C_{\mathrm{u}}\approx3.49127\). The root does not depend on \(\rho\), \(\Sigma\), \(L_b/D_o\) or \(E\). The index \(C_{\mathrm{u}}\) is admissible only when \(\rho<(C_{\mathrm{u}}-1)/(C_{\mathrm{u}}+1)\approx0.5547\), and it is the optimum only if the allowable stress is reached before arbor contact at that index.

### Lemma 1 — Arbor-branch maximum

On the arbor-limited branch, the normalized energy has a unique maximum on \(C>C_{\min}\), at the unique positive root \(C_b\) of
\[
3\rho(\rho-1)C^{3}+(7\rho^{2}+4\rho-1)C^{2}+(5\rho^{2}+9\rho+4)C+(\rho+1)^{2}=0.
\]
For \(\rho=0\), the no-arbor limit, this cubic degenerates and \(C_b=2+\sqrt{5}\approx4.23607\). Across the arbor ratios examined, \(C_b>C_{\mathrm{u}}\).

### Theorem 2 — Optimum with stress and arbor limits

Let \(C_{\mathrm{u}}\) and \(C_b\) be as above. The index \(C^{*}\) that maximizes the stored energy is determined as follows.
1. If \(C_{\mathrm{u}}>C_{\min}\) and the stress limit is reached first at \(C_{\mathrm{u}}\), then \(C^{*}=C_{\mathrm{u}}\).
2. Otherwise, if the arbor limits the winding at \(C_b\), then \(C^{*}=C_b\), and the optimum does not depend on the allowable stress.
3. Otherwise, \(C^{*}\) is the smallest admissible root of the quartic obtained by equating the stress-limited and arbor-contact angles,
\[
4\Sigma\rho\,C^{4}+(4\Sigma+4\rho-4)C^{3}+(-4\Sigma\rho-4\Sigma+3\rho+5)C^{2}-2\rho C-\rho-1=0,
\]
and at that index the allowable bending stress is reached at the same rotation at which the loaded inside diameter equals the arbor diameter.

### Proposition 1 — Angular travel before arbor contact

The angular travel available before arbor contact increases with the index for all admissible \(C\). Maximizing that travel therefore favours a large index, whereas the stored energy is maximized at a finite index.

### Proposition 2 — Index-error penalty

If the index is \(C=qC^{*}\), the stored energy relative to the maximum is the ratio of the normalized energies at \(qC^{*}\) and at \(C^{*}\). On the unconstrained branch the maximum is smooth, and a \(10\%\) index error costs little energy. On the transition branch the maximum is a corner: an index slightly smaller than \(C^{*}\) can lose much more energy than an index slightly larger than \(C^{*}\), and if \(qC^{*}\le C_{\min}\) the spring does not fit over the arbor even in the free state.

Numerical maximization over the spring index for several arbor ratios and allowable stresses, together with four illustrative dimensional cases, agrees with the analytical conditions to the precision of the numerical search. In case A, with \(D_o=30\,\mathrm{mm}\), \(D_a=9.0\,\mathrm{mm}\), \(L_b=40\,\mathrm{mm}\) and \(\sigma_a=1400\,\mathrm{MPa}\), one has \(\rho=0.300\), \(\Sigma=0.0070\) and \(C^{*}=C_{\mathrm{u}}\approx3.4913\), giving \(d^{*}=6.680\,\mathrm{mm}\) and a stored energy of \(11.6343\,\mathrm{J}\).

## Abstract

In a helical torsion spring mounted over an arbor, the spring index sets the wire diameter, the number of coils and the rotation available before the coil closes onto the arbor. Within an idealized model of close-wound body coils, this work determines the spring index that maximizes the elastic energy stored when the outside diameter and the axial body length are prescribed, subject to an allowable bending stress and to arbor clearance. Evaluating the stationarity condition shows that, when neither limit binds at the unconstrained optimum, the optimum index is the unique root greater than one of $4C^{4}-15C^{3}+3C^{2}+3C-3=0$, namely $C_{\mathrm{u}}\approx3.49127$, and the optimum spring fills the prescribed outside diameter. If the arbor clearance is lost before the allowable stress is reached at that index, the stored energy is limited by arbor contact, and the optimum moves to a larger index. The transition index is the smallest admissible root of a quartic equation, and at that index the allowable bending stress is reached at the same rotation at which the loaded inside diameter equals the arbor diameter. Solving the arbor-limited branch shows that, when arbor contact occurs before the allowable stress at every admissible index, the optimum is the admissible root of a cubic equation and does not depend on the allowable stress. Extending the comparison to larger indices shows that the angular travel available before arbor contact increases with the index, so maximizing that travel favours a large index, whereas the stored energy is maximized at a finite index. Numerical maximization over the spring index for several arbor ratios and allowable stresses, together with four illustrative dimensional cases, agrees with the analytical conditions to the precision of the numerical search. Given the idealizations of close-wound coils, a linear moment--rotation relation, rigid legs and negligible friction, and a CPU-only calculation, these relations describe the spring-index optimum of this model rather than a design rule for a particular spring.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 5 tables, 8 Crossref-verified references, and a 549/549 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (cross-checked with Gemini), and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

Verification: automated verification 549/549 PASS, 8 Crossref-verified DOIs.

## Citation

TSENG, I-WEI. *Analytical Spring-Index Optimum of a Helical Torsion Spring on an Arbor for Maximum Stored Energy at Prescribed Outside Diameter and Axial Length*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25617368](https://doi.org/10.5281/zenodo.25617368)

```bibtex
@misc{tseng2026b262,
  author       = {TSENG, I-WEI},
  title        = {Analytical Spring-Index Optimum of a Helical Torsion Spring on an Arbor for Maximum Stored Energy at Prescribed Outside Diameter and Axial Length},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25617368},
  url          = {https://doi.org/10.5281/zenodo.25617368},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25617367. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
