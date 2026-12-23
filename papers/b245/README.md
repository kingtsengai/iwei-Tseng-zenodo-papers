# Analytical Lossy Quantum-Noise, Pump-Depletion Compression, Reflection-Stability, and Multiplexed Qubit-Readout Capacity Bounds for Traveling-Wave Parametric Amplifiers

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25581267.svg)](https://doi.org/10.5281/zenodo.25581267)

- **Zenodo record:** [https://zenodo.org/records/25581267](https://zenodo.org/records/25581267)
- **DOI:** [10.5281/zenodo.25581267](https://doi.org/10.5281/zenodo.25581267)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (277,996 bytes; MD5 `0b121bdf935ef5a875631c3518ecbcfd`)

## Summary

Within an idealized coupled-mode and dissipative Heisenberg–Langevin framework, this preprint derives five analytical theorems for superconducting Josephson and kinetic-inductance traveling-wave parametric amplifiers (TWPAs). The bounds cover lossy gain ceilings, dispersion-engineered bandwidth, nonlinear compression, bidirectional reflection stability, and multiplexed superconducting-qubit readout capacity. All results are analytical or CPU-based continuous-wave models; no device fabrication or dilution-refrigerator measurement is claimed.

### Theorem 1 — Lossy gain ceiling, optimal length, and quantum-noise floor

For a phase-matched TWPA with distributed signal and idler attenuation, exponential net amplification with a uniform pump requires \(g_0 > g_{\mathrm{th}} = \sqrt{\alpha_s \alpha_i}\). With a spatially decaying pump \(g(z) = g_0 e^{-\kappa_p z}\) and symmetric loss \(\alpha\), the signal power gain is \(G(L) = e^{-2\alpha L}\cosh^2\Phi(L)\). When \(\kappa_p > 0\) and \(g_0 > \alpha\), gain reaches a unique finite maximum at an implicit optimal length \(L^*_{\mathrm{opt}}\) and is bounded by a closed-form ceiling \(G_{\mathrm{ceil}}\).

For a non-decaying pump (\(\kappa_p = 0\), \(g_0 > \alpha\)), the input-referred added noise converges as \(L \to \infty\) to
\[
n_{\mathrm{add},\infty} = \frac{g_0 + \alpha}{2(g_0 - \alpha)}
\]
photons. That symmetric-loss, long-amplifier floor is the result previously obtained by **Houde, Govia & Clerk, Phys. Rev. Applied 12, 034054, 2019, Eq. 47**. Theorem 1 credits that baseline and extends it to an attenuating pump (\(\kappa_p > 0\)), a finite optimal length, and asymmetric signal and idler loss.

### Theorem 2 — Phase-mismatch scaling and flat-top bandwidth enhancement

In the high-gain limit, the 3-dB phase-mismatch tolerance scales as \(\Delta k_{3\mathrm{dB}}/g \approx \sqrt{2(\ln 2)/(gL)}\). Within the idealized continuous-wave model, optimal flat-top detuning expands quadratic-dispersion bandwidth by exactly \(\sqrt{2}\), and Chebyshev-compensated quartic dispersion expands bandwidth by \(2^{3/4}\) (68.18%).

### Theorem 3 — Manley–Rowe pump-depletion compression bounds

Three-wave mixing admits an exact Jacobi-elliptic large-signal gain. In the idealized high-gain limit, the 1-dB compression products are \(C_{3\mathrm{WM},\infty} = 4(10^{1/20}-1) = 0.4881\) and \(C_{4\mathrm{WM,pure},\infty} = (10^{1/10}-1)/2 = 0.1295\). Pure pump depletion therefore imposes a 5.76 dB penalty on 4WM relative to 3WM, widening to 5.91 dB when Kerr self- and cross-phase modulation are included.

### Theorem 4 — Fabry–Pérot ripple and reflection stability

Port reflections on a finite-length TWPA produce a closed-form peak-to-peak gain ripple \(\Delta G_{\mathrm{ripple,dB}} = 20\log_{10}[(1+\rho)/(1-\rho)]\). Unconditional self-oscillation stability requires \(G_{0,\mathrm{dB}} < 2\,\mathrm{RL}_{\mathrm{dB}} + A_{\mathrm{dB}} - 20\log_{10}\cosh(\Phi_b)\). Holding ripple within 1.0 dB at 20 dB gain and 1.0 dB line loss requires 21.90 dB return loss (VSWR \(\le 1.175\)).

### Theorem 5 — Multiplexed qubit-readout capacity

The maximum multiplexed qubit count is the tighter of the bandwidth packing limit and the compression budget. A closed-form crossover pump power \(P_p^*\) separates compression-limited from bandwidth-limited operation. In the representative case study, a 4WM Josephson TWPA at \(-75\,\mathrm{dBm}\) is compression-limited to 16 qubits (\(P_p^* = -69.39\,\mathrm{dBm}\)), while a 3WM kinetic-inductance TWPA at \(-35\,\mathrm{dBm}\) reaches its 60-qubit bandwidth ceiling. Multi-tone intermodulation can reduce usable capacity below this single-tone 1-dB estimate.

## Citation

TSENG, I-WEI. *Analytical Lossy Quantum-Noise, Pump-Depletion Compression, Reflection-Stability, and Multiplexed Qubit-Readout Capacity Bounds for Traveling-Wave Parametric Amplifiers*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25581267](https://doi.org/10.5281/zenodo.25581267)
