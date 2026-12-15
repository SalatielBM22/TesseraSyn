<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-core/` — Layer 2 Multi-Part Rig, Voice Allocator & Capability Planner `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` inside audio callbacks (`process_block`).
* **Specification:** Governed by [`ADR-0002`](../../docs/adr/0002-contract-first-plug-and-play-engine-abi-and-capability-routing.md) and [`docs/architecture/overview.md`](../../docs/architecture/overview.md).

## Planned Responsibilities

* 16-part `PerformanceRig` scene graph with note/velocity zone splits, layers, and per-part FX send routing.
* Deterministic voice allocator with bounded voice-stealing policy and pre-allocated SoA voice arenas initialized exclusively in `prepare()`.
* Super-Knob & 2D XY macro modulation router applying mandatory slew-rate bounds (`max_slew_per_sec`) and energy-passivity guards.
* Idempotent, click-free atomic scene switching (**Mute-Swap**) with `idempotencyKey` conflict detection (`SynthError::IdempotencyConflict`).
* Startup capability router inspecting `TargetCapabilityProfile` to resolve `AUTO` bindings cleanly between native CPU SIMD and optional FPGA Mode A/B slots.
