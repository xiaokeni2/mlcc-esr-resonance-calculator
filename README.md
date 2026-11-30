# MLCC ESR & Self-Resonance Calculator

A free, single-file browser tool for RF and hardware engineers: model an MLCC as its series RLC equivalent (C + ESR + ESL) and see exactly where it stops being a capacitor.

**Live tool:** https://xiaokeni2.github.io/mlcc-esr-resonance-calculator/

## Features

- **Self-resonant frequency (SRF)** from capacitance (pF) and ESL (nH): `SRF = 1/(2π√(LC))`, quick form `SRF(MHz) ≈ 5033/√(C(pF)·L(nH))`
- **Impedance vs frequency curve** (log-log SVG, 100 kHz – 10 GHz) split into three color-coded regions: capacitive (blue), ±15% resonance zone (green), inductive (amber)
- **Q factor and reactance** at any operating frequency, with capacitive/inductive polarity and quality color coding
- **Two-capacitor parallel comparison**: both series curves plus the complex-arithmetic parallel impedance `Z₁·Z₂/(Z₁+Z₂)`, with automatic detection of the anti-resonance peak between the two SRFs
- **Hover readouts** on every curve for exact frequency/impedance values
- Four one-click presets: 100 nF X7R decoupling, 10 µF X5R bulk, 10 pF C0G high-Q, 47 pF + 100 nF parallel pair

## Formulas

| Quantity | Formula |
|---|---|
| SRF | `1 / (2π√(L·C))` |
| Capacitive reactance | `X_C = 1/(2πfC)` |
| Inductive reactance | `X_L = 2πfL` |
| Series impedance | `\|Z\| = √(ESR² + (X_L − X_C)²)` |
| Q at frequency | `Q = \|X\| / ESR` |
| Parallel pair | `Z_p = Z₁·Z₂/(Z₁+Z₂)` (complex) |

## Self-test examples

| Input | Expected result |
|---|---|
| C = 100000 pF (100 nF), ESL = 0.5 nH | SRF ≈ 22.51 MHz |
| C = 10 pF, ESL = 0.35 nH | SRF ≈ 2.69 GHz |
| C = 10 µF (1e7 pF), ESL = 1.2 nH | SRF ≈ 1.45 MHz |
| 100 nF @ 1 MHz | \|Z\| ≈ 1.59 Ω, Q ≈ 53 (ESR 30 mΩ) |
| 100 nF ∥ 47 pF | anti-resonance ≈ 794 MHz, peak ≈ 75 Ω |

## Usage notes

- ESL depends on case size and mounting: 0201 ≈ 0.3–0.4 nH, 0402 ≈ 0.4–0.6 nH, 0603/0805 ≈ 0.6–1.0 nH, plus 0.2–0.5 nH from via placement.
- Class 2 dielectrics (X5R/X7R) lose 40–60% capacitance under DC bias near rated voltage; the biased SRF rises accordingly. C0G/NP0 parts are bias-free.
- The anti-resonance peak between two paralleled capacitors can leave a rail unprotected — spread capacitor decades deliberately.

Everything runs client-side; no data leaves the browser.

Manufacturer names (Murata GQM/GJM, TDK, Samsung high-Q grades) are cited as public selection references only. BRIDZA is an independent sourcing and engineering partner and states no authorized-agency relationship with any manufacturer.

© 2026 BRIDZA · [rf.bridza.com](https://rf.bridza.com/)
