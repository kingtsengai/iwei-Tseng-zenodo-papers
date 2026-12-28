# Robust Reconstruction of Spatial Distances and Metric Geometry from Noisy and Incomplete Causal Time Separations in Flat and Weakly Curved Spacetimes

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25717451.svg)](https://doi.org/10.5281/zenodo.25717451)

- **Series:** #304
- **ID:** `b292`
- **Zenodo record:** [https://zenodo.org/records/25717451](https://zenodo.org/records/25717451)
- **DOI:** [10.5281/zenodo.25717451](https://doi.org/10.5281/zenodo.25717451)
- **Concept DOI:** [10.5281/zenodo.25717450](https://doi.org/10.5281/zenodo.25717450)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-28
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (13 pages, A4, 264,643 bytes; MD5 `b2d5b42c0631f9d5492a49f17d0c35fd`)
- **Verification:** 300-trial Monte Carlo benchmarks matching first-order perturbation predictions within 7%, 27 Crossref-verified DOIs, independent pre-publication review with Gemini
- **Keywords:** Lorentzian geometry, causal set theory, proper-time separations, metric reconstruction, Lorentzian multidimensional scaling, perturbation bounds, de Sitter spacetime, weak-field Schwarzschild, Synge world function, local-patch embedding

## Summary

In Lorentzian geometry, proper-time separations between causally related events uniquely determine all spacelike distances and the Minkowski metric. This preprint formulates spatial metric recovery from incomplete, noisy causal proper-time graphs in \(2+1\) and \(3+1\) dimensions as masked regularized Lorentzian multidimensional scaling (RL-MDS) initialized by a causal-time Laplacian potential. First-order perturbation analysis yields variance formulas and spectral upper bounds controlled by the inverse causal-diamond aspect ratio \(T/R\). All numerical experiments were executed on CPU-only hardware; no experiment or physical measurement is claimed.

### Theorem 1 — First-order perturbation variance and spectral bound

For independent zero-mean proper-time measurement errors, the reconstructed spacelike distance error has first-order variance \(\mathrm{Var}(\delta d_{ab})=\sum_k (H_c g)_k^2 w_k\). In the simultaneous frame of the pair \((a,b)\), the first-order RMSE obeys a spectral upper bound controlled by \(1/\sigma_{\min}(\Delta P)\).

### Corollary 1 — Causal-diamond aspect-ratio scaling

If \(m\) reference events occupy a causal neighborhood of temporal extent \(T\) and spatial radius \(R=\alpha T\), the condition number scales as \(\kappa(\Delta P)\propto T/R=\alpha^{-1}\). Under homogeneous additive noise, \(\mathrm{RMSE}(\hat d_{ab})\propto m^{-1/2}(T/R)\sigma\).

### Noiseless recovery, dropout, and curvature

Exact noiseless tests on Poisson-sprinkled spacetime cylinders recover unobserved spacelike distances to RMSE \(5.0\times 10^{-11}\)–\(1.0\times 10^{-10}\). Sparse-graph tests show noiseless recovery to RMSE \(\le 4.5\times 10^{-8}\) up to \(60\%\) random link dropout, with persistent degradation near \(80\%\) dropout. Global flat embeddings in weakly curved de Sitter and static Schwarzschild spacetimes incur systematic \(O(RL^2)\) curvature bias; neighborhood-restricted local-patch RL-MDS reduces that bias by up to \(1.32\times\) in \(3+1\)-dimensional de Sitter space and \(1.38\times\) in weak-field Schwarzschild space.

## Abstract

In Lorentzian geometry, proper-time separations between causally related events uniquely determine all spacelike distances and the Minkowski metric, yet reconstruction under measurement noise, missing links, and curvature remains quantitatively uncharacterized. We formulate spatial metric recovery from incomplete, noisy causal proper-time graphs in \(2+1\) and \(3+1\) dimensions as masked regularized Lorentzian multidimensional scaling (RL-MDS) initialized by a causal-time Laplacian potential. Exact noiseless tests on Poisson-sprinkled spacetime cylinders recover all unobserved spacelike distances to root-mean-square errors of \(5.0\times 10^{-11}\)–\(1.0\times 10^{-10}\), outperforming zero-imputed classical Lorentzian MDS by nine orders of magnitude. Independent first-order perturbation analysis of the centered causal-anchor system yields first-order variance formulas and spectral upper bounds controlled by the inverse causal-diamond aspect ratio \(T/R\). Three-hundred-trial Monte Carlo benchmarks match these analytical predictions within \(7\%\) across \(\alpha\in[0.15,0.78]\), while global RL-MDS displays linear noise scaling (log-log slopes \(0.92\)–\(0.98\)). Sparse-graph tests show noiseless recovery to RMSE \(\le 4.5\times 10^{-8}\) up to \(60\%\) random link dropout; larger single-restart errors near \(70\%\)–\(75\%\) dropout are optimizer local minima removable by restarts, persistent degradation appears near \(80\%\) dropout, and error decreases with event density. Extending to weakly curved de Sitter and static Schwarzschild spacetimes via Synge’s world function, we show that global flat embeddings incur systematic \(O(RL^2)\) curvature bias. Neighborhood-restricted local-patch RL-MDS reduces curvature bias by up to \(1.32\times\) in \(3+1\)-dimensional de Sitter space and \(1.38\times\) in weak-field Schwarzschild space, exhibiting an optimal bias–variance radius \(\delta^*\). Given its \(O(|E|n)\) per-iteration cost and sub-second CPU runtime up to \(N=250\) events, this framework quantitatively anchors spatial geometry reconstruction from purely temporal separations.

## Related DOIs

- [10.4153/cjm-1967-102-6](https://doi.org/10.4153/cjm-1967-102-6)
- [10.1063/1.1704140](https://doi.org/10.1063/1.1704140)
- [10.1063/1.522874](https://doi.org/10.1063/1.522874)
- [10.1063/1.523436](https://doi.org/10.1063/1.523436)
- [10.1103/physrevlett.59.521](https://doi.org/10.1103/physrevlett.59.521)
- [10.1016/0375-9601(89)90474-x](https://doi.org/10.1016/0375-9601(89)90474-x)
- [10.1103/physrevlett.66.260](https://doi.org/10.1103/physrevlett.66.260)
- [10.1007/s41114-019-0023-1](https://doi.org/10.1007/s41114-019-0023-1)
- [10.1088/0264-9381/26/15/155013](https://doi.org/10.1088/0264-9381/26/15/155013)
- [10.1088/1361-6382/ab114b](https://doi.org/10.1088/1361-6382/ab114b)
- [10.1016/j.physletb.2007.03.068](https://doi.org/10.1016/j.physletb.2007.03.068)
- [10.1103/physrevd.87.044046](https://doi.org/10.1103/physrevd.87.044046)
- [10.1103/physrevlett.104.181301](https://doi.org/10.1103/physrevlett.104.181301)
- [10.1103/physrevd.88.124026](https://doi.org/10.1103/physrevd.88.124026)
- [10.1063/5.0290407](https://doi.org/10.1063/5.0290407)
- [10.1371/journal.pone.0187301](https://doi.org/10.1371/journal.pone.0187301)
- [10.1007/bf02287916](https://doi.org/10.1007/bf02287916)
- [10.1007/bf02288916](https://doi.org/10.1007/bf02288916)
- [10.1007/11815921_67](https://doi.org/10.1007/11815921_67)
- [10.1109/msp.2015.2398954](https://doi.org/10.1109/msp.2015.2398954)
- [10.1137/120875909](https://doi.org/10.1137/120875909)
- [10.1109/tase.2006.877401](https://doi.org/10.1109/tase.2006.877401)
- [10.12942/lrr-2011-7](https://doi.org/10.12942/lrr-2011-7)
- [10.1093/mnras/78.1.3](https://doi.org/10.1093/mnras/78.1.3)
- [10.1038/srep00793](https://doi.org/10.1038/srep00793)
- [10.1088/0264-9381/21/4/007](https://doi.org/10.1088/0264-9381/21/4/007)
- [10.1088/0264-9381/21/18/010](https://doi.org/10.1088/0264-9381/21/18/010)

## Disclosure

This preprint is a 13-page manuscript with 4 figures, 6 tables, and 28 references. All numerical experiments were executed deterministically on CPU-only hardware using Python 3, NumPy, SciPy, and Matplotlib. Grok Bot assisted with literature and GitHub prior-art searches, simulation and verification scripting, and manuscript drafting and editing, and Gemini conducted an independent pre-publication review; the author reviewed and verified all results and takes full responsibility for the content. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Robust Reconstruction of Spatial Distances and Metric Geometry from Noisy and Incomplete Causal Time Separations in Flat and Weakly Curved Spacetimes*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25717451](https://doi.org/10.5281/zenodo.25717451)

```bibtex
@misc{tseng2026b292,
  author       = {TSENG, I-WEI},
  title        = {Robust Reconstruction of Spatial Distances and Metric Geometry from Noisy and Incomplete Causal Time Separations in Flat and Weakly Curved Spacetimes},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25717451},
  url          = {https://doi.org/10.5281/zenodo.25717451},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25717450. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
