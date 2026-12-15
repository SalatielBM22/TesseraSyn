<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-contract/` — Layer 1/2 Canonical Vocabulary, Newtypes & Errors `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly zero OS/HAL/allocator dependencies.
* **Authoritative Sources:** Derived directly from [`spec/`](../../spec/README.md) (`target-capability.schema.json`, `engine-manifest.schema.json`, `performance-rig.schema.json`, `control-packet.proto`, `synth-fabric-csr.rdl`).

## Planned Responsibilities

* Validated physical and domain newtypes (`Hz`, `Cents`, `GainDb`, `PartIndex(0..15)`, `SlotId(0..15)`, `SampleRateHz`, `BlockFrames`).
* Canonical `#[non_exhaustive]` `SynthError` enum implementing `core::error::Error` (distinguishing caller/schema errors, transient RT/bus faults, and hardware/contract mismatches).
* Minimal versioned port traits (`SynthEngine`, `ResamplerOp`, `FpgaAccelPort`, `ClassicSlotPort`, `ControlQueueRx`) and plan-tagged handle types (`UnorderedSpectrum<F>`).
* Boundary-only ("parse, don't validate") decoders for `ControlPacket` and validated rig/manifest descriptors.
