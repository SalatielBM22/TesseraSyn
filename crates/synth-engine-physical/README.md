<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-engine-physical/` — Layer 2 Passive Physical Modeling Engine `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc`, SoA SIMD (`fearless_simd`).
* **Research Specification:** [`docs/dsp/synthesis-engines-research.md`](../../docs/dsp/synthesis-engines-research.md) §5.

## Planned Responsibilities

* Heterogeneous **exciter–resonator–radiation** graphs combining physical exciters (bow, pluck, strike, reed/air-jet) with physically appropriate resonators: **modal banks** (plates, membranes, bells; informed by `pichenettes/eurorack` `MIT` and offline DMSP `arXiv:2407.05516`) and **1D / banded digital waveguides** (strings, bores, bars).
* Global time-varying energy passivity ($E_{n+1} \le E_n$ under zero excitation), smooth state crossfading on topology switches, and portable subnormal protection in every recursive feedback loop.
* Serves as the deterministic physical-modeling HLE path for wind/reed instruments (`PLG150-VL` / `VL70-m` class) and offline DDSP-fitted modal presets.
