# Time Substrate versus Time Trajectory: Operational Decoupling, Thermodynamic Clock Bounds, and Experimental Discrimination Witnesses

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25718254.svg)](https://doi.org/10.5281/zenodo.25718254)

- **Series:** #306
- **ID:** `b294`
- **Zenodo record:** [https://zenodo.org/records/25718254](https://zenodo.org/records/25718254)
- **DOI:** [10.5281/zenodo.25718254](https://doi.org/10.5281/zenodo.25718254)
- **Concept DOI:** [10.5281/zenodo.25718253](https://doi.org/10.5281/zenodo.25718253)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-28
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 291,695 bytes; MD5 `52cec71d99cf02993f97f8b3a4fb69e4`)
- **Verification:** Barato–Seifert TUR confirmed to machine precision (\(4.44\times 10^{-15}\)) across 54 clock-dimension and affinity regimes, exact two-sided Fisher shot counts, 24 Crossref-verified DOIs, independent pre-publication review with Gemini
- **Keywords:** quantum clocks, time substrate, time trajectory, relational time, Page-Wootters mechanism, shape dynamics, quantum Zeno effect, Bures metric, quantum Fisher information, thermodynamic uncertainty relation

## Summary

This v2 preprint separates the Time Substrate—an external evolution parameter or discrete causal step index—from the Time Trajectory, defined as the accumulated geometric deformation along a physical path in classical shape space or quantum state space. Evaluating the quantum Time Trajectory via Fubini–Study and Bures arc lengths inside a timeless Page–Wootters clock–system framework yields three experimentally testable signatures of substrate–trajectory decoupling. All simulations were executed on CPU-only hardware; no laboratory measurement is claimed.

### Definitions and decoupling witness

The Time Substrate advances identically across subsystems. The classical Time Trajectory is shape-space arc length; the quantum Time Trajectory is accumulated Bures path length, reducing to Fubini–Study arc length for closed pure states. The dimensionless witness \(W_{\mathrm{dec}}(T)=1-\tau_{\mathrm{Bures}}(T)/\tau_{\mathrm{FS}}^{(0)}(T)\) vanishes under strict locking and equals 1 when physical deformation freezes while the substrate continues.

### Proposition 1 — \(-1/2\) Zeno decoupling scaling

Under \(N\) equally spaced projective Zeno measurements of a driven two-level system, the Bures deformation obeys \(D_B(N)=\tau_{\mathrm{FS}}^{(0)}/\sqrt{N}+O(N^{-3/2})\). Continuous dephasing produces the same \(-1/2\) scaling. The Bures deformation ratio falls to \(0.0625\) at \(N=256\) and \(0.0803\) at \(\gamma/\Omega=50\), and reaches exact zero in a decoherence-free subspace.

### Clock QFI, TUR, and experimental forecasts

The Page–Wootters Quantum Fisher Information of a uniform \(d_C\)-dimensional clock is \(F_Q=(d_C^2-1)\omega_C^2/3\). Steady-state matrix-perturbation calculations confirm the Barato–Seifert TUR \(Q_{\mathrm{TUR}}=\Sigma_{\mathrm{tick}}/N\ge 2\) to machine precision, with classical accuracy bounded by \(N\le d_C\). A coherent Salecker–Wigner–Peres clock achieves \(N_{\mathrm{coh}}=1794.17\) (\(28.03\,d_C\)) at \(d_C=64\). The decoupling witness exceeds \(0.75\) at \(N=16\). An exact two-sided Fisher test at \(\alpha=5.73\times 10^{-7}\) with 90% power requires 42, 46, and 44 binary shots on trapped-ion \(^{43}\mathrm{Ca}^{+}\), superconducting transmon, and \(^{87}\mathrm{Sr}\) optical-lattice clock platforms.

## Abstract

In foundational physics, the debate over whether time is an active causal ordering or a passive record of configurational change often conflates two operationally distinct quantities. We formalize this distinction by separating the Time Substrate—an external evolution parameter or discrete causal step index—from the Time Trajectory, defined as the accumulated geometric deformation along a physical path in classical shape space or quantum state space. Evaluating the quantum Time Trajectory via the Fubini–Study and Bures arc lengths inside a timeless Page–Wootters clock–system framework yields three quantitative, experimentally testable signatures of substrate–trajectory decoupling. In the quantum Zeno regime, both discrete projective monitoring (\(N\) steps) and continuous dephasing (rate \(\gamma\)) suppress the Time Trajectory according to the \(-1/2\) scaling exponent of this two-level model while the Time Substrate advances unabated, reducing the Bures deformation ratio to \(0.0625\) at \(N=256\) and \(0.0803\) at \(\gamma/\Omega=50\) and reaching exact zero in a decoherence-free subspace. To quantify the operational cost of locking a finite-dimensional Time Trajectory to a Time Substrate, we compute the Page–Wootters Quantum Fisher Information \(F_Q=(d_C^2-1)\omega_C^2/3\) and interaction-induced conditional-state back-action alongside exact cumulants of an autonomous unicyclic Markov ring clock. Steady-state matrix-perturbation calculations across 54 clock-dimension and affinity regimes confirm the Barato–Seifert Thermodynamic Uncertainty Relation \(Q_{\mathrm{TUR}}=\Sigma_{\mathrm{tick}}/N\ge 2\) to machine precision (\(4.44\times 10^{-15}\)), with classical accuracy bounded by \(N\le d_C\). Exploiting coherent Gaussian wavepackets in a linear-dispersion Salecker–Wigner–Peres clock surpasses this classical bound across all tested dimensions, achieving \(N_{\mathrm{coh}}=1794.17\) (\(28.03\,d_C\)) at \(d_C=64\). Numerical feasibility analysis using published hardware benchmarks shows that our decoupling witness \(W_{\mathrm{dec}}\) exceeds \(0.75\) at \(N=16\); an exact two-sided Fisher test at the two-sided \(5\sigma\) level \(\alpha=5.73\times 10^{-7}\) with 90% power requires 42–46 binary shots in total, compared with 10–12 shots from the Gaussian signal-to-noise estimate, on trapped-ion \(^{43}\mathrm{Ca}^{+}\), superconducting transmon, and \(^{87}\mathrm{Sr}\) optical-lattice clock platforms. Grounded in these exact bounds and witnesses, the substrate–trajectory decomposition reframes the active-versus-passive controversy as a measurable physical relation governed by Zeno suppression, quantum Fisher geometry, and thermodynamic dissipation.

## Related DOIs

- [10.1103/physrevlett.59.521](https://doi.org/10.1103/physrevlett.59.521)
- [10.1098/rspa.1982.0102](https://doi.org/10.1098/rspa.1982.0102)
- [10.1112/blms/16.2.81](https://doi.org/10.1112/blms/16.2.81)
- [10.1088/0264-9381/28/4/045005](https://doi.org/10.1088/0264-9381/28/4/045005)
- [10.1088/0264-9381/11/12/007](https://doi.org/10.1088/0264-9381/11/12/007)
- [10.1007/bf02302261](https://doi.org/10.1007/bf02302261)
- [10.1103/physrevd.27.2885](https://doi.org/10.1103/physrevd.27.2885)
- [10.1103/physrevd.92.045033](https://doi.org/10.1103/physrevd.92.045033)
- [10.22331/q-2019-07-08-160](https://doi.org/10.22331/q-2019-07-08-160)
- [10.22331/q-2020-10-29-354](https://doi.org/10.22331/q-2020-10-29-354)
- [10.1103/physreva.89.052122](https://doi.org/10.1103/physreva.89.052122)
- [10.1090/s0002-9947-1969-0236719-2](https://doi.org/10.1090/s0002-9947-1969-0236719-2)
- [10.1103/physrevlett.65.1697](https://doi.org/10.1103/physrevlett.65.1697)
- [10.1103/physrevlett.72.3439](https://doi.org/10.1103/physrevlett.72.3439)
- [10.1007/978-3-642-74626-0_8](https://doi.org/10.1007/978-3-642-74626-0_8)
- [10.1063/1.523304](https://doi.org/10.1063/1.523304)
- [10.1103/physreva.41.2295](https://doi.org/10.1103/physreva.41.2295)
- [10.1103/physrevlett.114.158101](https://doi.org/10.1103/physrevlett.114.158101)
- [10.1103/physrevx.7.031022](https://doi.org/10.1103/physrevx.7.031022)
- [10.1080/00107514.2020.1837471](https://doi.org/10.1080/00107514.2020.1837471)
- [10.1103/physrevlett.131.220201](https://doi.org/10.1103/physrevlett.131.220201)
- [10.1103/physrevlett.117.060504](https://doi.org/10.1103/physrevlett.117.060504)
- [10.1038/s41467-021-22030-5](https://doi.org/10.1038/s41467-021-22030-5)
- [10.1038/s41586-021-04349-7](https://doi.org/10.1038/s41586-021-04349-7)

## Disclosure

This preprint presents a CPU-only analytical and numerical study (10 pages, 4 figures, 5 tables, 25 references); no experiment, fabrication, or physical measurement is claimed. All numerical simulations, exact Fisher shot-count calculations, matrix-perturbation cumulant checks, and figure generations were executed deterministically (seed 20261228) on CPU-only hardware. In preparing this v2 manuscript, the author used Grok Bot for literature verification, simulation scripting, and LaTeX drafting, and used Gemini for an independent pre-publication review, with the author taking full responsibility for all content. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Time Substrate versus Time Trajectory: Operational Decoupling, Thermodynamic Clock Bounds, and Experimental Discrimination Witnesses*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25718254](https://doi.org/10.5281/zenodo.25718254)

```bibtex
@misc{tseng2026b294,
  author       = {TSENG, I-WEI},
  title        = {Time Substrate versus Time Trajectory: Operational Decoupling, Thermodynamic Clock Bounds, and Experimental Discrimination Witnesses},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25718254},
  url          = {https://doi.org/10.5281/zenodo.25718254},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25718253. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
