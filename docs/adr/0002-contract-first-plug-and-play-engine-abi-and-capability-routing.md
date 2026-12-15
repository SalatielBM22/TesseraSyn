<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0002: Contract-First Plug-and-Play Engine ABI and Capability Routing

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** Hyrum's Law; King (*Parse, Don't Validate*, 2019); `spec/engine-manifest.schema.json`; `spec/target-capability.schema.json`; `spec/performance-rig.schema.json`.

## Context

TesseraSyn must host heterogeneous synthesis paradigms (PCM, VA, FM, Wavetable/Cycle Morph, Physical Modeling, Granular, and Classic FPGA Emulation Slots) in a workstation-style 16-part rig while allowing the exact same performance patch to run either 100% natively on a high-compute CPU (`Moto G8 rav` / Desktop) or partially accelerated on FPGA hardware (`ESP32-P4` + `XC7A50T`).

## Decision

1. **Machine-Checkable Boundary Artifacts:** `spec/engine-manifest.schema.json`, `spec/target-capability.schema.json`, `spec/performance-rig.schema.json`, and `spec/control-packet.proto` are authoritative. Implementation code is derived from or validated against `spec/`.
2. **Parse at Boundaries, Trust Inside the Audio Callback:** All untrusted inputs (presets, MIDI 2.0/MPE streams, host RPCs, SPI packets) are validated at boundary parsers into strongly typed newtypes (`Hz`, `Cents`, `SlotId`, `PartIndex`) returning fallible `Result<_, SynthError>`. Inside `process_block()`, internal contracts are already verified — zero defensive panics or allocations occur.
3. **One-Version Additive Evolution:** Schemas evolve strictly via additive optional fields to protect downstream engines and presets from breaking changes.
4. **Idempotent Atomic Scene Swaps:** Performance rig changes and impulse-response swaps use sequence-numbered, idempotent `SceneSwapCommand` packets executed via double-buffered **Mute-Swap** or Wefers 3-bin spectral crossfades.
5. **Capability-Driven Backend Dispatch:** `synth-core` inspects `TargetCapabilityProfile` at `prepare()` time to bind each part to `native_simd_*`, `fpga_math_offload`, or `fpga_classic_slot` without changing higher-level modulation or mixing semantics.

## Consequences

* New synthesis engines plug into the rig without modifying `synth-core`.
* Hardware acceleration remains strictly transparent and optional whenever native compute meets the real-time deadline.
