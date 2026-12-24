# Analytical Fixed-Pumping-Power Joint Optimum of Manifold Division Count and Channel Width for Manifold Microchannel Cold Plates with Graetz Effectiveness

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25589398.svg)](https://doi.org/10.5281/zenodo.25589398)

- **Zenodo record:** [https://zenodo.org/records/25589398](https://zenodo.org/records/25589398)
- **DOI:** [10.5281/zenodo.25589398](https://doi.org/10.5281/zenodo.25589398)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (223,519 bytes; MD5 `f658f0b2569efcbc19acaae0d027841f`)

## Summary

Within an idealized laminar model that combines parallel-plate Graetz effectiveness, rectangular-duct manifold resistance, and a fixed pumping power, this preprint derives the joint optimality conditions for the manifold division count \(M\) and the channel width \(b\) of a manifold microchannel cold plate. All results are analytical or CPU-based Python models; no cold-plate fabrication, flow-loop measurement, or hardware validation is claimed.

### Theorem 1 — Hydraulic-coincidence theorem \(M^* = M_{\mathrm{hyd}}(b^*)\)

Under uniform flow splitting, the Graetz coordinate of a microchannel segment depends on \((M,b)\) only through \(R_{\mathrm{hyd}}(M,b)/b^2\). At every fixed channel width, inlet-based thermal resistance is therefore a strictly increasing function of the total hydraulic resistance, so the thermal optimum in \(M\) coincides with the purely hydraulic minimizer \(M_{\mathrm{hyd}}(b)\). At an interior joint optimum this gives \(M^* = M_{\mathrm{hyd}}(b^*)\). For a prescribed width, the optimal division count is independent of coolant conductivity, heat capacity, and the Graetz effectiveness itself; \(M^*\) depends on thermal properties only through the optimal width \(b^*\).

### Theorem 2 — Graetz-elasticity stationarity condition \(\phi(\zeta^*) = s^*/(s^*+2)\)

Along the hydraulic ridge \(M = M_{\mathrm{hyd}}(b)\), the envelope condition yields the implicit width stationarity relation
\[
\phi(\zeta^*) = \frac{s^*}{s^*+2},
\]
where \(\phi(\zeta) = \zeta\varepsilon'(\zeta)/\varepsilon(\zeta)\) is the elasticity of the Graetz effectiveness and \(s^*\) is the microchannel share of the total hydraulic resistance at the optimum.

### Theorem 3 — Universal bound \(\zeta^* > \zeta_{1/3} = 0.916668\) and \(P^{-2/5}\) scaling

Because \(s^* < 1\), the stationarity share satisfies \(s^*/(s^*+2) < 1/3\). The elasticity \(\phi(\zeta)\) decreases from its entrance value \(2/3\) toward zero and equals \(1/3\) at \(\zeta_{1/3} = 0.916668\), so every interior joint optimum obeys the universal bound \(\zeta^* > \zeta_{1/3}\). When the manifold resistance scales as \(R_{\mathrm{man}} \sim A M^2\) at large \(M\), the optimized design approaches \(s^* \to 1/2\), \(b^* \sim P^{-1/5}\), \(M^* \sim P^{1/10}\), and the thermal-resistance scaling \(R_{\mathrm{th}}^* \sim P^{-2/5}\). That exponent is weaker than the \(P^{-1/2}\) law of a fixed, thermally developed geometry.

For an illustrative \(20\,\mathrm{mm} \times 20\,\mathrm{mm}\) water-cooled footprint at \(0.1\,\mathrm{W}\), solving the stationarity system gives \(M^* = 13.98\), \(b^* = 42.18\,\mu\mathrm{m}\), \(\zeta^* = 1.763\), and \(R_{\mathrm{th}}^* = 0.02226\,\mathrm{K/W}\), in agreement with direct Nelder–Mead minimization.

## Citation

TSENG, I-WEI. *Analytical Fixed-Pumping-Power Joint Optimum of Manifold Division Count and Channel Width for Manifold Microchannel Cold Plates with Graetz Effectiveness*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25589398](https://doi.org/10.5281/zenodo.25589398)
