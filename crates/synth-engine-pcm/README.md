<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-engine-pcm/` — Layer 2 Multi-Layer PCM / Multisample Engine `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` in audio callbacks, SoA SIMD (`fearless_simd`).
* **Research Specification:** [`docs/dsp/synthesis-engines-research.md`](../../docs/dsp/synthesis-engines-research.md) §1.

## Planned Responsibilities

* Multi-layer velocity/key-zone PCM playback powered by `synth-resampler` (Polyphase + Modified/Transposed Farrow ASRC) with drift-free `u32`/`f64` fractional phase indexing.
* Click-free loop crossfading, velocity crossfades, and bounded RAM/streaming pool awareness (`TargetCapabilityProfile.nativeCompute.ramBytes` to avoid OOM on `Moto G8 rav` and `ESP32-P4`).
* Pure-Rust `.sf2` zone/generator parsing informed by `sinshu/rustysynth` (`MIT`), replacing linear interpolation with bandlimited Farrow/polyphase resampling.
