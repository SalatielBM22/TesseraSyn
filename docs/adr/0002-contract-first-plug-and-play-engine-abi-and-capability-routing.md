<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0002: Contract-First Plug-and-Play Engine ABI and Capability Routing

* **Status:** Accepted
* **Date:** 2026-12-15

## Context

Supporting heterogeneous synthesis paradigms (PCM, VA, FM/PM, Wavetable/Single-Cycle, Physical Modeling, Granular, and FPGA Classic Hardware Slots) in a workstation rig ("Super Montage" style) risks schema drift between host UI, control plane, DSP engines, and FPGA CSRs.

## Decision

1. **Single Authoritative Artifacts:** All cross-boundary shapes are governed strictly by `spec/target-capability.schema.json`, `spec/engine-manifest.schema.json`, `spec/performance-rig.schema.json`, `spec/control-packet.proto`, and `spec/synth-fabric-csr.rdl`.
2. **Boundary-Only Validation ("Parse, Don't Validate"):** Untrusted inputs (JSON rigs, MIDI 2.0/MPE streams, user ROM descriptors, SPI/QSPI telemetry) are validated once at system edges into strongly typed `#![no_std]` newtypes (`Hz`, `Cents`, `SlotId`, `PartIndex`) returning `Result<_, SynthError>` (`#[non_exhaustive]`). Inner audio loops trust validated types with zero panics.
3. **Additive Evolution & Idempotency:** Following Hyrum's Law and the One-Version Rule, contracts evolve strictly via optional additive fields. Scene transitions (`performance-rig.schema.json`) carry a client-derived `idempotencyKey` and commit atomically via double-buffered *mute-swap* or frame-aligned bank flip (`ACCEL_BANK_CTRL`), failing loudly if an idempotency key is reused with a mismatched payload hash.
4. **Capability-Aware Engine Routing:** Each workstation part (`0..15`) declares an `executionBinding` (`AUTO`, `FORCE_NATIVE_CPU`, `PREFER_FPGA_ACCEL`, `PIN_FPGA_CLASSIC_SLOT`). The router resolves `AUTO` deterministically from `TargetCapabilityProfile` at `prepare()` time — never dynamically allocating during playback.

## Consequences

* Plug-and-play engines register uniformly regardless of whether they execute on AArch64 NEON, ESP32-P4 PIE, SHARC, or an attached `XC7A50T` FPGA.
* Adding a new synthesis engine requires only a manifest conforming to `spec/engine-manifest.schema.json` and implementing the `SynthEngine` trait without altering `synth-core`.
