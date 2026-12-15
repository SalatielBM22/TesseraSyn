<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-engine-wavetable/` — Layer 2 Mip-Mapped Wavetable & Pitch-Synchronous Cycle Morphing Engine `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc`, cross-voice SoA SIMD (`fearless_simd`).
* **Research Specification:** [`docs/dsp/synthesis-engines-research.md`](../../docs/dsp/synthesis-engines-research.md) §4.

## Planned Responsibilities

* Bandlimited octave/half-octave mip-mapped wavetable playback indexed by `u32` modular phase with cubic/Farrow intra-table interpolation and click-free inter-frame morphing.
* **Pitch-Synchronous Cycle Morphing** (UltraWave-class / Differentiable Wavetable Synthesis, Shan et al. 2022): scans normalized single-cycle frames with decoupled $f_0(t)$ pitch trajectory, $A(t)$ amplitude envelope, and separated attack transient across 2D **Note × Velocity XY** grids.
* Consumes compact offline-extracted deterministic wavetable dictionaries (zero live neural inference inside Layer 2 audio callbacks).
