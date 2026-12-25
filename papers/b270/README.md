# Analytical Width Optimum of a Square Sunk Key for Maximum Transmitted Torque at Prescribed Shaft Diameter and Key Length under Key Shear, Key Crushing and Keyway-Weakened Shaft Torsion Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25621001.svg)](https://doi.org/10.5281/zenodo.25621001)

- **Series:** #282
- **ID:** `b270`
- **Zenodo record:** [https://zenodo.org/records/25621001](https://zenodo.org/records/25621001)
- **DOI:** [10.5281/zenodo.25621001](https://doi.org/10.5281/zenodo.25621001)
- **Concept DOI:** [10.5281/zenodo.25621000](https://doi.org/10.5281/zenodo.25621000)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (853,065 bytes; MD5 `1e2658cb94445a3526de20fba1763811`)
- **Keywords:** sunk key, parallel key, keyway, keyed shaft, shaft-hub connection, key width, shear and crushing stress, transition width, analytical optimization, machine elements

## Summary

Within an idealized model of a square sunk key of prescribed length \(L\) in a shaft of prescribed diameter \(d\), this preprint determines the key width \(b\) that maximizes the transmitted torque when key shear is limited by \(\tau_k\), key crushing is limited by \(\sigma_c\), the torsion of the keyway-weakened shaft is limited by \(\tau_s\), and the width is restricted to admissible bounds \(b_{\mathrm{lo}}\le b\le b_{\mathrm{hi}}\). The width-to-diameter ratio is \(x=b/d\). The governing key allowable is \(\tau_{\mathrm{eff}}=\min(\tau_k,\sigma_c/2)\), the dimensionless key parameter is \(\kappa=\tau_{\mathrm{eff}}L/(2\tau_s d)\), and the normalized branches are \(t_K(x)=\kappa x\) and \(t_S(x)=(\pi/16)(1-x/2)^{3}\). The transition reduced-diameter ratio \(u=1-x_t/2\) is the unique positive root of the depressed cubic \(u^{3}+\Gamma u-\Gamma=0\) with \(\Gamma=32\kappa/\pi\), given in closed form by Cardano's formula. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Key-limited branch

For \(\kappa>0\), the key-limited branch \(t_K(x)=\kappa x\) is strictly increasing on \((0,2)\). A wider key has a larger shear area and, for a square key, a larger crushing area, so the torque allowed by the key increases with the width.

### Lemma 2 — Shaft-limited branch

The shaft-limited branch \(t_S(x)=(\pi/16)(1-x/2)^{3}\) is strictly decreasing on \((0,2)\), from \(\pi/16\) at \(x=0\) to \(0\) at \(x=2\). A wider square key sits in a deeper keyway, so the reduced shaft diameter \(d_r=d-b/2\) is smaller and the torque allowed by the shaft decreases.

### Lemma 3 — Branch crossing

Let \(\kappa>0\) and \(\Gamma=32\kappa/\pi\). There is a unique \(x_t\in(0,2)\) with \(t_K(x_t)=t_S(x_t)\). With \(u=1-x_t/2\), \(u\) is the unique positive root of the depressed cubic
\[
u^{3}+\Gamma u-\Gamma=0,
\]
and
\[
u=\sqrt[3]{\frac{\Gamma}{2}+\sqrt{\Bigl(\frac{\Gamma}{2}\Bigr)^{2}+\Bigl(\frac{\Gamma}{3}\Bigr)^{3}}}+\sqrt[3]{\frac{\Gamma}{2}-\sqrt{\Bigl(\frac{\Gamma}{2}\Bigr)^{2}+\Bigl(\frac{\Gamma}{3}\Bigr)^{3}}},\qquad x_t=2(1-u).
\]
Moreover \(t_K<t_S\) for \(0<x<x_t\) and \(t_K>t_S\) for \(x_t<x<2\), so the key limit binds for \(x\le x_t\) and the shaft limit binds for \(x\ge x_t\). The transition is the width at which the governing key stress and the shaft stress reach their allowable values at the same time. The peak value is \(t(x_t)=\kappa x_t=2\kappa(1-u)\).

### Theorem 1 — Shape of the lower envelope

Let \(\kappa>0\). On \((0,2)\) the normalized torque \(t(x)=\min\bigl(\kappa x,(\pi/16)(1-x/2)^{3}\bigr)\) is strictly increasing on \((0,x_t]\) and strictly decreasing on \([x_t,2)\). Its maximum is attained only at \(x=x_t\). On an admissible interval \([x_{\mathrm{lo}},x_{\mathrm{hi}}]\), the maximizer is
\[
x^{*}=\operatorname{median}(x_{\mathrm{lo}},x_t,x_{\mathrm{hi}}),
\]
and \(b^{*}=d x^{*}\). At an interior transition the optimum torque is \(T^{*}=\tau_s d^{3}\kappa x_t=2\kappa(1-u)\tau_s d^{3}\).

### Proposition 1 — Dependence on the limits

The transition \(x_t\) is strictly decreasing in \(\kappa\). An interior optimum therefore moves toward a smaller width as the governing key allowable \(\tau_{\mathrm{eff}}\) or the key length \(L\) increases, and toward a larger width as the allowable shaft stress \(\tau_s\) or the shaft diameter \(d\) increases, until it reaches an admissible bound. An interior optimum is independent of \(\tau_k\) when crushing governs the key, and independent of \(\sigma_c\) when shear governs the key. A stronger key still increases the optimum torque, because both dimensional branches are non-decreasing in \(\tau_{\mathrm{eff}}\).

### Proposition 2 — Width error and elasticity

If the width differs from \(b^{*}\), the torque ratio \(T/T^{*}\) follows the lower envelope. Near an interior transition the envelope has a corner, because the active branch changes from the key-limited branch to the shaft-limited branch. The left derivative at the transition is \(\kappa\), and the magnitude of the right derivative is \(3\kappa(1-u)/u\). For \(u>3/4\), a small width decrease below the optimum is penalized more, per unit width, than a small width increase above it. For the reference case \(u=0.9118\), a width \(1\,\mathrm{mm}\) below the optimum \(b^{*}=8.820\,\mathrm{mm}\) reduces the torque by \(11.3\%\), whereas a width \(1\,\mathrm{mm}\) above it reduces the torque by \(3.3\%\). When the optimum is an interior transition, the elasticity of \(x_t\) with respect to \(\kappa\) is \(-u/(3-2u)\), which lies strictly between \(-1\) and \(0\) and approaches \(-1\) for a strong key.

Numerical maximization over the key width for a range of key lengths, allowable stresses and admissible bounds, together with five illustrative dimensional cases, agrees with the analytical rule. Over 4000 random cases, with \(\kappa\) between \(0.02\) and \(8\) and random admissible bounds between \(0.03\) and \(1.2\), the analytical optimum never fell short of the numerical maximum. The Cardano root agreed with a bisection root of the cubic to within \(8.9\times 10^{-16}\). In case A, with \(d=50\,\mathrm{mm}\), \(L=75\,\mathrm{mm}\), \(\tau_s=40\,\mathrm{MPa}\), \(\tau_k=45\,\mathrm{MPa}\), \(\sigma_c=110\,\mathrm{MPa}\) and bounds \([0.10,0.40]\), one has \(\kappa=0.84375\) and \(x^{*}=0.17641\), giving \(b^{*}=8.820\,\mathrm{mm}\) and a torque of \(744.21\,\mathrm{N\,m}\). The proportion \(b=d/4=12.5\,\mathrm{mm}\) gives \(657.69\,\mathrm{N\,m}\), about \(88.4\%\) of the optimum. In case C, with \(L=125\,\mathrm{mm}\), the optimum is \(b^{*}=5.830\,\mathrm{mm}\) and the torque is \(819.85\,\mathrm{N\,m}\). In case D, with \(d=30\,\mathrm{mm}\) and crushing governing the key, \(b^{*}=7.406\,\mathrm{mm}\) and \(T^{*}=124.97\,\mathrm{N\,m}\).

## Abstract

In a keyed shaft-hub connection, the width of a square sunk key sets the shear and crushing areas of the key and, because the key is square, the depth of the keyway that weakens the shaft. Within an idealized model of a square sunk key of prescribed length in a shaft of prescribed diameter, this work determines the key width that maximizes the transmitted torque when key shear, key crushing and the torsion of the keyway-weakened shaft are limited and the width is restricted to admissible bounds. Evaluating the key-limited branch shows that the allowable torque increases with the key width, because a wider key provides larger shear and crushing areas. If the shaft is limited and the key is not, the shaft-limited torque decreases with the key width, because a wider square key requires a deeper keyway and leaves a smaller reduced shaft diameter. The transition between the two branches occurs where the key and the weakened shaft reach their limits together, and the corresponding reduced-diameter ratio satisfies a depressed cubic equation whose single positive root is given by Cardano's formula. Solving the lower-envelope problem shows that the transmitted torque has a single maximum at this transition when the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it. Expressing the transition through the cubic root shows that an interior optimum width decreases as the key becomes stronger or longer relative to the shaft, with an elasticity between \(-1\) and \(0\) that approaches \(-1\) for a strong key. Numerical maximization over the key width for a range of key lengths, allowable stresses and admissible bounds, together with five illustrative dimensional cases, agrees with the analytical rule. Given the idealizations of a square key, uniform nominal stresses, the reduced-diameter model of the keyed shaft, and a CPU-only calculation, these relations describe the width optimum of this model rather than a design rule for a particular keyed connection.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 7 tables, 10 references (10 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review, the Semantic Scholar searches failed (0 of 13 queries), the OpenAlex searches completed 3 of 13 queries, and the arXiv searches completed 5 of 13 queries because of rate limits and timeouts; bibliographic metadata and DOIs were verified through Crossref, together with Europe PMC and GitHub searches. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Width Optimum of a Square Sunk Key for Maximum Transmitted Torque at Prescribed Shaft Diameter and Key Length under Key Shear, Key Crushing and Keyway-Weakened Shaft Torsion Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25621001](https://doi.org/10.5281/zenodo.25621001)

```bibtex
@misc{tseng2026b270,
  author       = {TSENG, I-WEI},
  title        = {Analytical Width Optimum of a Square Sunk Key for Maximum Transmitted Torque at Prescribed Shaft Diameter and Key Length under Key Shear, Key Crushing and Keyway-Weakened Shaft Torsion Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25621001},
  url          = {https://doi.org/10.5281/zenodo.25621001},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25621000. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
