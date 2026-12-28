# Exact O(N^2) Incremental-Delta and Bitset Algorithms for the Benincasa-Dowker-Glaser Causal-Set Action and Parallel-Tempering MCMC Validation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25717811.svg)](https://doi.org/10.5281/zenodo.25717811)

- **Series:** #305
- **ID:** `b293`
- **Zenodo record:** [https://zenodo.org/records/25717811](https://zenodo.org/records/25717811)
- **DOI:** [10.5281/zenodo.25717811](https://doi.org/10.5281/zenodo.25717811)
- **Concept DOI:** [10.5281/zenodo.25717810](https://doi.org/10.5281/zenodo.25717810)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-28
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (13 pages, A4, 306,498 bytes; MD5 `3d682beb6e14c8b80476ef878fd9d4dc`)
- **Verification:** bit-exact static bitset counts (`max_abs_diff = 0`) up to \(N=1024\), machine-precision incremental updates (\(\le 2.3\times 10^{-13}\)) across 12,000 Metropolis steps, 29 Crossref-verified DOIs, independent pre-publication review with Gemini and Claude
- **Keywords:** causal set theory, Benincasa-Dowker-Glaser action, incremental MCMC, nested-interval cancellation, bitset algorithms, parallel tempering, phase transition, finite-size scaling, Kleitman-Rothschild posets, Roofline performance model

## Summary

Incremental evaluation of the Benincasa–Dowker–Glaser (BDG) causal-set action bottlenecks Markov chain Monte Carlo studies of emergent spacetime. This 13-page v2 preprint pairs 64-bit topologically windowed transitive-closure bitsets with a nested-interval cancellation lemma that reduces 2D-order permutation swap proposals to an exact \(O(N^2)\) incremental delta-update. Parallel-tempering MCMC validates the kernel on the 2D-order continuum-to-crystal phase transition. All wall-clock benchmarks and MCMC runs were executed strictly on CPU; no GPU hardware runs were performed, and no experiment or physical measurement is claimed.

### Lemma 1 — Nested-interval cancellation and non-straddling invariance

Swapping \(\pi(a)\leftrightarrow\pi(b)\) with \(a<b\) leaves every nested interval (\(i<a<b<j\)) and every non-straddling non-endpoint interval strictly invariant. Updates are restricted to two disjoint straddling Cartesian products with exact \(\pm 1\) signs and to the \(2N-3\) endpoint pairs touching \(a\) or \(b\).

### Bit-exact verification and CPU benchmarks

Exactness tests up to \(N=1024\) confirm bit-exact static bitset counts and machine-precision incremental updates across 12,000 Metropolis steps. Five-trial CPU-only benchmarks on an 8-core Intel Xeon achieve \(85.2\times\) (2D) and \(89.2\times\) (4D) static bitset speedups at \(N=1024\). The incremental delta kernel reaches \(1221.5\times\) over naive \(O(N^3)\) counting (\(14.3\times\) over full bitsets), crossing over above \(N=32\). An integer/bitwise Roofline model compares measured single-core throughput (\(0.58\)–\(3.64\) Gops/s) against analytical memory-bandwidth ceilings across \(I\in[0.188,0.375]\) ops/byte.

### Parallel-tempering validation and action separation

Extended parallel-tempering MCMC across \(N\in\{32,48,64,96\}\) under standard \(4\epsilon\) normalization tracks Glaser–O’Connor–Surya (2018) \(\beta_c\) values at \(\epsilon=0.5\) within \(8.5\%\)–\(11.8\%\). Susceptibility peaks scale as \(\chi_{S,\max}\propto N^{2.85}\) (95% CI \([1.91,3.31]\)) at \(\epsilon=1.0\), consistent with first-order \(N^3\) growth. Numerical ensembles up to \(N=512\) verify \(O(-N^2)\) BDG action separation of Kleitman–Rothschild and bilayer posets from Minkowski sprinklings in 2D and exact \(4\sqrt{\epsilon/6}\) smeared 4D forms.

## Abstract

Incremental evaluation of the Benincasa–Dowker–Glaser (BDG) causal-set action bottlenecks Markov chain Monte Carlo (MCMC) studies of emergent spacetime. Whereas naive interval counting scales as \(O(N^3)\), we pair 64-bit topologically windowed bitsets with a nested-interval cancellation lemma reducing 2D-order swap proposals to an exact \(O(N^2)\) delta-update. Exactness tests up to \(N=1024\) confirm bit-exact static bitset counts (`max_abs_diff = 0`) and machine-precision incremental \(\Delta S\) (\(\le 2.3\times 10^{-13}\)) across 12,000 Metropolis steps. Independent five-trial CPU benchmarks yield \(85.2\times\) (2D) and \(89.2\times\) (4D) bitset speedups at \(N=1024\), while the delta kernel reaches \(1221.5\times\) over naive counting (\(14.3\times\) over bitsets), crossing over above \(N=32\). To diagnose hardware limits, an integer/bitwise Roofline model compares measured single-core throughput (\(0.58\)–\(3.64\) Gops/s) against analytical memory-bandwidth ceilings across \(I\in[0.188,0.375]\) ops/byte. Simulations using extended parallel-tempering MCMC across \(N\in\{32,48,64,96\}\) validate the kernel on the 2D-order phase transition under standard \(4\epsilon\) normalization, tracking Glaser–O’Connor–Surya \(\beta_c\) values at \(\epsilon=0.5\) within \(8.5\%\)–\(11.8\%\). Empirical susceptibility peaks scale monotonically as \(\chi_{S,\max}\propto N^{2.85}\) (95% CI \([1.91,3.31]\), \(\epsilon=1.0\)) and \(N^{3.68}\) (\(\epsilon=0.5\)), consistent with first-order \(N^3\) growth while round-trip and autocorrelation diagnostics quantify large-\(N\) metastability. Numerical ensembles up to \(N=512\) verify \(O(-N^2)\) separation of Kleitman–Rothschild and bilayer posets from Minkowski sprinklings in 2D and \(4\sqrt{\epsilon/6}\) smeared 4D actions. Given its exact verification and honest mixing diagnostics, this framework establishes a reproducible baseline for larger causal-set simulations.

## Related DOIs

- [10.1103/physrevlett.59.521](https://doi.org/10.1103/physrevlett.59.521)
- [10.1103/physrevd.61.024002](https://doi.org/10.1103/physrevd.61.024002)
- [10.1007/s41114-019-0023-1](https://doi.org/10.1007/s41114-019-0023-1)
- [10.1088/0264-9381/32/23/232001](https://doi.org/10.1088/0264-9381/32/23/232001)
- [10.1090/s0002-9947-1975-0369090-9](https://doi.org/10.1090/s0002-9947-1975-0369090-9)
- [10.1063/1.523869](https://doi.org/10.1063/1.523869)
- [10.1080/10586458.2016.1158134](https://doi.org/10.1080/10586458.2016.1158134)
- [10.1088/1361-6382/aa980b](https://doi.org/10.1088/1361-6382/aa980b)
- [10.1007/s10714-024-03281-1](https://doi.org/10.1007/s10714-024-03281-1)
- [10.1103/physrevlett.104.181301](https://doi.org/10.1103/physrevlett.104.181301)
- [10.1088/0264-9381/30/19/195016](https://doi.org/10.1088/0264-9381/30/19/195016)
- [10.1088/0264-9381/31/9/095007](https://doi.org/10.1088/0264-9381/31/9/095007)
- [10.1088/0264-9381/32/20/205004](https://doi.org/10.1088/0264-9381/32/20/205004)
- [10.1088/0264-9381/33/24/245018](https://doi.org/10.1088/0264-9381/33/24/245018)
- [10.1088/1361-6382/abc274](https://doi.org/10.1088/1361-6382/abc274)
- [10.1088/0264-9381/29/13/132001](https://doi.org/10.1088/0264-9381/29/13/132001)
- [10.1088/1361-6382/aa9540](https://doi.org/10.1088/1361-6382/aa9540)
- [10.1088/1361-6382/aab139](https://doi.org/10.1088/1361-6382/aab139)
- [10.1088/1361-6382/ab60b7](https://doi.org/10.1088/1361-6382/ab60b7)
- [10.1007/978-981-99-7681-2_77](https://doi.org/10.1007/978-981-99-7681-2_77)
- [10.1063/1.1699114](https://doi.org/10.1063/1.1699114)
- [10.1093/biomet/57.1.97](https://doi.org/10.1093/biomet/57.1.97)
- [10.1016/j.cpc.2018.06.008](https://doi.org/10.1016/j.cpc.2018.06.008)
- [10.1145/1498765.1498785](https://doi.org/10.1145/1498765.1498785)
- [10.1103/physrevlett.57.2607](https://doi.org/10.1103/physrevlett.57.2607)
- [10.1143/jpsj.65.1604](https://doi.org/10.1143/jpsj.65.1604)
- [10.1103/physrevd.67.024034](https://doi.org/10.1103/physrevd.67.024034)
- [10.1103/physrevlett.66.260](https://doi.org/10.1103/physrevlett.66.260)
- [10.1103/physrevlett.61.2635](https://doi.org/10.1103/physrevlett.61.2635)

## Disclosure

This preprint presents a CPU-only analytical and numerical study (13 pages, 4 figures, 3 tables, 29 references). During preparation of this work, the author used Grok Bot for literature retrieval, C/Python simulation implementation, verification scripting, and manuscript drafting, and used Gemini and Claude for independent pre-publication peer review; the author takes full responsibility for all content. All wall-clock benchmarks and parallel-tempering MCMC runs were executed strictly on CPU (8-core Intel Xeon, x86_64). Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Exact O(N^2) Incremental-Delta and Bitset Algorithms for the Benincasa-Dowker-Glaser Causal-Set Action and Parallel-Tempering MCMC Validation*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25717811](https://doi.org/10.5281/zenodo.25717811)

```bibtex
@misc{tseng2026b293,
  author       = {TSENG, I-WEI},
  title        = {Exact O(N^2) Incremental-Delta and Bitset Algorithms for the Benincasa-Dowker-Glaser Causal-Set Action and Parallel-Tempering MCMC Validation},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25717811},
  url          = {https://doi.org/10.5281/zenodo.25717811},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25717810. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
