# Temporal Standing Waves and Momentum Gaps: Boundary-Condition Dependence in Switched Transmission Lines

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25848121.svg)](https://doi.org/10.5281/zenodo.25848121)

- **Series:** #307
- **ID:** `b295`
- **Zenodo record:** [https://zenodo.org/records/25848121](https://zenodo.org/records/25848121)
- **DOI:** [10.5281/zenodo.25848121](https://doi.org/10.5281/zenodo.25848121) (v2)
- **Previous version (v1):** [10.5281/zenodo.25719590](https://doi.org/10.5281/zenodo.25719590) ([record](https://zenodo.org/records/25719590))
- **Concept DOI:** [10.5281/zenodo.25719589](https://doi.org/10.5281/zenodo.25719589)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2027-01-01
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (18 pages, Letter, 567,227 bytes; MD5 `06c36c8d4ce04a8232fe3ede9c1aa99c`)
- **Verification:** FDTD check of the single-interface standing-wave coefficients to \(0.6\%\); constant-storage-matrix theorem for passive switched networks; finite-\(N\) Kreiss bound \(K_W=1\)
- **Keywords:** time reflection, temporal standing waves, photonic time crystals, momentum gaps, Floquet theory, switched transmission lines, temporal impedance mismatch, wave propagation, electromagnetics, energy stability

## Summary

This v2 preprint analyzes how temporal boundary conditions control the wave response of a switched transmission line. Time-refracted and time-reflected waves form a temporal standing wave, and a constant-storage-matrix theorem shows that passive switching networks of fixed reactive elements are strictly energy-contractive. Continuum photonic time crystals can still exhibit momentum-gap gain and gap-edge secular growth. All analytical and numerical work was executed on CPU-only hardware; no new experiment was performed.

### Temporal standing-wave contrast

A single time interface produces a temporal standing wave with contrast \(r=|Z_2-Z_1|/(Z_2+Z_1)\) and visibility \(V=2r/(1+r^2)\). A one-dimensional FDTD solution verifies these coefficients to \(0.6\%\).

### Temporal slabs: continuum versus switched-capacitor

For \(Z_2/Z_1=1/2\), charge-conserving continuum conditions maximize reflection at quarter-wave thickness, where \(|T_b|=0.75\). Switched-capacitor conditions shift the maximum to zero and half-wave thickness, where \(|T_b|=0.375\), with output energy never exceeding input.

### Constant-storage-matrix theorem and finite-\(N\) bound

Any passive switching network of fixed reactive elements is strictly energy-contractive (\(\rho\le 1\)). Passive switched networks have unit energy-norm Kreiss constant \(K_W=1\), whereas continuum crystals exhibit linear secular growth at gap edges.

## Abstract

When a homogeneous medium changes in time, the wave response depends not only on the magnitude of the change but also on the temporal boundary conditions that realize it. We analyze this dependence in a switched transmission line. After a single time interface, time-refracted and time-reflected waves form a temporal standing wave with contrast \(r = |Z_2 - Z_1|/(Z_2 + Z_1)\) and visibility \(V = 2r/(1 + r^2)\), verified by finite-difference time-domain (FDTD) simulation to \(0.6\%\). For a temporal slab (\(Z_2/Z_1 = 1/2\)), charge-conserving continuum conditions maximize reflection at quarter-wave thickness (\(|T_b| = 0.75\)), whereas switched-capacitor conditions shift the maximum to zero and half-wave thickness (\(|T_b| = 0.375\)) with output energy never exceeding input. Under periodic switching, we prove a constant-storage-matrix theorem showing that any passive switching network of fixed reactive elements—discharged, memory-retaining (floating), parasitic, or finite-rise-time—is strictly energy-contractive (\(\rho \le 1\)), whereas parametric gain requires a non-stationary storage matrix. We further prove a finite-\(N\) transient bound: passive switched networks have unit energy-norm Kreiss constant (\(K_W = 1\)) and forbid unit-circle exceptional points, whereas continuum crystals exhibit linear secular growth at gap edges (\(21.9\times\) amplitude at \(n = 20\)) and transient overshoot even above critical loss. Finally, we map a 2D parasitic crossover phase diagram, derive a closed-form capacitance-only reflectionless temporal absorber trade-off (\(75\%\)–\(83\%\) absorption, \(34\%\)–\(40\%\) bandwidth), and quantitatively match published switched-capacitor measurements against varactor-pumped gain experiments.

## Related DOIs

- [10.1109/TMTT.1958.1124533](https://doi.org/10.1109/TMTT.1958.1124533)
- [10.1109/TAP.1971.1139931](https://doi.org/10.1109/TAP.1971.1139931)
- [10.1238/Physica.Regular.065a00160](https://doi.org/10.1238/Physica.Regular.065a00160)
- [10.1364/OL.39.000574](https://doi.org/10.1364/OL.39.000574)
- [10.1117/1.AP.4.1.014002](https://doi.org/10.1117/1.AP.4.1.014002)
- [10.1364/AOP.525163](https://doi.org/10.1364/AOP.525163)
- [10.1038/nphys3810](https://doi.org/10.1038/nphys3810)
- [10.1140/epjst/e2016-60258-8](https://doi.org/10.1140/epjst/e2016-60258-8)
- [10.1103/PhysRevLett.133.077201](https://doi.org/10.1103/PhysRevLett.133.077201)
- [10.1515/nanoph-2019-0305](https://doi.org/10.1515/nanoph-2019-0305)
- [10.1364/OPTICA.381175](https://doi.org/10.1364/OPTICA.381175)
- [10.1038/s41377-020-00360-1](https://doi.org/10.1038/s41377-020-00360-1)
- [10.1364/OE.472761](https://doi.org/10.1364/OE.472761)
- [10.1364/OE.20.005586](https://doi.org/10.1364/OE.20.005586)
- [10.1364/OPTICA.5.001390](https://doi.org/10.1364/OPTICA.5.001390)
- [10.1103/PhysRevA.98.053852](https://doi.org/10.1103/PhysRevA.98.053852)
- [10.1109/TAP.2018.2858200](https://doi.org/10.1109/TAP.2018.2858200)
- [10.1109/TAP.2020.2996822](https://doi.org/10.1109/TAP.2020.2996822)
- [10.1126/science.abo3324](https://doi.org/10.1126/science.abo3324)
- [10.1038/s41566-024-01563-3](https://doi.org/10.1038/s41566-024-01563-3)
- [10.1364/OME.471672](https://doi.org/10.1364/OME.471672)
- [10.1364/OE.476961](https://doi.org/10.1364/OE.476961)
- [10.1364/PRJ.427368](https://doi.org/10.1364/PRJ.427368)
- [10.1103/PhysRevLett.130.203803](https://doi.org/10.1103/PhysRevLett.130.203803)
- [10.1038/s41567-023-01975-y](https://doi.org/10.1038/s41567-023-01975-y)
- [10.1038/s41567-023-02165-6](https://doi.org/10.1038/s41567-023-02165-6)
- [10.1088/1367-2630/ac1896](https://doi.org/10.1088/1367-2630/ac1896)
- [10.1038/s41377-025-01947-2](https://doi.org/10.1038/s41377-025-01947-2)
- [10.1063/5.0146235](https://doi.org/10.1063/5.0146235)
- [10.1063/5.0187485](https://doi.org/10.1063/5.0187485)
- [10.1103/PhysRevApplied.19.054044](https://doi.org/10.1103/PhysRevApplied.19.054044)

## Disclosure

This v2 preprint presents a CPU-only analytical and numerical study (18 pages, 8 figures, 7 tables, 40 references); no new experiment was performed. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Temporal Standing Waves and Momentum Gaps: Boundary-Condition Dependence in Switched Transmission Lines*. Zenodo, 2027. [https://doi.org/10.5281/zenodo.25848121](https://doi.org/10.5281/zenodo.25848121)

```bibtex
@misc{tseng2027b295,
  author       = {TSENG, I-WEI},
  title        = {Temporal Standing Waves and Momentum Gaps: Boundary-Condition Dependence in Switched Transmission Lines},
  year         = {2027},
  month        = {1},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25848121},
  url          = {https://doi.org/10.5281/zenodo.25848121},
  note         = {Preprint v2. Previous version (v1): 10.5281/zenodo.25719590. Concept DOI: 10.5281/zenodo.25719589. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
