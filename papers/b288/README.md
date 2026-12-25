# Analytical Tongue-Height Optimum of an Oldham Coupling for Maximum Transmitted Torque at Prescribed Disc Diameter and Tongue Width under Tongue-Bearing, Tongue-Bending, Tongue-Shear and Slotted-Flange Torsion Limits

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25637772.svg)](https://doi.org/10.5281/zenodo.25637772)

- **Series:** #300
- **ID:** `b288`
- **Zenodo record:** [https://zenodo.org/records/25637772](https://zenodo.org/records/25637772)
- **DOI:** [10.5281/zenodo.25637772](https://doi.org/10.5281/zenodo.25637772)
- **Concept DOI:** [10.5281/zenodo.25637771](https://doi.org/10.5281/zenodo.25637771)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-26
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (10 pages, A4, 867,205 bytes; MD5 `c5385faaf6d70374b78cd3550c8e06c0`)
- **Verification:** `rerun_check.py` 176/176 PASS, 11 Crossref-verified DOIs (`10.1115/1.3258597`, `10.1299/jsme1958.15.520`, `10.1299/kikaic.71.1384`, `10.1299/kikaic.72.3940`, `10.4028/www.scientific.net/kem.661.10`, `10.1115/1.3267409`, `10.1016/j.engfailanal.2013.05.022`, `10.3390/machines10080623`, `10.22214/ijraset.2020.5269`, `10.1201/9781420009491-11`, `10.1002/9781119276081.ch4`), `IWEITSENG` acrostic verified, cross-checked with Gemini
- **Keywords:** Oldham coupling, tongue height, central disc, flank bearing, tongue bending, slotted flange, shaft torsion, torque capacity, analytical optimization, machine elements

## Summary

Within an idealized nominal-stress model of an Oldham coupling, a prescribed central-disc diameter \(D\) and a prescribed tongue width \(w\), this preprint determines the tongue height \(h\) that maximizes the transmitted torque when flank bearing, tongue-root bending, tongue-root shear, slotted-flange torsion, central-disc torsion and shaft torsion are limited and the tongue height is restricted to admissible bounds \(h_{\mathrm{lo}}\le h\le h_{\mathrm{hi}}\). For linear flank pressure the torque allowed by flank bearing is \(T_b(h)=A_L h\) with \(A_L=p D^2/6\), and the torque allowed by tongue-root bending is \(T_m(h)=B_L/h\) with \(B_L=\sigma_b D^2 w^2/(9 K_f)\). For uniform flank pressure the corresponding coefficients are \(A_U=p D^2/4\) and \(B_U=\sigma_b D^2 w^2/(12 K_f)\). Tongue-root shear, slotted-flange torsion, central-disc torsion and shaft torsion do not depend on \(h\), so they form a constant cap \(C=\min\{T_q,T_f,T_d,T_s\}\). The attainable torque is \(T(h)=\min\{T_b(h),T_m(h),C\}\). Establishing the net polar section modulus of an annular flange with a diametral slot shows that the slotted-flange torsion limit can only cap the envelope from above. Intersecting the bearing and root-bending branches gives the closed-form unconstrained optimum \(h_u=w\sqrt{2\sigma_b/(3 p K_f)}\) for linear flank pressure and \(h_u=w\sqrt{\sigma_b/(3 p K_f)}\) for uniform flank pressure, both independent of the disc diameter. All results are analytical or CPU-based Python models; no experiment, device fabrication, or measurement is claimed.

### Lemma 1 — Peak of the bearing--bending envelope

The function \(m(h)=\min(A h,B/h)\) on \((0,\infty)\) is continuous, strictly increasing on \((0,h_u]\) and strictly decreasing on \([h_u,\infty)\), where
\[
h_u=\sqrt{B/A},\qquad T_u=m(h_u)=\sqrt{AB}.
\]
Explicitly, \(h_u=w\sqrt{2\sigma_b/(3 p K_f)}\) for linear flank pressure and \(h_u=w\sqrt{\sigma_b/(3 p K_f)}\) for uniform flank pressure. In both cases \(h_u\) is independent of \(D\), proportional to \(w\), decreasing in \(p\) and \(K_f\), and increasing in \(\sigma_b\). The uniform-pressure value is smaller than the linear-pressure value by the factor \(1/\sqrt{2}\).

### Theorem 1 — Peak, plateau and constrained optimum

Let \(T(h)=\min(A h,B/h,C)\) with \(C>0\), and let \([h_{\mathrm{lo}},h_{\mathrm{hi}}]\subset(0,\infty)\) be an admissible interval.

1. If \(C\ge T_u\), then \(T\) is strictly unimodal with the unique maximizer \(h_u\) and maximum \(T_u\).
2. If \(C<T_u\), then \(T\) attains its maximum \(C\) on the plateau \([h_L,h_R]\), where \(h_L=C/A\) and \(h_R=B/C\), and \(h_L<h_u<h_R\).
3. Let \(M\) be the unconstrained maximizer set, \(\{h_u\}\) or \([h_L,h_R]\). On \([h_{\mathrm{lo}},h_{\mathrm{hi}}]\) the maximum of \(T\) equals \(\min(T_u,C)\) if \([h_{\mathrm{lo}},h_{\mathrm{hi}}]\cap M\neq\emptyset\); otherwise it is attained at \(h_{\mathrm{hi}}\) if \(h_{\mathrm{hi}}<\inf M\) and at \(h_{\mathrm{lo}}\) if \(h_{\mathrm{lo}}>\sup M\).
4. The smallest admissible maximizer is \(h_c=h_{\mathrm{hi}}\) if \(h_{\mathrm{hi}}<\inf M\), \(h_c=h_{\mathrm{lo}}\) if \(h_{\mathrm{lo}}>\sup M\), and \(h_c=\max(\inf M,h_{\mathrm{lo}})\) otherwise. In the peak case with an interior maximizer this reduces to the median rule \(h_c=\operatorname{median}(h_{\mathrm{lo}},h_u,h_{\mathrm{hi}})\).

### Corollary 1 — Normalized envelope

In the peak case, \(T(h)/T_u=\min(h/h_u,h_u/h)\) for every coupling. A relative deviation \(h/h_u=\rho\) therefore costs the fraction \(1-\min(\rho,1/\rho)\) of the maximum torque, independently of all dimensions and stresses. In particular, the loss is asymmetric only through the reciprocal: \(\rho\) and \(1/\rho\) give the same torque.

### Proposition 1 — Shaft-diameter threshold

For fixed \(D\), \(w\), \(p\), \(\sigma_b\) and \(K_f\), the constant cap \(C\) is non-decreasing in the shaft diameter \(d_s=d_b\) as long as shaft torsion is the smallest constant limit. The plateau appears precisely when \(d_s<d_s^\dagger\), where
\[
d_s^\dagger=\bigl(16 T_u/(\pi\tau_s)\bigr)^{1/3},
\]
provided the other constant limits exceed \(T_u\). Below the threshold the maximum torque equals the shaft capacity and the smallest optimal height is \(h_L=C/A\), which grows in proportion to \(d_s^3\).

### Combined bending and shear at the tongue root

If the root is checked by the maximum-shear-stress criterion instead of separate bending and shear checks, the combined limit \(T_c(h)\) decreases strictly with \(h\). Setting the bearing branch equal to \(T_c(h)\) yields a biquadratic equation, reducible to a quadratic equation in the squared tongue height. Because the separate bending check uses the allowable bending stress \(\sigma_b\) while the combined check uses the allowable shear stress \(\tau_t\), the two criteria are not ordered in general; the combined balance point is reported as an alternative, not as a replacement for \(h_u\).

Numerical evaluation of a reference coupling with \(D=120\,\mathrm{mm}\), \(w=16\,\mathrm{mm}\), \(d_s=d_b=50\,\mathrm{mm}\), \(p=8\,\mathrm{MPa}\), \(\sigma_b=60\,\mathrm{MPa}\), \(\tau_t=40\,\mathrm{MPa}\), \(\tau_f=\tau_d=30\,\mathrm{MPa}\), \(\tau_s=40\,\mathrm{MPa}\), \(K_f=1\) and admissible bounds \([4,45]\,\mathrm{mm}\) gives \(h_u=35.777\,\mathrm{mm}\) and \(T_u=686.92\,\mathrm{N\,m}\). Since \(C=981.7\,\mathrm{N\,m}>T_u\), the peak is unique and interior. At the empirical proportion \(h=0.25 d_s=12.5\,\mathrm{mm}\) the attainable torque is \(240.0\,\mathrm{N\,m}\), so the optimum carries \(186.2\%\) more torque than the proportion. Under uniform flank pressure, \(h_u=25.298\,\mathrm{mm}\) and \(T_u=728.59\,\mathrm{N\,m}\). The combined-stress balance point is \(40.629\,\mathrm{mm}\). Over 3000 random couplings the analytical constrained maximum torque agreed with independent numerical maximization in 3000 of 3000 cases. Governing regime maps over flank pressure and root bending stress, together with sensitivity to root stress concentration and shaft diameter, show when the interior peak, the upper admissible bound, or a shaft-limited plateau controls the design.

## Abstract

In an Oldham coupling of prescribed central-disc diameter and tongue width, the tongue height controls a trade-off between the flank bearing area and the bending of the tongue at its root. When flank bearing, tongue-root bending, tongue-root shear, slotted-flange torsion, central-disc torsion and shaft torsion are enforced simultaneously, the attainable torque is the lower envelope of a bearing branch that rises linearly with the tongue height, a root-bending branch that falls inversely with the tongue height, and constant shear and torsion limits. Establishing the net polar section modulus of an annular flange with a diametral slot shows that the slotted-flange torsion limit does not depend on the tongue height and can only cap the envelope from above. Intersecting the bearing and root-bending branches gives the closed-form unconstrained optimum h_u = w sqrt(2 sigma_b/(3 p K_f)) for linear flank pressure and h_u = w sqrt(sigma_b/(3 p K_f)) for uniform flank pressure, both independent of the disc diameter. The attainable torque is strictly unimodal when the constant limits lie above the bearing--bending peak, and otherwise it attains its maximum on a closed plateau whose endpoints are the intersections of the constant cap with the bearing and bending branches. Solving the constrained problem on admissible tongue-height bounds gives the maximizer by projection of the peak, or of the plateau, onto the admissible interval, and the smallest admissible maximizer is reported when a plateau occurs. Extending the root check to combined bending and shear under the maximum-shear-stress criterion yields a biquadratic intersection, reducible to a quadratic equation in the squared tongue height, which, for the reference data, places the corresponding balance point at a larger tongue height than the separate bending check. Numerical evaluation of a reference coupling with a 120 mm disc and a 16 mm tongue gives an optimum tongue height of 35.78 mm and a torque of 686.9 N m, which is 186.2% above the torque at the empirical proportion of 12.5 mm. Governing regime maps over flank pressure and root bending stress, together with sensitivity to root stress concentration and shaft diameter, show when the interior peak, the upper admissible bound, or a shaft-limited plateau controls the design.

## Related DOIs

- [10.1115/1.3258597](https://doi.org/10.1115/1.3258597)
- [10.1299/jsme1958.15.520](https://doi.org/10.1299/jsme1958.15.520)
- [10.1299/kikaic.71.1384](https://doi.org/10.1299/kikaic.71.1384)
- [10.1299/kikaic.72.3940](https://doi.org/10.1299/kikaic.72.3940)
- [10.4028/www.scientific.net/kem.661.10](https://doi.org/10.4028/www.scientific.net/kem.661.10)
- [10.1115/1.3267409](https://doi.org/10.1115/1.3267409)
- [10.1016/j.engfailanal.2013.05.022](https://doi.org/10.1016/j.engfailanal.2013.05.022)
- [10.3390/machines10080623](https://doi.org/10.3390/machines10080623)
- [10.22214/ijraset.2020.5269](https://doi.org/10.22214/ijraset.2020.5269)
- [10.1201/9781420009491-11](https://doi.org/10.1201/9781420009491-11)
- [10.1002/9781119276081.ch4](https://doi.org/10.1002/9781119276081.ch4)

## Disclosure

This preprint presents an idealized CPU-only analytical and numerical study (10 pages, 3 figures, 9 tables, 11 references (11 with Crossref-verified DOIs)); no experiment, fabrication, or physical measurement is claimed. Manuscript drafting and code verification were assisted by AI tools (Grok Bot); the manuscript was cross-checked with Gemini; the author reviewed the comments, derivations, code, and outputs and takes responsibility for all content; IEEE Xplore full-text articles were not directly accessible during literature review; bibliographic metadata and DOIs were verified through Crossref, together with Semantic Scholar (13 of 13 queries succeeded), OpenAlex (13 of 13 queries succeeded), Crossref (13 of 13 queries succeeded), arXiv (13 of 13 queries succeeded), Europe PMC (13 of 13 queries succeeded), and GitHub searches (4 of 4 queries succeeded), and openly accessible pages. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Tongue-Height Optimum of an Oldham Coupling for Maximum Transmitted Torque at Prescribed Disc Diameter and Tongue Width under Tongue-Bearing, Tongue-Bending, Tongue-Shear and Slotted-Flange Torsion Limits*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25637772](https://doi.org/10.5281/zenodo.25637772)

```bibtex
@misc{tseng2026b288,
  author       = {TSENG, I-WEI},
  title        = {Analytical Tongue-Height Optimum of an Oldham Coupling for Maximum Transmitted Torque at Prescribed Disc Diameter and Tongue Width under Tongue-Bearing, Tongue-Bending, Tongue-Shear and Slotted-Flange Torsion Limits},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25637772},
  url          = {https://doi.org/10.5281/zenodo.25637772},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25637771. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
