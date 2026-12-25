# Analytical Bush-Length Optimum of a Bushed-Pin Flexible Coupling for Maximum Transmitted Torque at Prescribed Pin, Bush and Pitch-Circle Dimensions under Bush Bearing, Pin Bending, Pin Maximum-Shear-Stress, Pin Principal-Stress, Pin Shear, Shaft, Key and Flange Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25625828.svg)](https://doi.org/10.5281/zenodo.25625828)

- **Series:** #288
- **ID:** `b276`
- **Zenodo record:** [https://zenodo.org/records/25625828](https://zenodo.org/records/25625828)
- **DOI:** [10.5281/zenodo.25625828](https://doi.org/10.5281/zenodo.25625828)
- **Concept DOI:** [10.5281/zenodo.25625827](https://doi.org/10.5281/zenodo.25625827)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (564,714 bytes; MD5 `a72a499245591dce8cb0fe98144dbd39`)
- **Keywords:** bushed-pin flexible coupling, bush length, rubber bush, pin bending, bearing pressure, principal stress, plateau of maximizers, transition length, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of a bushed-pin flexible coupling with a prescribed pin diameter \(d_1\), a prescribed bush diameter \(d_2\), a prescribed number of pins \(n\), a prescribed pitch-circle diameter \(D_1\) and a prescribed flange clearance \(c\), this preprint determines the bush length \(l\) that maximizes the transmitted torque when bush bearing, pin bending, the maximum shear stress and the maximum principal stress in the pin, pin shear, and the shaft, key and flange limits are considered and the bush length is restricted to admissible bounds \(l_{\mathrm{lo}}\le l\le l_{\mathrm{hi}}\). The increasing bearing branch is \(T_{\mathrm{bush}}(l)=\alpha l\), the decreasing pin branch is \(T_D=\min(T_{\mathrm{bend}},T_{\mathrm{comb}},T_{\mathrm{prin}})\), and the constant cap \(T_K=\min(T_{\mathrm{sh}},T_{\mathrm{shaft}},T_{\mathrm{key}},T_{\mathrm{hub}})\) is independent of \(l\). The attainable torque is \(T=\min(T_{\mathrm{bush}},T_D,T_K)\). The transition \(l_t\) is the consistent pairwise intersection of bush bearing with one pin mode. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Monotonicity of the branches

For \(l>0\), bush bearing \(T_{\mathrm{bush}}=\alpha l\) with \(\alpha=n D_1 p_b d_2/2\) is strictly increasing, and pin bending \(T_{\mathrm{bend}}=\beta/(l/2+c)\), the maximum shear stress \(T_{\mathrm{comb}}\) and the maximum principal stress \(T_{\mathrm{prin}}\) are strictly decreasing. Hence \(T_D\) is continuous and strictly decreasing, \(T_{\mathrm{bush}}(0)=0\), and \(T_D(l)\to 0\) as \(l\to\infty\). A longer bush has a larger projected bearing area. At the same time a longer bush increases the lever arm \(l/2+c\) of the pin load and therefore the bending stress of the pin. Pin shear and the shaft, key and flange capacities do not depend on the bush length.

### Lemma 2 — Pairwise intersections

Bush bearing meets each pin mode at one point \(l>0\). The intersection with pin bending is the positive root of \(\alpha K l^2/2+\alpha K c\, l-\sigma_b n D_1/2=0\). The intersection with the maximum principal stress is the positive root of \((\sigma_t K a/2+k_s^2 a^2)l^2+\sigma_t K a c\, l-\sigma_t^2=0\) with \(a=p_b d_2\). The intersection with the maximum shear stress is the unique positive root of the quartic equation \(K^2 a^2 l^4/4+K^2 a^2 c\, l^3+(K^2 a^2 c^2+4 a^2 k_s^2)l^2-4\tau_p^2=0\). In the quadratic cases the positive root is given by the quadratic formula.

### Lemma 3 — Closed form of the transition

There is one \(l_t>0\) with \(T_{\mathrm{bush}}(l_t)=T_D(l_t)\). A pairwise intersection \(l_j\) of bush bearing with a pin mode \(j\) is consistent if mode \(j\) attains \(T_D(l_j)\). The transition is a consistent pairwise intersection, and every consistent pairwise intersection equals \(l_t\). Moreover \(T_{\mathrm{bush}}<T_D\) to the left of \(l_t\) and \(T_{\mathrm{bush}}>T_D\) to the right. The governing pin mode is therefore identified by checking which pin mode is the smallest at each candidate.

### Theorem 1 — Optimum without a binding constant cap

Suppose \(T_K\ge T_0(l_t)\), where \(T_0=\min(T_{\mathrm{bush}},T_D)\), and let \([l_{\mathrm{lo}},l_{\mathrm{hi}}]\) be an admissible interval with \(l_{\mathrm{lo}}>0\). The maximizer of \(T\) on the admissible interval is unique and equals
\[
l^{*}=\operatorname{median}(l_{\mathrm{lo}},l_t,l_{\mathrm{hi}}).
\]
The transmitted torque therefore has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it.

### Theorem 2 — Plateau of maximizers

Suppose \(T_K<T_0(l_t)\). Let \(l_L=T_K/\alpha<l_t\), and let \(l_R\) be the smallest of the lengths at which the three pin modes equal \(T_K\). Then \(T(l)=T_K\) on \([l_L,l_R]\), and on an admissible interval the maximizers are \([l_L,l_R]\cap[l_{\mathrm{lo}},l_{\mathrm{hi}}]\) when that intersection is nonempty, otherwise the admissible bound nearest to the plateau. Inside the plateau the coupling is limited by the shaft, the key, the flange or pin shear, and changing the bush length within the plateau does not change the torque.

### Proposition 1 — Dependence on the prescribed dimensions

The transition \(l_t\) does not depend on \(n\) or \(D_1\). It increases with \(\sigma_b\), \(\tau_p\), \(\sigma_t\) and \(d_1\), and decreases with \(p_b\), \(d_2\) and \(c\). While pin bending governs the pin branch at the transition, \(l_t\) does not depend on \(\tau_p\) or \(\sigma_t\); while the maximum shear stress governs it, \(l_t\) does not depend on \(\sigma_b\) or \(\sigma_t\); while the maximum principal stress governs it, \(l_t\) does not depend on \(\sigma_b\) or \(\tau_p\). An interior transition is governed by pin bending for the usual allowables, by the maximum shear stress when the allowable shear stress of the pin is low, and by the maximum principal stress when the allowable tensile stress of the pin is low or the allowable bending stress is high.

Numerical maximization over the bush length for a range of bending, shear and tensile allowables, bearing pressures, pin diameters, shaft allowables and admissible bounds, together with seven illustrative dimensional cases, agrees with the analytical rules. Over 3000 random couplings the closed form agreed with the direct root of \(T_{\mathrm{bush}}=T_D\) to within \(3.6\times 10^{-12}\), and the value and location of the analytical maximizer set agreed with the numerical maximum for all 3000 couplings. In case A, the reference coupling with \(d=40\,\mathrm{mm}\), \(n=6\), \(d_1=20\,\mathrm{mm}\), \(d_2=40\,\mathrm{mm}\), \(D_1=132\,\mathrm{mm}\), \(c=5\,\mathrm{mm}\), \(p_b=0.8\,\mathrm{MPa}\), \(\sigma_b=60\,\mathrm{MPa}\), \(\tau_p=40\,\mathrm{MPa}\), \(\sigma_t=75\,\mathrm{MPa}\) and bounds \([15,80]\,\mathrm{mm}\), the shaft capacity lies below the peak, so the maximizers form the plateau \([39.667,64.250]\,\mathrm{mm}\) and \(T^{*}=502.655\,\mathrm{N\cdot m}\). The conventional bush length \(l=32\,\mathrm{mm}\) gives \(405.504\,\mathrm{N\cdot m}\), \(19.33\%\) below \(T^{*}\). In case B, with \(\tau_s=80\,\mathrm{MPa}\), the optimum is the transition \(l^{*}=49.500\,\mathrm{mm}\) with \(T^{*}=627.263\,\mathrm{N\cdot m}\). In case F, with the reference coupling and bounds \(66\le l\le 76\,\mathrm{mm}\), the admissible interval lies above the plateau, so \(l^{*}=66\,\mathrm{mm}\) and \(T^{*}=491.081\,\mathrm{N\cdot m}\). A bush slightly longer than the case-B transition is less costly than a bush equally far shorter, because the torque falls faster below the transition than above it.

## Abstract

In a bushed-pin flexible coupling, the length of the rubber bush in the flange sets the bearing area of the bush and, at the same time, the lever arm of the pin load that bends the pin. Within an idealized nominal-stress model of a bushed-pin flexible coupling with a prescribed pin diameter, a prescribed bush diameter, a prescribed number of pins and a prescribed pitch-circle diameter, this work determines the bush length that maximizes the transmitted torque when bush bearing, pin bending, the maximum shear stress and the maximum principal stress in the pin, pin shear, and the shaft, key and flange limits are considered and the bush length is restricted to admissible bounds. Evaluating the bearing branch shows that the torque allowed by the bearing pressure on the bush increases in proportion to the bush length, because a longer bush has a larger projected bearing area. If the pin limits the torque, the corresponding capacity decreases with the bush length, because a longer bush increases the lever arm of the pin load and therefore the bending stress of the pin, whereas pin shear and the shaft, key and flange capacities do not depend on the bush length. The transition between the increasing bearing branch and the decreasing pin branch is the consistent pairwise intersection of bush bearing with one pin mode, where the intersections with pin bending and with the maximum principal stress are roots of quadratic equations and the intersection with the maximum shear stress is the unique positive root of a quartic equation, so the governing pin mode is identified by checking which pin mode is the smallest at each candidate. Solving the lower-envelope problem shows that, when the smallest constant capacity is not below the peak of the other limits, the transmitted torque has a single maximum at the transition if the transition lies inside the admissible interval, and otherwise at the admissible bound nearest to it, whereas a constant capacity below the peak produces a plateau of maximizers on which the shaft, the key, the flange or pin shear limits the torque. Examining the governing modes shows that an interior transition is governed by pin bending for the usual allowables, by the maximum shear stress when the allowable shear stress of the pin is low, and by the maximum principal stress when the allowable tensile stress of the pin is low or the allowable bending stress is high. Numerical maximization over the bush length for a range of bending, shear and tensile allowables, bearing pressures, pin diameters, shaft allowables and admissible bounds, together with seven illustrative dimensional cases, agrees with the analytical rules. Given the idealizations of uniform nominal stresses, a uniformly distributed pin load along the bush, prescribed pin and bush diameters and a CPU-only calculation, these relations describe the bush-length optimum of this model rather than a design rule for a particular coupling.

## Related DOIs

- [10.1088/1757-899X/1116/1/012101](https://doi.org/10.1088/1757-899X/1116/1/012101)
- [10.17073/2500-0632-2021-2-128-135](https://doi.org/10.17073/2500-0632-2021-2-128-135)
- [10.1088/1757-899X/952/1/012031](https://doi.org/10.1088/1757-899X/952/1/012031)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 10 tables, 3 references (3 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with OpenAlex, Semantic Scholar, Europe PMC, arXiv and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Bush-Length Optimum of a Bushed-Pin Flexible Coupling for Maximum Transmitted Torque at Prescribed Pin, Bush and Pitch-Circle Dimensions under Bush Bearing, Pin Bending, Pin Maximum-Shear-Stress, Pin Principal-Stress, Pin Shear, Shaft, Key and Flange Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25625828](https://doi.org/10.5281/zenodo.25625828)

```bibtex
@misc{tseng2026b276,
  author       = {TSENG, I-WEI},
  title        = {Analytical Bush-Length Optimum of a Bushed-Pin Flexible Coupling for Maximum Transmitted Torque at Prescribed Pin, Bush and Pitch-Circle Dimensions under Bush Bearing, Pin Bending, Pin Maximum-Shear-Stress, Pin Principal-Stress, Pin Shear, Shaft, Key and Flange Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25625828},
  url          = {https://doi.org/10.5281/zenodo.25625828},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25625827. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
