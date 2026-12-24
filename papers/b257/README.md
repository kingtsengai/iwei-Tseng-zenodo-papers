# Analytical Nozzle-Diameter Optimum of a Constant-Head Pipeline for Maximum Jet Thrust with Laminar, Quadratic, and Reynolds-Dependent Pipe Losses

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25612253.svg)](https://doi.org/10.5281/zenodo.25612253)

- **Series:** #269
- **ID:** `b257`
- **Zenodo record:** [https://zenodo.org/records/25612253](https://zenodo.org/records/25612253)
- **DOI:** [10.5281/zenodo.25612253](https://doi.org/10.5281/zenodo.25612253)
- **Concept DOI:** [10.5281/zenodo.25612252](https://doi.org/10.5281/zenodo.25612252)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (230,783 bytes; MD5 `eeb4db6e6f38e0fd329ac3f08b470334`)
- **Keywords:** nozzle diameter, jet thrust, jet reaction, pipe flow, laminar pipe loss, Hagen-Poiseuille flow, power transmission by pipeline, Colebrook friction factor, closed-form optimum, analytical optimization

## Summary

Within an idealized model of steady incompressible flow through a pipe of diameter \(D\) and length \(L\) fed by a constant head \(H\) and ending in a nozzle of diameter \(d\), this preprint writes the jet thrust as a function of the nozzle-to-pipe area ratio \(u = (d/D)^2\) and derives the nozzle diameter that maximizes that thrust. The pipe head loss may contain a linear laminar part and a quadratic turbulent or minor-loss part, and the friction factor may depend on the Reynolds number. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Theorem 1 — Stationarity for a general pipe loss \(\alpha v = (n-1)\,g\,u\,h_p'(uv)\)

Let \(h_p\) be continuously differentiable and strictly increasing, and let \(v(u)\) be defined implicitly by the head balance \(H = \alpha v^2/(2g) + h_p(uv)\). For \(n > 1\), a stationary point of \(uv^n\) with \(u > 0\) and \(d \le D\) satisfies
\[
\alpha v = (n-1)\,g\,u\,h_p'(uv),
\]
or equivalently \(h_n = \tfrac{n-1}{2}\,V h_p'(V)\) with \(V = uv\) and \(h_n = \alpha v^2/(2g)\). The jet thrust corresponds to \(n = 2\) and the jet power to \(n = 3\).

### Corollary 2 — Mixed head rules \(2h_n = h_{\mathrm{lam}} + 2h_{\mathrm{quad}}\)

For constant coefficients \(h_p(V) = mV + \beta V^2/(2g)\), a stationary point of \(uv^n\) satisfies
\[
h_n = \frac{n-1}{2}\bigl(h_{\mathrm{lam}} + 2h_{\mathrm{quad}}\bigr).
\]
For the thrust, \(2h_n = h_{\mathrm{lam}} + 2h_{\mathrm{quad}}\); for the jet power, \(h_n = h_{\mathrm{lam}} + 2h_{\mathrm{quad}}\). Purely quadratic losses recover the classical rules that the pipe loss is half of the total head at maximum jet reaction and one third of the total head at maximum jet power. Purely laminar losses give a nozzle head of one third of the total head at maximum thrust and one half at maximum power.

### Proposition 3 — Closed forms in \(t = u^2\beta/\alpha\) and \(\Lambda = m\sqrt{g/(2H\beta)}\)

For constant coefficients and \(\beta > 0\), the thrust and power optima are
\[
t_T = \frac{3\Lambda^2 + 2 - \Lambda\sqrt{9\Lambda^2 + 8}}{2(\Lambda^2 + 1)},\qquad
t_P = \frac{2\Lambda^2 + 1 - \Lambda\sqrt{4\Lambda^2 + 3}}{2(\Lambda^2 + 1)}.
\]
As \(\Lambda \to 0\), \(t_T \to 1\) and \(t_P \to 1/2\). As \(\Lambda \to \infty\), \(\Lambda^2 t_T \to 1/3\) and \(\Lambda^2 t_P \to 1/8\). The ratio of the optimal diameters is \(d_T/d_P = (t_T/t_P)^{1/4}\), which increases from \(2^{1/4} \approx 1.1892\) at \(\Lambda = 0\) to \((8/3)^{1/4} \approx 1.2779\) as \(\Lambda \to \infty\).

### Corollary 4 — Reynolds-dependent friction factor

If \(h_p(V) = mV + \beta(V)V^2/(2g)\) and \(e_q = \mathrm{d}\ln\beta/\mathrm{d}\ln V\), then at a stationary point of \(uv^n\)
\[
h_n = \frac{n-1}{2}\bigl[h_{\mathrm{lam}} + (2 + e_q)h_{\mathrm{quad}}\bigr].
\]
For the thrust, \(h_n = \tfrac12 h_{\mathrm{lam}} + (1 + \tfrac12 e_q)h_{\mathrm{quad}}\).

Numerical checks with constant coefficients, a laminar oil line and a turbulent water line whose friction factor follows the Colebrook equation agree with the closed forms and with direct numerical maximization. For an illustrative turbulent water line with \(D = 50\,\mathrm{mm}\), \(L = 100\,\mathrm{m}\), \(H = 30\,\mathrm{m}\) and Colebrook friction, the thrust optimum is \(d_T = 19.91\,\mathrm{mm}\) and the power optimum is \(d_P = 16.69\,\mathrm{mm}\), with maximum thrust \(84.19\,\mathrm{N}\). An illustrative laminar oil line with \(D = 10\,\mathrm{mm}\), \(L = 5\,\mathrm{m}\) and \(H = 2\,\mathrm{m}\) gives \(d_T = 1.542\,\mathrm{mm}\) and \(d_P = 1.207\,\mathrm{mm}\).

## Abstract

In a pipeline that discharges through a nozzle under a constant head, the nozzle diameter that maximizes the jet thrust, that is, the jet reaction, is generally different from the nozzle diameter that maximizes the jet power. Within an idealized model of steady incompressible flow, with a nozzle velocity coefficient and a pipe head loss that may contain a linear laminar part and a quadratic turbulent or minor-loss part, this work writes the jet thrust as a function of the nozzle-to-pipe area ratio and derives its stationarity condition from the head balance. Evaluating that condition for purely quadratic pipe losses recovers the classical result that the pipe loss equals half of the total head at maximum jet reaction, and shows that the corresponding nozzle is larger than the nozzle that maximizes the jet power, for which the pipe loss is one third of the total head. Including a linear laminar loss together with a quadratic loss leads to the mixed stationarity condition $2h_n=h_{\mathrm{lam}}+2h_{\mathrm{quad}}$, and the optimum follows in closed form from a quadratic equation in the variable $t=u^{2}\beta/\alpha$, where $u=(d/D)^{2}$. The closed form reduces to the classical quadratic-loss optimum when the laminar contribution vanishes and to a laminar-limit optimum at which the nozzle head is one third of the total head. Solving the same problem for the jet power gives the companion condition $h_n=h_{\mathrm{lam}}+2h_{\mathrm{quad}}$, so the thrust-optimal nozzle remains larger than the power-optimal nozzle, with a diameter ratio that increases from $2^{1/4}$ for quadratic losses to $(8/3)^{1/4}$ for laminar losses. Extending the stationarity analysis to a general increasing pipe-loss function and to objectives proportional to $uv^{n}$ gives $\alpha v=(n-1)g\,u\,h_p'(uv)$, which for a Reynolds-number-dependent friction factor involves the logarithmic slope of the effective loss coefficient. Numerical checks with constant coefficients, a laminar oil line and a turbulent water line whose friction factor follows the Colebrook equation agree with the closed forms and with direct numerical maximization. Given the idealizations of steady incompressible flow, a constant supply head, fully developed pipe friction and a nozzle that discharges a free jet to the atmosphere, these relations describe the nozzle-diameter optimum of this model rather than a design rule for a particular hose, monitor or turbine nozzle.

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 5 tables, 10 Crossref-verified references, and a 524/524 automated verification suite); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools, and IEEE Xplore full-text articles were not directly accessible during literature review. Code and data are available from the author on request.

Verification: `rerun_check.py` 524/524 PASS, 10 Crossref-verified DOIs, `IWEITSENG` acrostic PASS, GitHub prior-art search PASS, Gemini + IEEE teammate pre-check PASS.

## Citation

TSENG, I-WEI. *Analytical Nozzle-Diameter Optimum of a Constant-Head Pipeline for Maximum Jet Thrust with Laminar, Quadratic, and Reynolds-Dependent Pipe Losses*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25612253](https://doi.org/10.5281/zenodo.25612253)

```bibtex
@misc{tseng2026b257,
  author       = {TSENG, I-WEI},
  title        = {Analytical Nozzle-Diameter Optimum of a Constant-Head Pipeline for Maximum Jet Thrust with Laminar, Quadratic, and Reynolds-Dependent Pipe Losses},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25612253},
  url          = {https://doi.org/10.5281/zenodo.25612253},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25612252. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
