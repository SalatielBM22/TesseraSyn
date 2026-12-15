<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-engine-granular/` — Layer 2 Bandlimited COLA/NOLA Granular Engine `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc`, cross-voice SoA SIMD (`fearless_simd`).
* **Research Specification:** [`docs/dsp/synthesis-engines-research.md`](../../docs/dsp/synthesis-engines-research.md) §6.

## Planned Responsibilities

* High-density grain cloud synthesis enforcing **COLA/NOLA** window overlap invariants (Hann / Blackman-Harris / Tukey) with dual synthesis normalization to prevent amplitude-modulation ripple.
* Delegates per-grain fractional pitch transposition to `synth-resampler` (Modified/Transposed Farrow) in SoA SIMD lanes (`W` concurrent grains) with bounded voice-stealing WCET.
* Complements pitch-synchronous cycle morphing for stochastic, percussive, and dense textural layers.
