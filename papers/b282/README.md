# Analytical Pitch Optimum of a Roller Chain Drive for Maximum Transmitted Power at Prescribed Sprocket Teeth and Speed under the Tight-Side Tension Limit with Centrifugal Tension

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25631538.svg)](https://doi.org/10.5281/zenodo.25631538)

- **Series:** #294
- **ID:** `b282`
- **Zenodo record:** [https://zenodo.org/records/25631538](https://zenodo.org/records/25631538)
- **DOI:** [10.5281/zenodo.25631538](https://doi.org/10.5281/zenodo.25631538)
- **Concept DOI:** [10.5281/zenodo.25631537](https://doi.org/10.5281/zenodo.25631537)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 215,091 bytes; MD5 `920ca05dec8be864462a250f1800fbfd`)
- **Verification:** `rerun_check.py` 1134/1134 PASS, `IWEITSENG` acrostic PASS, 3 Crossref-verified DOIs (`10.1115/1.3267365`, `10.1243/0954406021525179`, `10.1088/1757-899x/568/1/012006`)
- **Keywords:** roller chain, chain pitch, sprocket, centrifugal tension, tight-side tension, chain speed, factor of safety, standard chain sizes, analytical optimization, machine elements

## Summary

Within an idealized tension model of geometrically similar simplex roller chains with a prescribed number of teeth \(z\) and a prescribed speed \(n\) of the driving sprocket, this preprint determines the chain pitch \(p\) that maximizes the transmitted power when the tight-side tension, equal to the useful pull plus the centrifugal tension, is limited by the breaking load divided by the factor of safety \(n_s\) and the service factor \(K_s\), and the pitch is restricted to admissible bounds \(p_{\mathrm{lo}}\le p\le p_{\mathrm{hi}}\). The chain speed is \(v=\kappa p\) with \(\kappa=zn/60000\). For geometrically similar chains, the breaking load is \(F_b=\alpha p^2\) and the mass per unit length is \(m=\mu p^2\). The allowed power is \(P(p)=\kappa p^3(A-Bp^2)\) with \(A=\alpha/(n_s K_s)\) and \(B=\mu\kappa^2\), on \(0<p<p_z=\sqrt{A/B}\). The unconstrained maximizer is \(p_u=\sqrt{3A/(5B)}=\sqrt{3/5}\,p_z\). All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Shape of the allowed power

On \((0,p_z)\), \(P\) is positive, \(P(p)\to 0\) as \(p\to 0^+\) and as \(p\to p_z^-\), and \(P\) has only one stationary point \(p_u=\sqrt{3A/(5B)}=\kappa^{-1}\sqrt{3A/(5\mu)}=\sqrt{3/5}\,p_z\). \(P\) is strictly increasing on \((0,p_u]\) and strictly decreasing on \([p_u,p_z)\). At \(p_u\) the centrifugal tension is \(F_c=3F_a/5\) and the useful pull is \(F_t=2F_a/5\). If the pitch is small, the allowable tension and the chain speed are small, and if the pitch is large, the centrifugal tension uses up a large part of the allowable tension, so the allowed power rises and then falls as the pitch increases.

### Theorem 1 — Unconstrained optimum

The maximizer \(p_u\) of \(P\) on \((0,p_z)\) is unique. The chain speed at this maximizer is \(v_u=\kappa p_u=\sqrt{3A/(5\mu)}=\sqrt{3\alpha/(5\mu n_s K_s)}\), which does not depend on the number of teeth \(z\) or the speed \(n\) of the driving sprocket. The maximum power is \(P(p_u)=\frac25 A v_u p_u^2=\frac{2A}{5\kappa^2}(3A/(5\mu))^{3/2}\).

### Theorem 2 — Optimum on an admissible interval

Let \([p_{\mathrm{lo}},p_{\mathrm{hi}}]\) be an admissible interval with \(p_{\mathrm{lo}}>0\). The maximizer of \(P\) on \([p_{\mathrm{lo}},p_{\mathrm{hi}}]\) is
\[
p^{*}=\operatorname{median}(p_{\mathrm{lo}},p_u,p_{\mathrm{hi}}),
\]
where \(P\) is extended by nonpositive values for \(p\ge p_z\). The transmitted power therefore has a single maximum at the unconstrained maximizer if that maximizer lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Dependence on the data

The unconstrained maximizer \(p_u\) is inversely proportional to \(z\) and to \(n\), inversely proportional to \(\sqrt{n_s K_s}\), proportional to \(\sqrt{\alpha}\) and inversely proportional to \(\sqrt{\mu}\). The chain speed \(v_u\) decreases as \(n_s\) or \(K_s\) increases. The maximum power \(P(p_u)\) is inversely proportional to \(\kappa^2\), that is, to \(z^2 n^2\). If a chain-speed limit \(v_{\max}\) is imposed, it acts as the upper bound \(p_{\mathrm{hi}}=v_{\max}/\kappa\), and the optimum is the upper bound whenever \(v_{\max}<v_u\).

Numerical maximization over the pitch for a range of sprocket tooth numbers, sprocket speeds, factors of safety, service factors and admissible bounds, together with illustrative cases and catalogue chains, agrees with the analytical rules. Over 3000 random cases the analytical maximizer agreed with the numerical maximizer in 3000 of 3000 cases. In the reference drive with \(z=19\), \(n=2400\,\mathrm{rpm}\), \(n_s=8\), \(K_s=1.0\) and bounds \([9.525,76.2]\,\mathrm{mm}\), \(p^{*}=55.398\,\mathrm{mm}\) with \(P^{*}=599.856\,\mathrm{kW}\) and chain speed \(42.103\,\mathrm{m/s}\). The lower bound \(9.525\,\mathrm{mm}\) gives \(98.752\%\) less, and the best standard chain No. 160 gives \(4.487\%\) less in the similarity model. When the admissible interval ends below the unconstrained maximizer, as at \(1500\,\mathrm{rpm}\) and below with upper bound \(76.2\,\mathrm{mm}\), the optimum is the upper bound \(p^{*}=76.200\,\mathrm{mm}\). A pitch slightly smaller than the reference optimum is less costly than one equally far larger, because the power falls faster above the optimum than below it.

## Abstract

In a roller chain drive, the chain pitch changes the tensile strength of the chain, the mass per unit length and the chain speed when the number of teeth and the speed of the driving sprocket are prescribed. Within an idealized tension model of geometrically similar simplex roller chains, this work determines the chain pitch that maximizes the transmitted power when the tight-side tension, equal to the useful pull plus the centrifugal tension, is limited by the breaking load divided by the factor of safety and the service factor, and the pitch is restricted to admissible bounds. Evaluating the allowed power shows that it equals the chain speed times the difference between the allowable tension and the centrifugal tension, so that it is proportional to the cube of the pitch times a factor that decreases with the square of the pitch, because the chain speed is proportional to the pitch and the centrifugal tension is proportional to the fourth power of the pitch. If the pitch is small, the allowable tension and the chain speed are small, and if the pitch is large, the centrifugal tension uses up a large part of the allowable tension, so the allowed power rises and then falls as the pitch increases. The allowed power has a single maximum, at the pitch for which the centrifugal tension is three fifths of the allowable tension, and at this maximum the useful pull is two fifths of the allowable tension. Solving the stationarity condition gives the unconstrained maximizer in closed form as the square root of three fifths of the allowable-tension coefficient divided by the centrifugal-tension coefficient, so that the chain speed at the unconstrained maximizer does not depend on the number of teeth or the speed of the driving sprocket. Enforcing the admissible bounds shows that, because the allowed power has a single maximum, the optimum on admissible bounds is the admissible value nearest to the unconstrained maximizer, that is, the median of the lower bound, the unconstrained maximizer and the upper bound. Numerical maximization over the pitch for a range of sprocket tooth numbers, sprocket speeds, factors of safety, service factors and admissible bounds, together with illustrative cases and catalogue chains, agrees with the analytical rules. Given the idealizations of geometrically similar chains, a breaking load and a mass per unit length proportional to the square of the pitch, a centrifugal tension equal to the mass per unit length times the square of the chain speed, a prescribed sprocket and a CPU-only calculation, these relations describe the pitch optimum of this model rather than a design rule for a particular roller chain.

## Related DOIs

- [10.1115/1.3267365](https://doi.org/10.1115/1.3267365)
- [10.1243/0954406021525179](https://doi.org/10.1243/0954406021525179)
- [10.1088/1757-899x/568/1/012006](https://doi.org/10.1088/1757-899x/568/1/012006)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 9 tables, 9 references (3 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot); the manuscript was cross-checked with Gemini; the author reviewed the comments and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar, OpenAlex, arXiv, Europe PMC and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Pitch Optimum of a Roller Chain Drive for Maximum Transmitted Power at Prescribed Sprocket Teeth and Speed under the Tight-Side Tension Limit with Centrifugal Tension*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25631538](https://doi.org/10.5281/zenodo.25631538)

```bibtex
@misc{tseng2026b282,
  author       = {TSENG, I-WEI},
  title        = {Analytical Pitch Optimum of a Roller Chain Drive for Maximum Transmitted Power at Prescribed Sprocket Teeth and Speed under the Tight-Side Tension Limit with Centrifugal Tension},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25631538},
  url          = {https://doi.org/10.5281/zenodo.25631538},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25631537. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
