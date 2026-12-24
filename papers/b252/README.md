# Analytical Frequency-Dependent Radius-Ratio Optimum of a Coaxial Line for Minimum Attenuation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25598601.svg)](https://doi.org/10.5281/zenodo.25598601)

- **Series:** #264
- **ID:** `b252`
- **Zenodo record:** [https://zenodo.org/records/25598601](https://zenodo.org/records/25598601)
- **DOI:** [10.5281/zenodo.25598601](https://doi.org/10.5281/zenodo.25598601)
- **Concept DOI:** [10.5281/zenodo.25598600](https://doi.org/10.5281/zenodo.25598600)
- **Author:** TSENG, I-WEI ([ORCID 0009-0006-1781-0394](https://orcid.org/0009-0006-1781-0394))
- **Publication date:** 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **PDF:** [`paper.pdf`](paper.pdf) (208,116 bytes; MD5 `a548c92206382004ac37a2157a675b4b`)
- **Keywords:** coaxial line, minimum attenuation, optimum radius ratio, characteristic impedance, skin effect, internal impedance, Bessel functions, propagation constant, low-frequency limit, analytical optimization

## Summary

Within an idealized model of a coaxial line with a solid inner conductor, an infinitely thick outer conductor of the same conductivity and a lossless dielectric, this preprint evaluates the attenuation constant from the propagation constant built with the Bessel-function internal impedances of both conductors and derives the radius ratio \(x = b/a\) that minimizes that attenuation. All results are analytical or CPU-based Python models; no cable fabrication, attenuation measurement, or hardware validation is claimed.

### Theorem 1 — Stationarity condition \(x\ln x\,(R R_x - 2 L_x M) = M S\)

Let \(S = \sqrt{R^2 + 4L^2}\) and \(M = S - 2L > 0\). Every stationary point of the scaled attenuation \(\hat\alpha\) in \(x > 1\) satisfies
\[
x\ln x\,(R R_x - 2 L_x M) = M S,
\]
where \(R\) and \(L\) are the scaled series resistance and inductance. A stationary point of the approximate objective \(R/\ln x\) satisfies \(x\ln x\, R_x = R\).

### Corollary 1 — Classical DC and high-frequency conditions

If \(R\) is proportional to \(1/a^2 = x^2/b^2\) and independent of frequency, the approximate stationarity condition gives \(\ln x = 1/2\). If \(R\) is proportional to \(1/a + 1/b = (x+1)/b\), it gives \(\ln x = 1 + 1/x\).

### Theorem 2 — Low- and high-frequency limits

For the model of this paper, the minimizer \(x^*(\nu)\) of \(\hat\alpha\) satisfies \(x^*(\nu) \to \sqrt{e}\) as \(\nu \to 0\) and \(x^*(\nu) \to x_\infty = 3.591121\) as \(\nu \to \infty\), where \(\nu = b/\delta\). The low-frequency ratio \(\sqrt{e} = 1.648721\) corresponds to an air-line impedance of about \(29.98\,\Omega\), and the high-frequency ratio corresponds to about \(76.65\,\Omega\).

### Theorem 3 — Asymptotic expansions

As \(\nu \to 0\),
\[
x^*(\nu) = \sqrt{e} + \frac{\nu^2}{8\sqrt{e}}(4\ln\nu + \pi - 2\ln 2 - 1 + 4\gamma_E) + o(\nu^2),
\]
where \(\gamma_E\) is the Euler–Mascheroni constant. As \(\nu \to \infty\),
\[
x^*(\nu) = x_\infty - \frac{8.243637}{\nu} + \frac{25.294292}{\nu^2} + O(\nu^{-3}).
\]
The minimizing ratio is non-monotone in \(\nu\): it decreases from \(\sqrt{e}\) to a minimum of \(1.603828\) at \(\nu = 0.842738\), returns to \(\sqrt{e}\) near \(\nu = 1.535\), and then rises toward \(3.5911\) with a small local maximum and local minimum near \(\nu = 9.26\) and \(\nu = 10.88\). Uniqueness of the stationary point is asserted only numerically, from a scan of the stationarity residual.

For an illustrative copper line with outer radius \(5\,\mathrm{mm}\), solving the stationarity condition gives \(x^* = 1.6038\) at \(124.1\,\mathrm{Hz}\) and \(x^* = 3.5111\) at \(1.747\,\mathrm{MHz}\), where the classical high-frequency ratio raises the attenuation by \(44.62\%\) and \(0.0205\%\), respectively. At the minimum-ratio point, a ratio of \(0.75\) times the optimum raises the attenuation by \(19.32\%\) within the idealized model.

## Abstract

In coaxial lines the classical high-frequency design for minimum conductor attenuation places the radius ratio b/a near 3.591, but at low frequency the conductor resistance approaches the DC value and the attenuation constant is no longer proportional to the series resistance divided by the external characteristic impedance. Within a model of a coaxial line with a solid inner conductor, an infinitely thick outer conductor of the same conductivity and a lossless dielectric, this work evaluates the attenuation constant from the propagation constant built with the Bessel-function internal impedances of both conductors. Evaluating the derivative with respect to the ratio x=b/a gives a stationarity condition that involves the series resistance, the series inductance and the derivative of the inner-conductor impedance. In the low-frequency limit the minimizing ratio tends to √e=1.6487, corresponding to an air-line impedance of about 29.98 Ω, while in the high-frequency limit it tends to 3.5911, about 76.65 Ω. The minimizing ratio is non-monotone in the normalized outer radius ν=b/δ: it decreases from √e to a minimum of about 1.6038 near ν=0.843 and then rises, with a small local maximum and local minimum near ν=9.26 and ν=10.88, toward 3.5911. Solving the stationarity condition for an illustrative copper line with outer radius 5 mm gives x*=1.6038 at 124.1 Hz and x*=3.5111 at 1.747 MHz, where the classical high-frequency ratio raises the attenuation by 44.62% and 0.0205%, respectively. Examining departures from the optimum at the minimum-ratio point shows that a ratio of 0.75 times the optimum raises the attenuation by 19.32% within the idealized model. Numerical checks with direct bounded minimization, the stationarity residual, an independent scan for stationary points and the limiting expansions confirm the computed optima and the asymptotic coefficients to the stated tolerances. Given the idealization of an infinitely thick outer conductor, a lossless dielectric, equal conductor conductivities and the neglect of dielectric loss and higher-order modes, these relations describe the frequency dependence of the minimum-attenuation radius ratio of this model rather than a design rule for practical cables.

## Disclosure

All derivations and numerical verifications are based on an idealized CPU-only Python model of a coaxial line with Bessel-function internal impedances and the full propagation constant; no cable fabrication, attenuation measurement, or hardware validation is claimed. Code and data are available from the author on request.

## Citation

TSENG, I-WEI. *Analytical Frequency-Dependent Radius-Ratio Optimum of a Coaxial Line for Minimum Attenuation*. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25598601](https://doi.org/10.5281/zenodo.25598601)
