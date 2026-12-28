# Multi-Round and Sequential Paradox-Free Classical Bounds for Indefinite Causal Order: Full Nomic Polytope, Arbitrary-Memory Hierarchy, and Finite-Sample Certification

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25717025.svg)](https://doi.org/10.5281/zenodo.25717025)

- **Series:** #302
- **ID:** `b290`
- **Zenodo record:** [https://zenodo.org/records/25717025](https://zenodo.org/records/25717025)
- **DOI:** [10.5281/zenodo.25717025](https://doi.org/10.5281/zenodo.25717025)
- **Concept DOI:** [10.5281/zenodo.25717024](https://doi.org/10.5281/zenodo.25717024)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-28
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (14 pages, A4, 251,743 bytes; MD5 `23ce986b207676602bf80eafa205dfab`)
- **Verification:** full tripartite (3,2,2) nomic polytope enumeration (152,128 deterministic vertices), symmetry-reduced 390-variable HiGHS LP certification of GYNIN facet weights to \(<10^{-12}\), 24 Crossref-verified DOIs, independent peer-review cross-checks with Gemini and Claude
- **Keywords:** indefinite causal order, antinomicity, nomic polytope, process matrices, causal inequalities, linear programming, sequential certification, memory loophole, Santha-Vazirani randomness, martingale p-values

## Summary

Within the process-matrix framework, this preprint extends device-independent antinomicity certification for indefinite causal order to multi-round sequential experiments with inter-round classical memory and imperfect input randomness. Enumerating all 46,720 deterministic correlations of the AF/BW process function under arbitrary local interventions yields the complete 152,128-vertex tripartite (3,2,2) nomic polytope. GYNIN is shown to define a 55-dimensional facet of both the 56-dimensional causal and full nomic polytopes, with exact causal and antinomy weights along depolarized BFW correlations. All results are analytical or CPU-based Python models; no laboratory measurement is claimed.

### Theorem 1 — Facet property and exact weights of GYNIN

The inequalities \(p_{\mathrm{gynin}}\le 1/2\) and \(p_{\mathrm{gynin}}\le 5/8\) define 55-dimensional facets of the 56-dimensional causal and nomic polytopes, saturated by 10,032 and 256 deterministic vertices respectively. Along depolarized BFW correlations of visibility \(v\),
\[
\alpha_{\mathrm{caus}}(p_v)=\max\bigl(0,(3v-1)/2\bigr),\qquad
\alpha_{\mathrm{nom}}(p_v)=\max(0,2v-1),
\]
with critical visibilities \(v_{\mathrm{caus}}=1/3\) and \(v_{\mathrm{nom}}=1/2\).

### Lemma 1 — No memory advantage under i.i.d. uniform inputs

If consecutive round inputs are independent and uniform, unbounded classical memory cannot raise the sequential GYNIN winning probability above the single-round causal bound \(1/2\) or nomic bound \(5/8\). The probability of winning every one of \(R\) rounds is at most \((1/2)^R\) (causal) or \((5/8)^R\) (nomic).

### Theorem 2 — Exact arbitrary-\(b\)-bit memory bounds under Markovian persistence

Under symmetric Markovian input persistence with flip probability \(\epsilon\in[0,1/2]\) and \(\delta=1-2\epsilon\), exhaustive optimization over arbitrary \(b\)-bit memory encodings yields
\[
B_{\mathrm{caus}}^{(b\ge 1)}=1-\epsilon,
\]
\[
B_{\mathrm{nom}}^{(1)}=\max\bigl(1-\epsilon,\,5/8+3(\delta+\delta^3)/16\bigr),
\]
\[
B_{\mathrm{nom}}^{(2)}=\max\bigl(1-\epsilon+\epsilon^2/2,\,1-3\epsilon/4-5\epsilon^2/8+3\epsilon^3/4\bigr),
\]
with shared switching point \(\epsilon_c=(9-\sqrt{33})/12\approx 0.2713\), and \(B_{\mathrm{nom}}^{(3)}=1-3\epsilon^2(1-\epsilon)\).

### Corollary 1 — Causal-beats-nomic memory loophole

Whenever \(\epsilon<3/8\), a fixed-time-order causal device with one memory bit exceeds the i.i.d. nomic bound \(5/8\). Santha–Vazirani adversarial randomness relaxes the bounds to \(B_{\mathrm{caus}}^{\mathrm{SV}}=1-3\epsilon^2+2\epsilon^3\) and \(B_{\mathrm{nom}}^{\mathrm{SV}}=1-2\epsilon^2+\epsilon^3\). Exact binomial martingale \(p\)-values are proved by coupling, and finite-sample certification and 95%-power round counts are tabulated.

## Abstract

Indefinite causal order challenges definite global causal order, yet causal inequalities cannot certify nonclassicality because classical process functions violate them without paradoxes. Within the process-matrix framework, Kunjwal and Oreshkov introduced antinomicity and the tripartite GYNIN witness separating causal (\(\le 1/2\)), nomic (\(\le 5/8\)), and quantum (\(=1\)) single-round correlations. Extending antinomicity to multi-round sequential experiments with inter-round memory and imperfect randomness remains an open operational problem. In this work, we enumerate the full tripartite (3, 2, 2) nomic polytope (152,128 deterministic vertices, including all 46,720 AF/BW correlations under arbitrary local interventions) alongside bipartite benchmarks and process-matrix verifications. Through symmetry-group averaging and affine-rank verification, we prove that GYNIN defines a facet of both the causal and full nomic polytopes and yields analytic weights \(\alpha_{\mathrm{caus}}(p_v)=\max(0,(3v-1)/2)\) and \(\alpha_{\mathrm{nom}}(p_v)=\max(0,2v-1)\) along depolarized BFW correlations. Standard conditional-probability induction confirms that unbounded classical memory cannot surpass \((1/2)^R\) (causal) or \((5/8)^R\) (nomic) under independent uniform inputs. Exhaustive optimization over arbitrary \(b\)-bit memory encodings under Markovian input persistence (\(\epsilon\in[0,1/2]\), \(\delta=1-2\epsilon\)) establishes the exact hierarchy \(B_{\mathrm{caus}}^{(b\ge 1)}=1-\epsilon\), \(B_{\mathrm{nom}}^{(1)}=\max(1-\epsilon,5/8+3(\delta+\delta^3)/16)\), \(B_{\mathrm{nom}}^{(2)}=\max(1-\epsilon+\epsilon^2/2,1-3\epsilon/4-5\epsilon^2/8+3\epsilon^3/4)\) with shared switching point \(\epsilon_c=(9-\sqrt{33})/12\approx 0.2713\), and \(B_{\mathrm{nom}}^{(3)}=1-3\epsilon^2(1-\epsilon)\). Notably, fixed-time-order causal devices with one memory bit exceed \(5/8\) whenever \(\epsilon<3/8\), while Santha–Vazirani adversarial randomness relaxes the nomic bound to \(1-2\epsilon^2+\epsilon^3\). Guided by these bounds, we prove exact binomial martingale \(p\)-values by coupling and compute finite-sample certification and 95%-power round counts.

## Related DOIs

- [10.1038/ncomms2076](https://doi.org/10.1038/ncomms2076)
- [10.1103/PhysRevA.88.022318](https://doi.org/10.1103/PhysRevA.88.022318)
- [10.1126/sciadv.1602589](https://doi.org/10.1126/sciadv.1602589)
- [10.1103/PhysRevLett.121.090503](https://doi.org/10.1103/PhysRevLett.121.090503)
- [10.1103/PhysRevLett.131.060803](https://doi.org/10.1103/PhysRevLett.131.060803)
- [10.1103/PhysRevA.90.042106](https://doi.org/10.1103/PhysRevA.90.042106)
- [10.1088/1367-2630/18/1/013036](https://doi.org/10.1088/1367-2630/18/1/013036)
- [10.22331/q-2026-12-22-2316](https://doi.org/10.22331/q-2026-12-22-2316)
- [10.1088/1367-2630/18/1/013008](https://doi.org/10.1088/1367-2630/18/1/013008)
- [10.1103/PhysRevA.94.032131](https://doi.org/10.1103/PhysRevA.94.032131)
- [10.1088/1367-2630/17/10/102001](https://doi.org/10.1088/1367-2630/17/10/102001)
- [10.1088/1367-2630/18/9/093020](https://doi.org/10.1088/1367-2630/18/9/093020)
- [10.22331/q-2019-12-02-206](https://doi.org/10.22331/q-2019-12-02-206)
- [10.1038/s41467-020-20456-x](https://doi.org/10.1038/s41467-020-20456-x)
- [10.1103/PRXQuantum.2.030335](https://doi.org/10.1103/PRXQuantum.2.030335)
- [10.1103/PhysRevLett.127.110402](https://doi.org/10.1103/PhysRevLett.127.110402)
- [10.22331/q-2019-08-19-176](https://doi.org/10.22331/q-2019-08-19-176)
- [10.1103/PhysRevA.108.012428](https://doi.org/10.1103/PhysRevA.108.012428)
- [10.1103/PhysRevLett.104.230404](https://doi.org/10.1103/PhysRevLett.104.230404)
- [10.1103/RevModPhys.86.419](https://doi.org/10.1103/RevModPhys.86.419)
- [10.1214/14-STS490](https://doi.org/10.1214/14-STS490)
- [10.1038/npjqi.2016.26](https://doi.org/10.1038/npjqi.2016.26)
- [10.1103/PhysRevA.84.062118](https://doi.org/10.1103/PhysRevA.84.062118)
- [10.1080/01621459.1963.10500830](https://doi.org/10.1080/01621459.1963.10500830)

## Disclosure

This preprint presents a CPU-only analytical and numerical study (14 pages, 4 figures, 3 tables, 25 references); no experiment, fabrication, or physical measurement is claimed. Drafting, verification, and independent peer-review cross-checks were assisted by Grok Bot, Gemini, and Claude, and the author takes full responsibility for the content. All vertex enumerations, rank computations, linear programs, process-matrix checks, and martingale calculations were executed solely on CPU using Python 3, NumPy, SciPy (HiGHS LP solver), and Matplotlib. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Multi-Round and Sequential Paradox-Free Classical Bounds for Indefinite Causal Order: Full Nomic Polytope, Arbitrary-Memory Hierarchy, and Finite-Sample Certification*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25717025](https://doi.org/10.5281/zenodo.25717025)

```bibtex
@misc{tseng2026b290,
  author       = {TSENG, I-WEI},
  title        = {Multi-Round and Sequential Paradox-Free Classical Bounds for Indefinite Causal Order: Full Nomic Polytope, Arbitrary-Memory Hierarchy, and Finite-Sample Certification},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25717025},
  url          = {https://doi.org/10.5281/zenodo.25717025},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25717024. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
