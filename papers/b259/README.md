# Analytical Spring-Index Optimum of a Helical Compression Spring for Maximum Stored Energy at Prescribed Outside Diameter and Solid Length

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25615202.svg)](https://doi.org/10.5281/zenodo.25615202)

- **Series:** #271
- **ID:** `b259`
- **Zenodo record:** [https://zenodo.org/records/25615202](https://zenodo.org/records/25615202)
- **DOI:** [10.5281/zenodo.25615202](https://doi.org/10.5281/zenodo.25615202)
- **Concept DOI:** [10.5281/zenodo.25615201](https://doi.org/10.5281/zenodo.25615201)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (212,397 bytes; MD5 `f5adbeb353d73d655776c7b524be1cf6`)
- **Keywords:** helical compression spring, spring index, stored energy, Wahl factor, outside diameter, solid length, inactive end coils, size-dependent allowable stress, quintic stationarity condition, analytical optimization

## Summary

Within an idealized model of a close-coiled helical compression spring of round wire, this preprint evaluates the stored energy when the Wahl-corrected shear stress reaches its allowable value and derives the spring index that maximizes that energy at prescribed outside diameter \(D_o\) and solid length \(L_s\). The optimum depends on the prescribed dimensions and the number \(e\) of inactive end coils only through \(\xi = e D_o/L_s\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Quintic stationarity condition

Let \(K = K_W\), \(\xi \ge 0\) and \(\tau_a\) independent of the wire diameter \(d\). On \(C > C_{\min}\), the dimensionless energy \(\phi(C)\) has a stationary point \(C^*\), which is a maximum, and every stationary point is a root greater than \(C_{\min}\) of the quintic equation
\[
-200C^5 + (400\xi + 673)C^4 + (996 - 1000\xi)C^3 - (319\xi + 442)C^2 + (688\xi - 196)C + 369(1-\xi) = 0.
\]

### Corollary 1 — No inactive end coils

If \(e = 0\), then \(\xi = 0\) and \(C^*\) is independent of \(D_o\) and \(L_s\). It is the unique root greater than one of
\[
200C^4 - 873C^3 - 123C^2 + 565C - 369 = 0,\qquad C^* = C_0 \approx 4.380115,
\]
at which \(K_W(C_0) \approx 1.3623\) and \(d^*/D_o = 1/(C_0+1) \approx 0.1859\).

### Proposition 1 — Dependence on \(\xi\)

The optimum \(C^*\) increases with \(\xi\). For small \(\xi\),
\[
C^* = C_0 + 0.674051\,\xi + 0.169258\,\xi^2 + 0.020794\,\xi^3 + O(\xi^4),
\]
and for large \(\xi\),
\[
C^* = 2\xi + 0.865 + O(\xi^{-1}).
\]

### Proposition 2 — Uncorrected stress

If \(K \equiv 1\), the stationary points of \(\phi\) satisfy \(C^2 - 2\xi C + \xi - 1 = 0\). For \(\xi = 0\) there is no stationary point with \(C > 1\), and \(\phi\) decreases with \(C\). For \(\xi > 0\) the larger root
\[
C^*_{\mathrm{unc}} = \xi + \sqrt{\xi^2 - \xi + 1}
\]
is a maximum, and it is smaller than the Wahl optimum for every \(\xi\) examined. The interior optimum for springs without inactive end coils is therefore produced by the stress correction.

### Proposition 3 — Size-dependent allowable stress

If \(\tau_a \propto d^{-m}\) with \(m < 1/2\), the stationarity condition remains a quintic. Because thinner wire is stronger, the size dependence favours larger indices, and \(C^*\) increases with \(m\). For \(m = 0.145\), a typical exponent for music wire, the optimum without inactive coils rises from \(4.3801\) to \(5.8726\).

### Proposition 4 — Index-error penalty

For a spring index \(C = r C^*\), the stored energy relative to the maximum is \(\phi(r C^*)/\phi(C^*)\). Numerically, the relative energy loss is about half the square of a small relative index error: a \(10\%\) error costs about \(0.4\)–\(0.6\%\), a \(20\%\) error about \(1.5\%\), and an index of twice the optimum about \(17\%\).

### Proposition 5 — Prescribed inside or mean diameter

If the inside diameter is prescribed and \(e = 0\), the stored energy decreases strictly for \(C > 1\), so the maximum on any admissible interval \(C \ge C_L > 1\) is attained at \(C = C_L\). A prescribed mean diameter gives an interior optimum near \(2.93\) when \(e = 0\).

Numerical maximization for a range of \(\xi\) and \(m\), and four illustrative dimensional cases, agrees with the polynomial roots to the precision of the numerical search. In case A, with closed and ground ends, \(D_o = 20\,\mathrm{mm}\) and \(L_s = 40\,\mathrm{mm}\), one has \(\xi = 1\) and \(C^* = 5.2397\), giving \(d^* = 3.205\,\mathrm{mm}\) and a stored energy of \(4.723\,\mathrm{J}\) at the allowable stress.

## Abstract

In a helical compression spring that must fit within a prescribed outside diameter and solid length, the spring index controls a trade-off between the wire cross-section, the number of active coils and the stress rise caused by coil curvature. Within an idealized model in which the stored energy is evaluated when the Wahl-corrected shear stress reaches its allowable value, this work determines the spring index that maximizes that energy. Evaluating the stationarity condition shows that the optimum spring index is a root of a quintic polynomial whose coefficients depend only on $\xi=eD_o/L_s$, the number $e$ of inactive end coils multiplied by the outside diameter $D_o$ and divided by the solid length $L_s$. In particular, when there are no inactive end coils, the optimum is independent of both prescribed dimensions and is the unique root greater than one of $200C^{4}-873C^{3}-123C^{2}+565C-369=0$, namely $C_0\approx4.3801$. The interior optimum is created by the stress correction: without the curvature and direct-shear correction, the stored energy decreases as the spring index increases whenever $e=0$, and the maximum lies at the lower end of the admissible range. Solving the same problem for an allowable stress that decreases with wire diameter as $d^{-m}$ raises the optimum index, and the stationarity condition remains a quintic for $m<1/2$. Extending the comparison to a prescribed inside diameter shows that, when few coils are inactive, the stored energy decreases with the spring index, so that the maximum lies at the smallest admissible index, whereas a prescribed mean diameter gives an interior optimum near $2.93$ when $e=0$. Numerical maximization for a range of $\xi$ and $m$, and four illustrative dimensional cases, agrees with the polynomial roots to the precision of the numerical search. Given the idealizations of a linear rate, a spring that can be deflected until the allowable stress is reached, an unconstrained free length, and the neglect of buckling, surge and fatigue, these relations describe the spring-index optimum of this model rather than a design rule for a particular spring.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 7 tables, 13 Crossref-verified references, and a 520/520 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

Verification: automated verification 520/520 PASS, 13 Crossref-verified DOIs, `IWEITSENG` acrostic PASS.

## Citation

TSENG, I-WEI. *Analytical Spring-Index Optimum of a Helical Compression Spring for Maximum Stored Energy at Prescribed Outside Diameter and Solid Length*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25615202](https://doi.org/10.5281/zenodo.25615202)

```bibtex
@misc{tseng2026b259,
  author       = {TSENG, I-WEI},
  title        = {Analytical Spring-Index Optimum of a Helical Compression Spring for Maximum Stored Energy at Prescribed Outside Diameter and Solid Length},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25615202},
  url          = {https://doi.org/10.5281/zenodo.25615202},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25615201. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
