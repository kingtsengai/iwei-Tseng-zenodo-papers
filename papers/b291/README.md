# Emergent Spacetime Dimension from Pure Causal Order: Finite-Scale Estimator Divergence, Conditioning Bias, and Bayesian Comparison of Poisson Sprinkling and Sequential Growth

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25717250.svg)](https://doi.org/10.5281/zenodo.25717250)

- **Series:** #303
- **ID:** `b291`
- **Zenodo record:** [https://zenodo.org/records/25717250](https://zenodo.org/records/25717250)
- **DOI:** [10.5281/zenodo.25717250](https://doi.org/10.5281/zenodo.25717250)
- **Concept DOI:** [10.5281/zenodo.25717249](https://doi.org/10.5281/zenodo.25717249)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-28
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (13 pages, A4, 260,825 bytes; MD5 `5f7feec089c426a40ea733f916d3b1bd`)
- **Verification:** CPU-only Monte Carlo ensembles with deterministic seed `MASTER_SEED = 20261228`, 28 Crossref-verified DOIs, independent pre-publication review with Gemini
- **Keywords:** causal set theory, emergent spacetime dimension, Myrheim-Meyer estimator, midpoint scaling, Bayesian dimension estimation, dimensional reduction, classical sequential growth, transitive percolation, temporal partial orders, Monte Carlo simulation

## Summary

In causal set theory, spacetime dimension is an emergent observable inferred solely from a discrete causal partial order. This v2 preprint evaluates four estimators—the pairwise and three-chain Myrheim–Meyer estimators, midpoint scaling, and geodesic-cone volume scaling—on static Minkowski sprinklings in \(d\in\{2,3,4\}\) for \(N\in[8,2000]\), and compares them with purely temporal sequential growth. Apparent small-scale dimensional reduction in four-dimensional diamonds is traced to finite-sample conditioning bias. An unconditioned empirical Bayesian posterior shows no systematic collapse toward \(d\approx 2\). All simulations ran on CPU-only hardware; no experiment or physical measurement is claimed.

### Finite-size divergence of four dimension estimators

On four-dimensional diamonds at \(N=8\), conditioning on non-empty three-chains or midpoints forces \(d_{\mathrm{MM}}^{(3)}=2.936\) and \(d_{\mathrm{MS}}=3.000\), while \(19.0\%\) of sprinklings are edgeless antichains. Pairwise Myrheim–Meyer converges rapidly, reaching \(4.042\pm 0.011\) by \(N=128\) in \(d=4\). Midpoint scaling is non-monotonic, overshooting to \(4.572\) at \(N=48\) before relaxing toward \(4\). Geodesic-cone scaling systematically underestimates dimension across \(N\le 2000\).

### Unconditioned empirical Bayesian posterior

An unconditioned posterior \(P(d\mid C_2,N)\) over \(d\in\{1,\ldots,6\}\), calibrated with 4000 realizations per dimension, is evaluated on 1000 independent test sprinklings at \(d_{\mathrm{true}}=4\) and \(N=8\). The posterior mean is \(\mathbb{E}[d\mid C_2]=4.341\pm 0.725\), with \(P(d\le 2\mid C_2)=0.028\) and \(99.6\%\) credible-set coverage. As \(N\) grows from 8 to 128, the posterior mean tightens to \(4.022\pm 0.111\).

### Sequential growth and multi-estimator consistency

Purely temporal sequential growth shows scale-dependent dimensional flow: transitive percolation collapses toward \(d\to 1\) for fixed \(p\) and diverges under \(p=c/N\). Power-law temporal-decay growth \(P(e_i\to e_n)=\alpha(n-i)^{-\gamma}\) transitions near \(\gamma=1.00\). Multi-estimator consistency—decay of \(|d_{\mathrm{MM}}^{(2)}-d_{\mathrm{MS}}|\) together with ascent of \(d_{\mathrm{GC}}\)—separates manifold-like sprinklings from non-manifold temporal posets.

## Abstract

In causal set theory, spacetime dimension is an emergent observable inferred solely from a discrete causal partial order rather than a fixed background input. Whether apparent small-scale dimensional reduction reflects genuine discrete geometry or finite-sample estimator bias remains a central question in quantum gravity. Evaluating four estimators—the pairwise and three-chain Myrheim–Meyer estimators (\(d_{\mathrm{MM}}^{(2)}\), \(d_{\mathrm{MM}}^{(3)}\)), midpoint scaling (\(d_{\mathrm{MS}}\)), and geodesic-cone volume scaling (\(d_{\mathrm{GC}}\))—across static Minkowski sprinklings in \(d\in\{2,3,4\}\) for \(N\in[8,2000]\) exposes strong finite-size divergence. In four-dimensional diamonds at \(N=8\), conditioning on non-empty three-chains or non-trivial midpoints forces \(d_{\mathrm{MM}}^{(3)}=2.936\) and \(d_{\mathrm{MS}}=3.000\) while \(19.0\%\) of sprinklings are edgeless antichains. To eliminate post-selection bias, we construct an unconditioned empirical Bayesian posterior \(P(d\mid C_2,N)\) over \(d\in\{1,\ldots,6\}\) calibrated with 4000 Monte Carlo realizations per dimension. Sampling 1000 independent test sprinklings at \(d_{\mathrm{true}}=4\) and \(N=8\) yields \(\mathbb{E}[d\mid C_2]=4.341\pm 0.725\), \(P(d\le 2\mid C_2)=0.028\), and \(99.6\%\) credible-set coverage, confirming no systematic collapse toward \(d\approx 2\). Extending the comparison to purely temporal sequential growth reveals genuine scale-dependent dimensional flow absent in static sprinklings. Numerical simulations of transitive percolation show collapse toward \(d\to 1\) for fixed \(p\) and divergence under \(p=c/N\), while power-law temporal-decay growth \(P(e_i\to e_n)=\alpha(n-i)^{-\gamma}\) transitions near \(\gamma=1.00\). Growing estimator discrepancies \(|d_{\mathrm{MM}}^{(2)}-d_{\mathrm{MS}}|\) and depressed \(d_{\mathrm{GC}}\) values demonstrate that multi-estimator consistency cleanly separates manifold-like sprinklings from non-manifold temporal posets.

## Related DOIs

- [10.1063/1.522874](https://doi.org/10.1063/1.522874)
- [10.1063/1.523436](https://doi.org/10.1063/1.523436)
- [10.1103/physrevlett.59.521](https://doi.org/10.1103/physrevlett.59.521)
- [10.1016/0375-9601(89)90474-x](https://doi.org/10.1016/0375-9601(89)90474-x)
- [10.1007/0-387-24992-3_7](https://doi.org/10.1007/0-387-24992-3_7)
- [10.1007/s41114-019-0023-1](https://doi.org/10.1007/s41114-019-0023-1)
- [10.1103/physrevd.90.084007](https://doi.org/10.1103/physrevd.90.084007)
- [10.1103/physrevd.67.024034](https://doi.org/10.1103/physrevd.67.024034)
- [10.1103/physrevlett.66.260](https://doi.org/10.1103/physrevlett.66.260)
- [10.1103/physrevd.87.044046](https://doi.org/10.1103/physrevd.87.044046)
- [10.1103/physrevd.88.124026](https://doi.org/10.1103/physrevd.88.124026)
- [10.1088/0264-9381/32/23/232001](https://doi.org/10.1088/0264-9381/32/23/232001)
- [10.1088/1361-6382/aa8535](https://doi.org/10.1088/1361-6382/aa8535)
- [10.1103/physrevd.97.066007](https://doi.org/10.1103/physrevd.97.066007)
- [10.1007/s10714-024-03281-1](https://doi.org/10.1007/s10714-024-03281-1)
- [10.1088/0264-9381/31/12/125007](https://doi.org/10.1088/0264-9381/31/12/125007)
- [10.1088/1361-6382/ab47cd](https://doi.org/10.1088/1361-6382/ab47cd)
- [10.1103/klxp-f94q](https://doi.org/10.1103/klxp-f94q)
- [10.1103/physrevd.61.024002](https://doi.org/10.1103/physrevd.61.024002)
- [10.1103/physrevd.63.104011](https://doi.org/10.1103/physrevd.63.104011)
- [10.1142/s0217732304015026](https://doi.org/10.1142/s0217732304015026)
- [10.1063/1.2435599](https://doi.org/10.1063/1.2435599)
- [10.1103/physrevlett.104.181301](https://doi.org/10.1103/physrevlett.104.181301)
- [10.1088/0264-9381/29/13/132001](https://doi.org/10.1088/0264-9381/29/13/132001)
- [10.1007/s10714-013-1569-y](https://doi.org/10.1007/s10714-013-1569-y)
- [10.1088/0264-9381/30/19/195016](https://doi.org/10.1088/0264-9381/30/19/195016)
- [10.1088/0264-9381/31/9/095007](https://doi.org/10.1088/0264-9381/31/9/095007)
- [10.1007/978-981-99-7681-2_77](https://doi.org/10.1007/978-981-99-7681-2_77)

## Disclosure

This v2 revision (13 pages, 4 figures, 3 tables, 30 references) corrects benchmark, dropout, and standard-error values, clarifies estimator attributions and discrepancy definitions, and regenerates figures and tables. All Monte Carlo simulations, Bayesian likelihood calibrations, and verification checks were executed on CPU-only hardware (8-core Linux x86_64, NumPy/SciPy) using deterministic random seeds. Grok Bot assisted with literature search, Crossref DOI verification, simulation scripting, figures, and drafting, and Gemini reviewed the manuscript; the author verified all results and takes full responsibility. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Emergent Spacetime Dimension from Pure Causal Order: Finite-Scale Estimator Divergence, Conditioning Bias, and Bayesian Comparison of Poisson Sprinkling and Sequential Growth*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25717250](https://doi.org/10.5281/zenodo.25717250)

```bibtex
@misc{tseng2026b291,
  author       = {TSENG, I-WEI},
  title        = {Emergent Spacetime Dimension from Pure Causal Order: Finite-Scale Estimator Divergence, Conditioning Bias, and Bayesian Comparison of Poisson Sprinkling and Sequential Growth},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25717250},
  url          = {https://doi.org/10.5281/zenodo.25717250},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25717249. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
