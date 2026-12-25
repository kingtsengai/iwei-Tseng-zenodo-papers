# Analytical Diameter-Quotient Optimum of a Cylindrical Worm Gear Pair for Maximum Tangential Wheel Load at Prescribed Centre Distance, Thread and Tooth Numbers and Face Width under Wheel-Tooth Bending, Wheel-Tooth Wear and Worm-Shaft Strength Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25628336.svg)](https://doi.org/10.5281/zenodo.25628336)

- **Series:** #291
- **ID:** `b279`
- **Zenodo record:** [https://zenodo.org/records/25628336](https://zenodo.org/records/25628336)
- **DOI:** [10.5281/zenodo.25628336](https://doi.org/10.5281/zenodo.25628336)
- **Concept DOI:** [10.5281/zenodo.25628335](https://doi.org/10.5281/zenodo.25628335)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-25
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (210,792 bytes; MD5 `4e93ce5ca89d93820086b83e5a2531a7`)
- **Keywords:** worm gear, diameter quotient, centre distance, tangential wheel load, Lewis equation, limiting wear load, worm-shaft strength, lead angle, analytical optimization, machine elements

## Summary

Within an idealized Lewis bending, limiting-wear and worm-shaft strength model of a cylindrical worm gear pair with a prescribed centre distance \(a\), prescribed numbers of worm threads \(z_1\) and wheel teeth \(z_2\) and a prescribed wheel face width \(b\), this preprint determines the diameter quotient \(q\) that maximizes the tangential wheel load when wheel-tooth bending, wheel-tooth wear and the combined bending and torsion of the worm shaft are considered and the diameter quotient is restricted to admissible bounds \(q_{\mathrm{lo}}\le q\le q_{\mathrm{hi}}\). The wheel-tooth branch is \(F_W(q)=\min(F_b(q),F_w(q))=C_t m\), with axial module \(m=2a/(q+z_2)\), and the worm-shaft capacity is \(F_s(q)\). The attainable load is \(F=\min(F_W,F_s)\). The unconstrained maximizer is the unique intersection \(q_x\) of the decreasing wheel-tooth branch with the increasing worm-shaft capacity. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Wheel branch

On \((c,\infty)\), where \(c=2.4\) is the root-diameter coefficient, \(F_b\), \(F_w\) and \(F_W\) are strictly decreasing, and \(F_W(q)\to C_t 2a/z_2\) as \(q\to c\) while \(F_W(q)\to 0\) as \(q\to\infty\). A larger diameter quotient reduces the axial module, because the module is inversely proportional to \(q+z_2\), and both wheel-tooth capacities are proportional to the module.

### Lemma 2 — Worm-shaft capacity

On \((c,\infty)\), \(F_s\) is strictly increasing. Moreover \(F_s(q)\to 0\) as \(q\to c^+\), and \(F_s(q)\) tends to a finite positive limit as \(q\to\infty\). A larger diameter quotient increases the root diameter of the worm, while the bending moment and the torque per unit wheel load do not increase.

### Lemma 3 — Intersection

The equation \(F_s(q)=F_W(q)\) has exactly one root \(q_x\) in \((c,\infty)\). It is the unique root larger than \(c\) of a polynomial equation of degree eight obtained by setting the wheel-tooth branch equal to the worm-shaft capacity and clearing the square root and the denominators.

### Theorem 1 — Unconstrained optimum

The maximizer of \(F\) on \((c,\infty)\) is unique and equals the intersection \(q_x\) of Lemma 3. For \(q<q_x\) the worm shaft governs, and for \(q>q_x\) the wheel branch governs. The wheel branch at \(q_x\) is governed by bending if \(S_b\pi y\le K_w z_2\) and by wear otherwise.

### Theorem 2 — Optimum on an admissible interval

Let \([q_{\mathrm{lo}},q_{\mathrm{hi}}]\) be an admissible interval in \((c,\infty)\). The maximizer of \(F\) on \([q_{\mathrm{lo}},q_{\mathrm{hi}}]\) is
\[
q^{*}=\operatorname{median}(q_{\mathrm{lo}},q_x,q_{\mathrm{hi}}).
\]
The tangential wheel load therefore has a single maximum at the unconstrained intersection if that intersection lies inside the admissible interval, and otherwise at the admissible point nearest to it.

### Proposition 1 — Dependence on the data

The intersection \(q_x\) decreases as the allowable shaft shear stress \(\tau_a\) increases and increases as the bearing span \(l\) or the wheel-tooth coefficient \(C_t\) increases. If the wheel branch is governed by bending, \(q_x\) increases with \(S_b\), \(b\) and \(y\) and does not depend on \(K_w\); if it is governed by wear, \(q_x\) increases with \(K_w\), \(b\) and \(z_2\) through \(C_w\) and does not depend on \(S_b\) and \(y\). If all lengths \(a\), \(b\) and \(l\) are scaled by one factor, \(q_x\) is unchanged.

Numerical maximization over the diameter quotient for a range of centre distances, shaft spans, allowable shaft stresses, wheel stresses, wear factors, thread numbers and admissible bounds, together with illustrative cases, agrees with the analytical rules. Over 3000 random pairs the analytical maximizer agreed with the numerical maximizer in 3000 of 3000 pairs, and the largest relative difference between the polynomial root and a bisection root of \(F_s=F_W\) was \(1.7\times 10^{-12}\). In the reference pair with \(a=150\,\mathrm{mm}\), \(z_1=2\), \(z_2=40\), \(b=40\,\mathrm{mm}\), \(S_b=60\,\mathrm{MPa}\), \(y=0.125\), \(K_w=0.69\,\mathrm{MPa}\), \(l=300\,\mathrm{mm}\), \(\tau_a=40\,\mathrm{MPa}\) and bounds \([6,20]\), bending governs the wheel branch and \(q^{*}=7.136\) with \(F^{*}=5.998\,\mathrm{kN}\). The standard values \(q=7\) and \(q=7.5\) give \(8.29\%\) and \(0.77\%\) less. When the admissible interval starts above the intersection, as with bounds \(7.5\le q\le 20\), the optimum is the lower bound \(q^{*}=7.500\). A diameter quotient slightly larger than the reference optimum is less costly than one equally far smaller, because the load falls faster below the optimum than above it.

## Abstract

In a cylindrical worm gear pair, the diameter quotient of the worm changes the axial module, the worm diameter and the root diameter of the worm shaft when the centre distance is prescribed. Within an idealized Lewis bending, limiting-wear and worm-shaft strength model of a cylindrical worm gear pair with a prescribed centre distance, prescribed numbers of worm threads and wheel teeth and a prescribed wheel face width, this work determines the diameter quotient that maximizes the tangential wheel load when wheel-tooth bending, wheel-tooth wear and the combined bending and torsion of the worm shaft are considered and the diameter quotient is restricted to admissible bounds. Evaluating the wheel-tooth capacities shows that the tangential loads allowed by wheel-tooth bending and wheel-tooth wear are both proportional to the axial module and therefore decrease as the diameter quotient increases, because the axial module is inversely proportional to the sum of the diameter quotient and the number of wheel teeth. If the worm shaft limits the load, the corresponding capacity increases with the diameter quotient, because the root diameter of the worm increases while the bending moment and the torque per unit wheel load do not increase. The attainable load, the minimum of the wheel-tooth branch and the worm-shaft capacity, has a single maximum at their intersection, because the worm-shaft capacity tends to zero as the root diameter tends to zero and the wheel-tooth branch tends to zero as the diameter quotient tends to infinity. Setting the wheel-tooth branch equal to the worm-shaft capacity and clearing the square root and the denominators gives a polynomial equation, and the intersection is the unique root, larger than the root-diameter coefficient, of an equation of degree eight. Enforcing the admissible bounds shows that the optimum on admissible bounds is the admissible value nearest to that unconstrained intersection, that is, the median of the lower bound, the intersection and the upper bound. Numerical maximization over the diameter quotient for a range of centre distances, shaft spans, allowable shaft stresses, wheel stresses, wear factors, thread numbers and admissible bounds, together with illustrative cases, agrees with the analytical rules. Given the idealizations of the Lewis and limiting-wear formulas, frictionless tooth forces, a worm shaft represented by its root cylinder and a CPU-only calculation, these relations describe the diameter-quotient optimum of this model rather than a design rule for a particular worm gear pair.

## Related DOIs

- [10.5755/j02.mech.9754](https://doi.org/10.5755/j02.mech.9754)
- [10.2991/978-94-6463-152-4_15](https://doi.org/10.2991/978-94-6463-152-4_15)
- [10.29354/diag/129949](https://doi.org/10.29354/diag/129949)
- [10.4186/ej.2024.28.3.35](https://doi.org/10.4186/ej.2024.28.3.35)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 8 tables, 6 references (4 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot), and the finished manuscript was cross-checked with Gemini; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar, OpenAlex, Europe PMC, arXiv and GitHub searches (the automated GitHub repository and issue search completed 4 of 4 queries), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Diameter-Quotient Optimum of a Cylindrical Worm Gear Pair for Maximum Tangential Wheel Load at Prescribed Centre Distance, Thread and Tooth Numbers and Face Width under Wheel-Tooth Bending, Wheel-Tooth Wear and Worm-Shaft Strength Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25628336](https://doi.org/10.5281/zenodo.25628336)

```bibtex
@misc{tseng2026b279,
  author       = {TSENG, I-WEI},
  title        = {Analytical Diameter-Quotient Optimum of a Cylindrical Worm Gear Pair for Maximum Tangential Wheel Load at Prescribed Centre Distance, Thread and Tooth Numbers and Face Width under Wheel-Tooth Bending, Wheel-Tooth Wear and Worm-Shaft Strength Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25628336},
  url          = {https://doi.org/10.5281/zenodo.25628336},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25628335. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
