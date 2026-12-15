<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contracts and Interfaces (`spec/`)

TesseraSyn enforces **Contract-First** collaboration across every boundary where Rust, C/C++, Python/Julia oracles, Amaranth DSP generators, host UIs, or SystemVerilog gateware communicate.

## 1. Authoritative Boundary Matrix

| Boundary | Authoritative Artifact | Producer(s) | Consumer(s) | Verification Rule |
| :--- | :--- | :--- | :--- | :--- |
| **Target Capabilities** | `spec/target-capability.schema.json` | Board/Target adapters (`targets/*`) | `synth-core` planner | Validated at startup (`prepare()`) to decide native CPU vs. FPGA offload. |
| **Plug-and-Play Engines** | `spec/engine-manifest.schema.json` | Synthesis engine crates & FPGA shells | `synth-core` registry & UI | Declares paradigm, phase accumulator type, anti-aliasing tier, latency, and slew bounds. |
| **Multi-Part Performance Rig** | `spec/performance-rig.schema.json` | Preset loader / UI / DDSP offline tools | `synth-core` scene graph | Parsed once at boundary into validated structs; deployed via atomic mute-swap. |
| **DSP Coefficient & VLSI Manifest** | `spec/dsp-coeff-manifest.schema.json` | `sim/oracles/` (`Python/mpmath` & `Julia/BigFloat` `>128-bit`) | `rtl/core/accel/` Amaranth Mode A generators (`ADR-0011`) & `sim/cocotb/` `0 LSB` scoreboards | Fail-loud consumer audit: dual SHA-256 (`payloadSha256`, `tapsBinarySha256`), exact $Q_{m.n}$ bounds, recalculated $L_1$-norm bit-growth, Parhi folding ($D_F \ge 0$) / C-slowing proofs, and zero silent re-quantization (shared with `OpenStrata`). |
| **Real-Time Control Plane** | `spec/control-packet.proto` | MIDI 2.0/MPE, UI macros, 100–500 Hz neural controller | Audio callback via SPSC | Fixed-size binary frames; `Acquire`/`Release` ordering; deterministic `overrun_fallback`. |
| **FPGA Control & Status** | `spec/synth-fabric-csr.rdl` | Host CSR driver (`driver-fpga-*`) | FPGA shell (`rtl/bridges/`) | PeakRDL / codegen generates both Rust register maps and SystemVerilog CSR decoders. |

## 2. Interface Design Invariants

* **Parse, Don't Validate:** Untrusted inputs (`.json` rigs, DSP coefficient manifests, MIDI streams, SPI frames, user ROM headers) are parsed once at the system boundary into validated newtypes (`Hz`, `Cents`, `GainDb`, `PartIndex`, `SlotId`) returning `Result<_, SynthError>` (`#[non_exhaustive]`). Internal DSP kernels never panic on caller errors, and Amaranth generators fail loudly before elaboration on any manifest invariant mismatch.
* **One-Version Additive Evolution:** Contracts evolve by adding optional fields or new enum variants — never by silently renaming fields, changing physical units, or shifting existing SystemRDL register offsets.
* **Idempotent Atomic Scene & IR Transitions:** Scene switches carry monotonic `idempotency_seq` identifiers; duplicate retries are no-ops, and live audio swaps execute through pre-allocated double buffers (*Mute-Swap*) or Wefers 3-bin frequency-domain crossfades.
* **Zero Implicit Cross-Plan Mixing:** Spectrum, wavetable, and voice-pool handles are type-tagged by sample rate, block size, and backend plan so mismatched buffers fail at compile time or boundary `prepare()`.
