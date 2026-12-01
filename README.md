# Single-Etch Damage-Aware Dielectric Metasurfaces for High-Power Circular Flat-Top Beam Shaping

**Ongoing research · 
c-Si pillar metasurfaces on sapphire at λ = 1064 nm

**Author:** Muhammad Zohaib Majeed.

---

## 📄 Documents
- **[Progress Report (PDF)](Single-etch_report.pdf)**
- **[Presentation Slides (PDF)](project_ppt.pdf)**

## Overview
Metasurface beam shapers for high-power lasers fail first where the structure concentrates the
optical field. This project designs the metasurface so those hot spots are avoided from the start.

Earlier work on 1D silicon fins (Paper 1) showed that meta-atoms giving the *same phase* can differ
greatly in internal field, so choosing among them lowers the worst-case field. That approach needed
2–4 etch depths. **This project asks whether in-plane shape freedom at a single etch depth can replace
etch-depth freedom**, which would make fabrication much simpler.

## Main Results
- **Same phase, different field:** at one height (675 nm), pillars with the same phase differ in internal field by a median of **2.24×**, close to the 2.32× of the multi-height 1D design
- **Lower worst-case field:** a damage-aware circular flat-top design reaches a **1.4× lower worst-case field** than the best cylinder-only design (4.6 vs 6.4, intensity-weighted |E|²)
- **Fabrication robustness:** the worst field stays at **4.5–5.0 across ±5 nm of global CD bias**, where the cylinder design exceeds 200
- **Cost:** about 1% efficiency, and **no second etch** is needed
- **Trade-off:** flat-top uniformity requires CD control of about ±1 nm

Two findings shaped the method:
1. Selecting pillars by silicon field alone pushes hot spots into the air gaps, so the selector must use the worse of the Si and air-gap fields.
2. Tall c-Si pillars have narrow CD resonances, so pillars must be chosen by their worst field across a ±5 nm CD window.

## Methods
| Item | Details |
|---|---|
| Platform | Crystalline Si pillars on sapphire, period 500 nm, height 675 nm |
| Meta-atom shapes | Cylinder, square, cross, ring, hollow square (C4-symmetric) |
| Solver | Self-written 2D RCWA (Fourier modal method) in Python (NumPy/SciPy), with normal-vector Fourier factorisation and wall-normal field reconstruction |
| Validation | Agrees with the Airy formula and an independent 1D RCWA to 10⁻⁹; energy conserved to 10⁻¹³ |
| Library | 617 pillars × 2 heights |
| Damage metrics | 99th-percentile \|E\|² in Si and in air gaps, absorbed power density |
| Device test | Gaussian → circular flat-top, 1 mm aperture (2000 × 2000 pillars) |
| Robustness | CD bias ±5/±10 nm, sidewall angle, height error, polarisation, random per-pillar CD (Monte Carlo) |

## Status
Phases 0–4 (solver, height selection, library, degeneracy test, design, robustness) are complete.
Next steps: independent validation (Lumerical FDTD, supercell simulations, COMSOL thermal, Zemax)
and manuscript preparation.

## Files
- `report.pdf`: progress report
- `slides.pdf`: presentation slides
- `README.md`: this page

## Contact
Muhammad Zohaib Majeed · zohaib.majeed@live.com · [LinkedIn](https://linkedin.com/in/muhammad-zohaib-majeed)

---
© 2026 Muhammad Zohaib Majeed. All rights reserved. Results are preliminary and have not yet been peer reviewed.
