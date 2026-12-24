# Analytical Belt-Thickness Optimum of a Flat Belt Drive for Maximum Transmitted Power with Bending and Centrifugal Stresses

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25614592.svg)](https://doi.org/10.5281/zenodo.25614592)

- **Series:** #270
- **ID:** `b258`
- **Zenodo record:** [https://zenodo.org/records/25614592](https://zenodo.org/records/25614592)
- **DOI:** [10.5281/zenodo.25614592](https://doi.org/10.5281/zenodo.25614592)
- **Concept DOI:** [10.5281/zenodo.25614591](https://doi.org/10.5281/zenodo.25614591)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (232,916 bytes; MD5 `1d713fb6b9de62218b0ab63e7a4dcaf2`)
- **Keywords:** flat belt drive, belt thickness, transmitted power, bending stress, centrifugal stress, optimum belt speed, joint optimization, pulley diameter, closed-form optimum, analytical optimization

## Summary

Within an idealized maximum-stress model of a flat belt of thickness \(s\) and width \(b\) running over a smaller pulley of diameter \(d\), this preprint writes the transmitted power as \(P = kb sv\bigl(S - E_b s/(d+s) - \rho v^2\bigr)\) and derives the belt thickness that maximizes that power. The permissible stress \(S\) is shared by the tight-side tensile stress, the linear-elastic bending stress \(E_b s/(d+s)\) and the centrifugal stress \(\rho v^2\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Thickness optimum \(s^*/d = \sqrt{E_b/(E_b-a)}-1\)

Let \(d\) and \(v\) be fixed, and let \(a = S - \rho v^2\) be the stress margin left after the centrifugal stress. If \(0 < a < E_b\), then \(P\) as a function of \(s > 0\) has exactly one stationary point,
\[
\frac{s^*}{d} = y^* = \sqrt{\frac{E_b}{E_b-a}} - 1 = \frac{a}{\sqrt{E_b-a}\bigl(\sqrt{E_b}+\sqrt{E_b-a}\bigr)},
\]
which is a maximum. If \(a \le 0\), no positive power is possible. If \(a \ge E_b\), \(P\) increases with \(s\) for all \(s > 0\), and there is no interior maximum.

### Corollary 1 — Bending stress and maximum power

At the optimum of Theorem 1,
\[
\sigma_b^* = E_b - \sqrt{E_b(E_b-a)},\qquad
P^* = kbvd\bigl(\sqrt{E_b}-\sqrt{E_b-a}\bigr)^2.
\]
The bending stress at the optimum lies between \(a/2\) and \(a\). For small \(\alpha = a/E_b\),
\[
y^* = \frac{\alpha}{2} + \frac{3\alpha^2}{8} + \frac{5\alpha^3}{16} + O(\alpha^4),
\]
so the thin-belt approximation \(s_{\mathrm{thin}}/d = a/(2E_b)\) underestimates the optimum thickness.

### Proposition 1 — Thickness-error penalty

At fixed \(d\) and \(v\), with \(0 < a < E_b\), the power transmitted by a belt of thickness \(s = r s^*\) relative to the maximum is
\[
\frac{P(r s^*)}{P^*} = \frac{r(y^*+2-r)}{r y^*+1},\qquad 0 < r < y^*+2,
\]
and for a small relative error \(\varepsilon = r-1\),
\[
\frac{P}{P^*} = 1 - \frac{\varepsilon^2}{1+y^*} + O(\varepsilon^3).
\]

### Theorem 2 — Joint optimum at fixed pulley diameter \(3x^2-5x+2\eta=0\)

Let \(d\) be fixed and \(0 < \eta = S/E_b \le 1\). Then \(P(s,v)\) has a unique global maximizer in \(s > 0\), \(v > 0\), given by
\[
x^* = \frac{s^*}{d+s^*} = \frac{5-\sqrt{25-24\eta}}{6},
\]
the smaller root of \(3x^2-5x+2\eta=0\), together with the classical optimum belt speed \(\rho v^{*2} = (S-\sigma_b^*)/3\). At this optimum the tight-side tensile stress is twice the centrifugal stress. As \(\eta \to 0\), \(\sigma_b^*/S \to 2/5\), \(\sigma_{\mathrm{cf}}^*/S \to 1/5\) and \(\sigma_t^*/S \to 2/5\).

### Theorem 3 — Fixed rotational speed, pitch-line convention

Let \(\omega\) be fixed, let \(v = \omega(d+s)/2\), and let \(0 < S < 3E_b\). Then \(P\) has a unique stationary point in \(s > 0\), \(d > 0\) at which
\[
\sigma_b^* = \sigma_{\mathrm{cf}}^* = \sigma_t^* = \frac{S}{3},\qquad
P^* = \frac{2kb S^3}{27 E_b \rho \omega},
\]
and \(d^*/s^* = 3/\eta - 1\). The stationary point is a maximum.

### Proposition 2 — Fixed rotational speed, pulley-surface convention

Let \(\omega\) be fixed, let \(v = \omega d/2\), and let \(0 < \eta \le 1\). The stationary point of \(P\) in \(s > 0\), \(d > 0\) satisfies
\[
x^* = \frac{3-\sqrt{9-8\eta}}{4},\qquad \eta = x^*(3-2x^*),
\]
and at this point the centrifugal stress equals the tight-side tensile stress. As \(\eta \to 0\), both speed conventions give \(\sigma_b^* = \sigma_{\mathrm{cf}}^* = \sigma_t^* = S/3\).

Numerical maximization for a range of stress ratios agrees with the closed forms to the precision of the numerical search. For four illustrative belt materials, case A (leather-like) with \(d = 250\,\mathrm{mm}\) and \(v = 15\,\mathrm{m/s}\) gives an optimum thickness of \(2.90\,\mathrm{mm}\) and maximum power \(3013.5\,\mathrm{W}\); choosing the speed as well raises the optimum speed to \(22.66\,\mathrm{m/s}\) and the power by \(16.1\%\).

## Abstract

In a flat belt drive, the belt thickness controls a trade-off between the cross-sectional area available for tension and the bending stress induced where the belt wraps around the smaller pulley. Within an idealized maximum-stress model in which the permissible belt stress is shared by the tight-side tensile stress, the bending stress $E_b s/(d+s)$ and the centrifugal stress $\rho v^{2}$, this work determines the belt thickness that maximizes the transmitted power. Evaluating the stationarity condition at fixed pulley diameter $d$ and fixed belt speed $v$ gives the closed form $s^{*}/d=\sqrt{E_b/(E_b-a)}-1$, where $a=S-\rho v^{2}$ is the stress margin left after the centrifugal stress, provided that $0<a<E_b$. In this regime the bending stress at the optimum is $E_b-\sqrt{E_b(E_b-a)}$, which approaches $a/2$ when $a$ is small compared with the bending modulus, and the maximum power is $kbvd\,(\sqrt{E_b}-\sqrt{E_b-a})^{2}$. The classical optimum belt speed, at which the centrifugal stress is one third of the stress margin left by bending, is recovered when the thickness is held fixed. Solving jointly for the belt thickness and the belt speed at fixed pulley diameter gives $3x^{2}-5x+2S/E_b=0$ for $x=s/(d+s)$, and shows that the tight-side tensile stress is twice the centrifugal stress at the joint optimum, provided $S\le E_b$. Extending the joint problem to a fixed rotational speed, with the belt speed taken as the pitch-line speed, yields an optimum at which the bending stress, the centrifugal stress and the tight-side tensile stress are each one third of the permissible stress, whereas the pulley-surface speed convention makes the centrifugal and tight-side stresses equal. Numerical maximization for a range of stress ratios and for four illustrative belt materials agrees with the closed forms to the precision of the numerical search. Given the idealizations of a linear-elastic bending stress, a speed-independent friction coefficient, steady operation and a stress limit that is independent of fatigue life, these relations describe the belt-thickness optimum of this model rather than a selection rule for a particular belt.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 6 tables, 12 Crossref-verified references, and a 654/654 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

Verification: `rerun_check.py` 654/654 PASS, 12 Crossref-verified DOIs, `IWEITSENG` acrostic PASS, GitHub prior-art search PASS, Gemini + IEEE teammate pre-check PASS.

## Citation

TSENG, I-WEI. *Analytical Belt-Thickness Optimum of a Flat Belt Drive for Maximum Transmitted Power with Bending and Centrifugal Stresses*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25614592](https://doi.org/10.5281/zenodo.25614592)

```bibtex
@misc{tseng2026b258,
  author       = {TSENG, I-WEI},
  title        = {Analytical Belt-Thickness Optimum of a Flat Belt Drive for Maximum Transmitted Power with Bending and Centrifugal Stresses},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25614592},
  url          = {https://doi.org/10.5281/zenodo.25614592},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25614591. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
