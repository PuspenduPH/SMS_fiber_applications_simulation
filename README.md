# Strain and Temperature Sensing in SMS Fiber Structures

> **A Python-based numerical reproduction of selected results from:**
> *Tripathi et al., "Strain and Temperature Sensing Characteristics of Single-Mode–Multimode–Single-Mode Structures"*

---

## Overview

This project reproduces Figures 1–4 of the base paper using Python, covering:

- **SMS fiber geometry** and modal coupling
- **Fractional modal power** distribution across guided modes
- **Temperature and strain sensing** transmission spectra
- **Dopant-dependent spectral shifts** (red vs. blue) for different fiber core materials
- **Spectral-shift reversal** near the critical wavelength (~0.925 µm, GeO₂-doped fiber)

All simulations are implemented in a clean, OOP-based `SMSFiber` class with scipy-powered numerical integration and Sellmeier dispersion models.

---

## Structure

```
SMS Fiber Structure Sensing/
├── sms_final.ipynb          # Full simulation notebook (code + narrative)
├── figures/                 # Generated output figures
│   ├── fiber diagram.jpeg
│   ├── fig2_modal_power.png
│   ├── fig3a_temperature_sensing.png
│   ├── fig3b_strain_sensing.png
│   ├── fig3cd_sensing_comparison.png
│   └── fig4_spectral_shift_reversal.png
├── report.pdf               # Full project report (theory + results + discussion)
├── code_report.pdf          # Code-focused report (implementation details)
└── README.md
```

---

## Theory

### SMS Structure & Output Power

An SMS fiber splices a **multimode fiber (MMF)** section between two **single-mode fibers (SMFs)**. Light from the lead-in SMF excites symmetric LP₀ₘ modes in the MMF. These modes interfere at the output splice, producing a wavelength-dependent transmission:

$$P_{SM} = \left|\sum_{m=0}^{M} a_m^2 \exp\left[i(\beta_0 - \beta_m)L\right]\right|^2$$

### Modal Fields & Excitation Coefficients

The SMF fundamental mode is approximated by a **Gaussian**:

$$\Psi_S(r) = \sqrt{\frac{2}{\pi}}\frac{1}{w_S}\exp\!\left(-\frac{r^2}{w_S^2}\right), \quad w_S = a_S\!\left(0.65 + \frac{1.619}{V_S^{3/2}} + \frac{2.879}{V_S^6}\right)$$

MMF modes use **Laguerre–Gaussian** fields:

$$\Psi_m(r) = \sqrt{\frac{2}{\pi}}\frac{1}{w_M}L_m\!\left(\frac{2r^2}{w_M^2}\right)\exp\!\left(-\frac{r^2}{w_M^2}\right), \quad w_M = a_M\sqrt{\frac{2}{V_M}}$$

Excitation coefficients are computed via the overlap integral:

$$a_m = 2\pi\int_0^{\infty} \Psi_S(r)\,\Psi_m(r)\,r\,dr$$

### Propagation Constants (Parabolic-Index MMF)

$$\beta_m = k_0 n_{co}\left[1 - \frac{2(2m+1)\sqrt{2\Delta}}{k_0 a_M n_{co}}\right]^{1/2}$$

### Sensing: Phase Shift Under Perturbation

**Temperature sensing** — thermal expansion + thermo-optic effect:

$$\phi_m(T) = (\beta_0 - \beta_m)(L - l) + (\tilde{\beta}_0 - \tilde{\beta}_m)\,l\,(1 + \alpha_T\Delta T)$$

**Strain sensing** — elongation + photoelastic effect:

$$\phi_m(\varepsilon) = (\beta_0 - \beta_m)(L - l) + (\tilde{\beta}_0 - \tilde{\beta}_m)\,l\,(1 + \varepsilon)$$

### Sellmeier Dispersion & Dopant Interpolation

Refractive index is modelled with the **three-term Sellmeier equation**:

$$n^2(\lambda) - 1 = \sum_{j=1}^{3} \frac{A_j\lambda^2}{\lambda^2 - B_j^2}$$

Coefficients for GeO₂-doped silica are linearly interpolated by mole fraction $x$:

$$A_j(x) = A_j^{\mathrm{SiO_2}} + x\bigl(A_j^{\mathrm{GeO_2}} - A_j^{\mathrm{SiO_2}}\bigr)$$

| Material | $A_1$ | $A_2$ | $A_3$ | $B_1$ (µm) | $B_2$ (µm) | $B_3$ (µm) |
|---|---|---|---|---|---|---|
| Pure SiO₂ (cladding) | 0.6961663 | 0.4079426 | 0.8974794 | 0.0684043 | 0.1162414 | 9.896161 |
| 3.1% GeO₂ (SMF core) | 0.7028554 | 0.4146307 | 0.8974540 | 0.0727723 | 0.1143085 | 9.896161 |
| 13.5% GeO₂ (MMF core) | 0.73454395 | 0.4271083 | 0.8210340 | 0.0869769 | 0.1119519 | 10.48654 |

