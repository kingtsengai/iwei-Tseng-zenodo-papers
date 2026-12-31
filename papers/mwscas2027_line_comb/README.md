# Condition Numbers and Orientation Rules for Line and Comb Preconditioners

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25848440.svg)](https://doi.org/10.5281/zenodo.25848440)

- **Series:** #311
- **ID:** `mwscas2027_line_comb`
- **Zenodo record:** [https://zenodo.org/records/25848440](https://zenodo.org/records/25848440)
- **DOI:** [10.5281/zenodo.25848440](https://doi.org/10.5281/zenodo.25848440)
- **Concept DOI:** [10.5281/zenodo.25848439](https://doi.org/10.5281/zenodo.25848439)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2027-01-01
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (4 pages, Letter, 446,230 bytes; MD5 `a59b853a31497bfd4679c973fd8b7117`)
- **Verification:** exact spectral pairing for uniform crossbar line preconditioners; WebGPU solver max relative error \(2.88\times 10^{-9}\) versus sparse LU on a Tesla T4
- **Keywords:** line preconditioners, comb preconditioners, condition number, analog in-memory computing, crossbar IR drop, anisotropic grids, preconditioned conjugate gradients, spanning-tree preconditioners, support graphs, WebGPU

## Summary

This preprint derives exact condition numbers for uniform crossbar line preconditioners, proves that uniform maximum conductance is worst-case, and proves condition numbers and orientation rules for grid line, forest, and comb preconditioners. A WebGPU PCG solver is evaluated on a Tesla T4; native OpenMP C and CUDA baselines are generally faster for single-RHS solves, so the contribution is the condition-number analysis. The work is derived from the earlier Zenodo preprint on analog in-memory computing crossbar scaling.

## Abstract

Interconnect wire resistance in analog in-memory computing (AIMC) crossbars and anisotropic resistive grids yields ill-conditioned symmetric positive definite (SPD) systems that challenge iterative solvers. We derive exact condition numbers for uniform crossbar line preconditioners, prove uniform maximum conductance is worst-case, and prove condition numbers and orientation rules for grid line, forest, and comb preconditioners. Exact spectral pairing for uniform \(N \times N\) crossbars gives \(\kappa = 1 + 2rG/\mu_1 = 1 + h\), bounded uniformly in \(N\) at fixed \(\alpha = rGN^2\). In non-uniform crossbars, replacing \(G\) with \(G_{\max}\) gives a proved upper bound, attained by uniform \(W=G_{\max}\), and an explicit test-vector lower bound. The same framework on anisotropic 2-D Dirichlet grids gives closed-form \(\kappa\) for line and forest preconditioners and proves the orientation threshold \(\rho^*\) (\(\rho^*=1\) for square grids). Spectral modal reduction for combs gives an exact secular equation proving centred-spine optimality and the square-grid orientation rule (\(\rho^*=1\)), plus a closed-form upper bound within \(1.082\times\) of exact \(\kappa\) for centred spines (\(1.0001\times\) for end spines) on the 21 tabulated cases, though looser off-centre. Evaluation of a WebGPU solver (FP32 inner PCG, FP64 refinement), run under Node.js/Dawn on a Tesla T4 Colab VM, gave \(2.88 \times 10^{-9}\) max relative error versus sparse LU. Native 2-thread OpenMP C and CUDA baselines on the same 2-vCPU/T4 host are generally faster than WebGPU for single-RHS solves, so the contribution is the condition-number analysis. Guidelines from the proved line, forest, and comb theorems set preconditioner orientation and spine placement; comb-versus-line superiority for \(N \ge 3\) remains a numerical observation.

## Related DOIs

- [10.5281/zenodo.25173210](https://doi.org/10.5281/zenodo.25173210)
- [10.5281/zenodo.25153073](https://doi.org/10.5281/zenodo.25153073)
- [10.1145/378239.379023](https://doi.org/10.1145/378239.379023)
- [10.1137/1.9780898718003](https://doi.org/10.1137/1.9780898718003)
- [10.1137/S0895479801390637](https://doi.org/10.1137/S0895479801390637)
- [10.1002/nla.343](https://doi.org/10.1002/nla.343)
- [10.1145/1007352.1007372](https://doi.org/10.1145/1007352.1007372)
- [10.1137/050641661](https://doi.org/10.1137/050641661)
- [10.1137/090771430](https://doi.org/10.1137/090771430)
- [10.1145/1007912.1007929](https://doi.org/10.1145/1007912.1007929)
- [10.1109/ICCAD.2011.6105383](https://doi.org/10.1109/ICCAD.2011.6105383)
- [10.1109/TCAD.2021.3060647](https://doi.org/10.1109/TCAD.2021.3060647)
- [10.1109/TCAD.2010.2091437](https://doi.org/10.1109/TCAD.2010.2091437)
- [10.1016/j.softx.2020.100617](https://doi.org/10.1016/j.softx.2020.100617)
- [10.1090/S0002-9947-1954-0059635-7](https://doi.org/10.1090/S0002-9947-1954-0059635-7)
- [10.1137/0709032](https://doi.org/10.1137/0709032)
- [10.1137/1031002](https://doi.org/10.1137/1031002)
- [10.1145/1391989.1391995](https://doi.org/10.1145/1391989.1391995)

## Disclosure

This preprint presents an analytical and numerical study (4 pages, 1 figure, 2 tables, 21 references). Large language models (Grok Bot, Claude, Gemini) assisted with LaTeX formatting, literature checks, script preparation, and editorial review, and suggested some results and proof steps; the author verified all proofs and checks. Theoretical and iteration-count sweeps ran on CPUs; GPU timings ran on a Tesla T4. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Condition Numbers and Orientation Rules for Line and Comb Preconditioners*. Zenodo, 2027. [https://doi.org/10.5281/zenodo.25848440](https://doi.org/10.5281/zenodo.25848440)

```bibtex
@misc{tseng2027mwscas2027_line_comb,
  author       = {TSENG, I-WEI},
  title        = {Condition Numbers and Orientation Rules for Line and Comb Preconditioners},
  year         = {2027},
  month        = {1},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25848440},
  url          = {https://doi.org/10.5281/zenodo.25848440},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25848439. Derived from 10.5281/zenodo.25173210. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
