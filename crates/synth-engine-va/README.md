<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-engine-va/` — Layer 2 Virtual Analog (VA / ZDF / WDF / ADAA) Engine `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc`, cross-voice SoA SIMD (`fearless_simd`).
* **Research Specification:** [`docs/dsp/synthesis-engines-research.md`](../../docs/dsp/synthesis-engines-research.md) §2 and [`ADR-0005`](../../docs/adr/0005-multi-paradigm-synthesis-engines-and-shared-fx-spatial-bus.md).

## Planned Responsibilities

* Drift-free `u32` modular phase accumulators with 2-point PolyBLEP / 4-point 3rd-order integrated B-spline ($C^0$, Välimäki et al. 2012) and PolyBLAMP ($C^1$, Esqueda et al. 2016) oscillators plus exact fractional hard sync.
* Audio-rate-stable **Cytomic / TPT Trapezoidal SVF** (coefficients bounded in `[0, 2]`), nonlinear **ZDF Moog & Diode ladders** with fixed `2–4` Newton–Raphson/Halley iteration cap (deterministic WCET), and **MNA R-type / Vector WDF** circuits (informed by `Chowdhury-DSP/chowdsp_wdf`, `BSD-3-Clause`). Direct Form II is strictly prohibited.
* **ADAA1 / ADAA2 / Stateful ADAA** waveshapers enforcing $F_1(0) = 0$ and branchless SIMD midpoint fallback $f((x_n + x_{n-1})/2)$ when $|x_n - x_{n-1}| < \epsilon$.
* Mandatory portable denormal guards, energy passivity ($E_{n+1} \le E_n$), and `0` scalar `libm` calls in hot loops.