---

## Key Simulation Parameters

| Parameter | Value | Description |
|---|---|---|
| $a_M$ | 31.25 µm | MMF core radius |
| $a_S$ | 4.1 µm (sensing), 2.0 µm (modal) | SMF core radius |
| $x_{\mathrm{MMF}}$ | 13.5 mol% | GeO₂ fraction, MMF core |
| $x_{\mathrm{SMF}}$ | 3.1 mol% | GeO₂ fraction, SMF core |
| $L$ | 42 cm | Total MMF length |
| $l$ | 30 cm | Perturbed section length |
| $\alpha_T$ | 5 × 10⁻⁷ °C⁻¹ | Thermal expansion coefficient |
| $dn/dT$ (core) | 1.222 × 10⁻⁵ °C⁻¹ | Thermo-optic coeff., GeO₂ core |
| $\alpha_\varepsilon$ (effective) | −0.22 | Photoelastic factor |

---

## Results

### Fig. 2 — Fractional Modal Power

Dominant coupling into the fundamental MMF mode (LP₀₁) across the wavelength range 700–1600 nm. Higher-order modes contribute negligibly, validating the truncated-mode approximation used in sensing simulations.

![Fractional Modal Power](figures/fig2_modal_power.png)
*Fractional power $a_m^2$ for the first four symmetric LP₀ₘ modes. LP₀₁ dominates across the full spectral range.*

---

### Fig. 3a — Temperature Sensing Spectrum

Transmission spectra for $\Delta T$ = 0, 5, 10 °C over a perturbed length of 30 cm. A **blue shift** is observed with increasing temperature in the GeO₂-doped MMF, driven by a net increase in modal phase difference.

![Temperature Sensing](figures/fig3a_temperature_sensing.png)
*Spectral shift under temperature increase (0–10 °C).*

---

### Fig. 3b — Strain Sensing Spectrum

Transmission spectra under axial strain of 111 and 222 µε. Strain elongates the fiber and modifies propagation constants via the photoelastic effect, yielding a measurable **red shift**.

![Strain Sensing](figures/fig3b_strain_sensing.png)
*Spectral shift under axial strain (111 and 222 µε).*

---

### Fig. 3c & 3d — Dopant Comparison

Comparing temperature and strain sensitivities for GeO₂-doped vs. P₂O₅-doped MMF cores. The sign and magnitude of spectral shifts differ between dopant types due to contrasting thermo-optic and photoelastic responses.

![Dopant Comparison](figures/fig3cd_sensing_comparison.png)
*Left: Temperature sensing — GeO₂ shows blue shift, P₂O₅ shows red shift. Right: Strain sensing comparison.*

---

### Fig. 4 — Spectral-Shift Reversal

For GeO₂-doped fibers, a **critical wavelength** (~0.925 µm) exists at which the sign of the spectral shift reverses. Below this wavelength the shift is red; above it the shift is blue. This arises from the dispersion crossover in Δn between core and cladding.

![Spectral Shift Reversal](figures/fig4_spectral_shift_reversal.png)
*Spectral shift direction reverses near λ ≈ 0.925 µm for GeO₂-doped MMF (temperature and strain).*

---

## Implementation Highlights

- **`SMSFiber` class** encapsulates Sellmeier dispersion, mode-field calculations, overlap integrals, and propagation constants.
- Two Sellmeier variants: *interpolated* (mole-fraction mixing, Fig. 2) and *empirical* (tabulated, Figs. 3–4).
- Numerical integration via `scipy.integrate.quad` with Laguerre polynomials from `scipy.special`.
- Figures match all key trends from the base paper (dominant LP₀₁ coupling, perturbation-induced shifts, dopant-dependent red/blue behaviour, reversal near the critical wavelength).

---

## Dependencies

```
numpy
matplotlib
scipy
```

Install with:

```bash
pip install numpy matplotlib scipy
```

---

## References

1. S. M. Tripathi, A. Kumar, R. K. Varshney, Y. B. P. Kumar, E. Marin, J.-P. Meunier, *"Strain and Temperature Sensing Characteristics of Single-Mode–Multimode–Single-Mode Structures,"* **IEEE Journal of Lightwave Technology**, 2009.

2. V. Bruckner, "To the use of Sellmeier formula," in *To the Use of Sellmeier Formula by Volkmar Bruckner*, 2020. [Online]. Available: https://api.semanticscholar.org/CorpusID:227170075

3. R. K. Gangwar, R. Min, S. Kumar, and X. Li, "GeO2 doped optical fiber plasmonic sensor for refractive index detection," *Frontiers in Physics*, vol. 9, Art. no. 707113, 2021, doi: 10.3389/fphy.2021.707113.