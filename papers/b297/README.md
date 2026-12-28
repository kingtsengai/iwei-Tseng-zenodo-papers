# Cavity-Free Self-Locked Standing Waves: Breathers, Oscillons, and Scalar Geon Analogs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25721383.svg)](https://doi.org/10.5281/zenodo.25721383)

- **Series:** #309
- **ID:** `b297`
- **Zenodo record:** [https://zenodo.org/records/25721383](https://zenodo.org/records/25721383)
- **DOI:** [10.5281/zenodo.25721383](https://doi.org/10.5281/zenodo.25721383)
- **Concept DOI:** [10.5281/zenodo.25721382](https://doi.org/10.5281/zenodo.25721382)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-28
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (11 pages, A4, 320,380 bytes; MD5 `13f5df409835d583cca3c2464e64cdcf`)
- **Verification:** 166/166 automated numerical checks; sine-Gordon mass-rescaling identities to \(1.7\times 10^{-16}\); 32 Crossref-verified DOIs
- **Keywords:** cavity-free standing waves, sine-Gordon breathers, phi-4 oscillons, Schrodinger-Newton equation, scalar geons, nonlinear PDEs, solitons, radiative decay, linearized spectrum, self-gravitating condensates

## Summary

This preprint presents a unified comparative numerical benchmark of three cavity-free self-locked nonlinear standing-wave prototypes: integrable \(1+1\)D sine-Gordon breathers, non-integrable \(1+1\)D \(\phi^4\) oscillons with exponentially suppressed radiative tails, and \(3+1\)D spherical Schrödinger–Newton scalar geon analogs. Spectral and finite-difference time-domain solvers quantify radiative leakage, damping half-lives, nonlinear dispersion, and radial breathing. All numerical work was executed on CPU-only hardware; no experiment or physical measurement is claimed.

### Sine-Gordon breathers

In undamped runs the breather energy changes by less than \(4\times 10^{-8}\) relative to its initial value up to \(t=200\), and the field recorded at \(|x|=30\) stays below \(10^{-7}\) for \(\omega=0.5\) and \(0.8\). Measured central amplitudes and frequencies agree with \(A=4\arctan(\eta/\omega)\) to a relative accuracy better than \(2\times 10^{-6}\).

### \(\phi^4\) oscillons

For nominal amplitudes \(0.30\le\varepsilon\le 0.50\), the logarithm of the tail amplitude measured at \(x=45\) is linear in \(1/\varepsilon\) with slope \(-2.709\), close to the Segur–Kruskal exponent \(-\pi\sqrt{3}/2=-2.721\). Against the frequency-defined parameter \(\varepsilon_m=\sqrt{1-\omega_m^2/m^2}\), the slope steepens to \(-3.218\). Linear damping with \(\gamma\) larger than the undamped core-energy decay rate controls the lifetime, with \(\phi^4\) half-lives within about \(5\%\) of \(\ln 2/\gamma\) for \(\gamma\le 0.01\).

### Schrödinger–Newton ground state and breathing

The nodeless ground state has chemical potential \(\mu=-0.162772\) and energy \(E=-0.054257\) in units \(\hbar=m=G=1\). The undilated state remains stationary with a relative central-density variation below \(10^{-9}\). Energy-conserving dilations by \(0.8\le\lambda\le 1.5\) excite radial breathing with angular frequencies \(0.0587\)–\(0.0687\). The radially weighted linearized spectrum has lowest nonzero frequency \(0.0683\); small-dilation breathing frequencies \(0.0685\)–\(0.0687\) are reported separately and are not identified with that eigenmode.

## Abstract

A standing wave is usually pictured as the interference of waves reflected by walls, but several nonlinear field theories support localized oscillations that persist without any reflecting boundary because the nonlinearity itself balances dispersion. We compare three such cavity-free, self-locked standing waves within one numerical framework: the exactly periodic breather of the one-dimensional sine-Gordon equation, the long-lived but slowly radiating oscillon of the one-dimensional \(\phi^4\) theory, and the nodeless ground state of the radial Schrödinger–Newton equation, a nonrelativistic scalar analog of a gravitational geon. Each system is evolved with a finite-difference scheme, and the Schrödinger–Newton ground state is obtained by imaginary-time propagation on a radial grid. In the undamped sine-Gordon runs the breather energy changes by less than \(4\times 10^{-8}\) relative to its initial value up to \(t=200\), and the field recorded at \(|x|=30\) stays below \(10^{-7}\) for frequencies \(\omega=0.5\) and \(0.8\). We find that the measured central amplitudes and frequencies of these breathers agree with the exact relation \(A=4\arctan(\eta/\omega)\) to a relative accuracy better than \(2\times 10^{-6}\). Exponentially small radiation is resolved for the \(\phi^4\) oscillon: for nominal amplitudes \(0.30\le\varepsilon\le 0.50\), the logarithm of the tail amplitude measured at \(x=45\) is linear in \(1/\varepsilon\) with slope \(-2.709\), close to the Segur–Kruskal exponent \(-\pi\sqrt{3}/2=-2.721\). If the slope is instead measured against the frequency-defined parameter \(\varepsilon_m=\sqrt{1-\omega_m^2/m^2}\), it steepens to \(-3.218\), and the measured amplitudes exceed the leading beyond-all-orders prediction evaluated at \(\varepsilon_m\) by factors between \(2.7\) and \(4.6\). The damping scans show that a linear damping coefficient \(\gamma\) larger than the undamped core-energy decay rate, which ranges from \(7.9\times 10^{-6}\) to \(2.5\times 10^{-5}\) for the \(\phi^4\) oscillons studied, controls the lifetime, with \(\phi^4\) half-lives within about \(5\%\) of \(\ln 2/\gamma\) for \(\gamma\le 0.01\). Schrödinger–Newton calculations give a nodeless ground state with chemical potential \(\mu=-0.162772\) and energy \(E=-0.054257\) in units \(\hbar=m=G=1\), and the undilated state remains stationary with a relative central-density variation below \(10^{-9}\). Energy-conserving dilations of this state by factors \(0.8\le\lambda\le 1.5\) excite long-lived radial breathing with angular frequencies between \(0.0587\) and \(0.0687\), while the norm absorbed by the outer sponge reaches \(2.4\%\) for \(\lambda=1.5\) at \(t=400\). No identification is imposed between these breathing frequencies, \(0.0685\)–\(0.0687\) for small dilations, and the radial linearised spectrum, whose lowest nonzero frequency is \(0.0683\) once the radial weights of its Poisson kernel and potential coupling are included. Gravitational self-binding therefore locks a stationary density profile without a cavity, and the comparison shows that exact periodicity, exponential radiative leakage, and conservative breathing are three distinct ways in which a localized oscillation can remain standing without walls.

## Related DOIs

- [10.1103/physrev.97.511](https://doi.org/10.1103/physrev.97.511)
- [10.1103/physrev.135.b271](https://doi.org/10.1103/physrev.135.b271)
- [10.1103/physrev.172.1331](https://doi.org/10.1103/physrev.172.1331)
- [10.1103/physrev.187.1767](https://doi.org/10.1103/physrev.187.1767)
- [10.1103/physrevlett.66.1659](https://doi.org/10.1103/physrevlett.66.1659)
- [10.1103/physrevlett.72.2516](https://doi.org/10.1103/physrevlett.72.2516)
- [10.1088/0264-9381/19/10/307](https://doi.org/10.1088/0264-9381/19/10/307)
- [10.1088/0264-9381/29/21/215010](https://doi.org/10.1088/0264-9381/29/21/215010)
- [10.1088/1367-2630/16/11/115007](https://doi.org/10.1088/1367-2630/16/11/115007)
- [10.1088/0264-9381/15/9/019](https://doi.org/10.1088/0264-9381/15/9/019)
- [10.1088/0951-7715/12/2/002](https://doi.org/10.1088/0951-7715/12/2/002)
- [10.1088/0951-7715/16/1/307](https://doi.org/10.1088/0951-7715/16/1/307)
- [10.1103/physrevd.11.3424](https://doi.org/10.1103/physrevd.11.3424)
- [10.1103/revmodphys.61.763](https://doi.org/10.1103/revmodphys.61.763)
- [10.1103/physrevlett.58.747](https://doi.org/10.1103/physrevlett.58.747)
- [10.1016/0167-2789(87)90156-4](https://doi.org/10.1016/0167-2789(87)90156-4)
- [10.1103/physrevd.49.2978](https://doi.org/10.1103/physrevd.49.2978)
- [10.1103/physrevd.52.1920](https://doi.org/10.1103/physrevd.52.1920)
- [10.1016/0167-2789(83)90289-0](https://doi.org/10.1016/0167-2789(83)90289-0)
- [10.1103/physrevd.65.084037](https://doi.org/10.1103/physrevd.65.084037)
- [10.1103/physrevlett.94.151601](https://doi.org/10.1103/physrevlett.94.151601)
- [10.1103/physrevd.74.124003](https://doi.org/10.1103/physrevd.74.124003)
- [10.1088/1126-6708/2007/01/030](https://doi.org/10.1088/1126-6708/2007/01/030)
- [10.1103/physrevd.78.025003](https://doi.org/10.1103/physrevd.78.025003)
- [10.1103/physrevlett.101.011602](https://doi.org/10.1103/physrevlett.101.011602)
- [10.1103/physrevd.79.065002](https://doi.org/10.1103/physrevd.79.065002)
- [10.1103/physrevd.82.045022](https://doi.org/10.1103/physrevd.82.045022)
- [10.1103/physrevd.81.085045](https://doi.org/10.1103/physrevd.81.085045)
- [10.1103/physrevlett.108.241302](https://doi.org/10.1103/physrevlett.108.241302)
- [10.1103/physrevd.85.085033](https://doi.org/10.1103/physrevd.85.085033)
- [10.1088/1475-7516/2020/07/055](https://doi.org/10.1088/1475-7516/2020/07/055)
- [10.1088/0951-7715/13/5/313](https://doi.org/10.1088/0951-7715/13/5/313)

## Disclosure

This preprint presents a CPU-only numerical study (11 pages, 5 figures, 4 tables, 32 references); no experiment, fabrication, or physical measurement is claimed. All numerical simulations, data analysis, and figure generation were executed on CPU-only hardware (8-core x86_64, Python 3.13.5, NumPy 2.5.5). In preparing this manuscript, the author used Grok Bot for literature verification against the Crossref API, GitHub prior-art screening, analysis scripting, and LaTeX drafting; the author takes full responsibility for all content. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Cavity-Free Self-Locked Standing Waves: Breathers, Oscillons, and Scalar Geon Analogs*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25721383](https://doi.org/10.5281/zenodo.25721383)

```bibtex
@misc{tseng2026b297,
  author       = {TSENG, I-WEI},
  title        = {Cavity-Free Self-Locked Standing Waves: Breathers, Oscillons, and Scalar Geon Analogs},
  year         = {2026},
  month        = {12},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25721383},
  url          = {https://doi.org/10.5281/zenodo.25721383},
  note         = {Preprint. Concept DOI: 10.5281/zenodo.25721382. ORCID: 0009-0006-1781-0394},
  howpublished = {Zenodo},
  license      = {CC BY 4.0}
}
```
