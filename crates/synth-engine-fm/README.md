<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-engine-fm/` — Layer 2 Thru-Zero Multi-Operator FM / PM Engine `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc`, cross-voice SoA SIMD (`fearless_simd`).
* **Research Specification:** [`docs/dsp/synthesis-engines-research.md`](../../docs/dsp/synthesis-engines-research.md) §3.

## Planned Responsibilities

* 6-to-8+ operator arbitrary routing matrix using **thru-zero Phase Modulation (PM)**, drift-free `u32` phase accumulators, and passivity-bounded self-feedback.
* Branchless SLEEF-style Cody-Waite range reduction + Estrin FMA minimax transcendentals (`<= 1 ULP` tuning tier, `<= 3.5 ULP` oscillator tier; `0` scalar `libm` calls in hot loops).
* DX7 / `PLG150-DX` `.syx` cartridge HLE informed by `asb2m10/dexed` (`msfa`, `GPL-3.0-or-later`) and 8+8 voiced/unvoiced formant + `Fseq` architecture informed by `musicastudio/FSVR` (`GPL-3.0`), plus offline DDX7 / DiffMoog DDSP preset import.
