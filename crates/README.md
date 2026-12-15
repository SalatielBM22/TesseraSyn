<!-- SPDX-License-Identifier: Apache-2.0 -->

# `crates/` — Layer 2 & 3 Rust Workspace Skeleton `[WIP]`

All crates under `crates/` enforce `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` audio callbacks, and the 150–400 LOC target file budget (`CONTRIBUTING.md`).

## Stratified Crate Map

| Crate | License | Layer | Role |
| :--- | :---: | :---: | :--- |
| `synth-contract/` | `Apache-2.0` | L1/L2 | Validated types derived from `spec/`, branded newtypes (`Hz`, `Cents`, `SlotId`), `#[non_exhaustive]` `SynthError` |
| `synth-core/` | `Apache-2.0` | L2 | 16-part `PerformanceRig`, voice allocator, Super-Knob/XY macro matrix, atomic Mute-Swap transitions, capability planner |
| `driver-fpga-accel/` | `Apache-2.0` | L3 | Transport-agnostic Mode A math offload driver over generated `synth-fabric-csr.rdl` register maps |
| `driver-fpga-classic-shell/` | `Apache-2.0` | L3 | Clean-room Mode B classic slot discovery, user ROM window loader, and timestamped MIDI/TDM bridge |
| `synth-resampler/` | `MPL-2.0` | L2 | Hybrid Polyphase + Minimax Modified/Transposed Farrow ASRC (`< -140 dB` imaging) & Unser B-splines |
| `synth-engine-pcm/` | `MPL-2.0` | L2 | Multi-layer PCM/multisample engine over `synth-resampler` with click-free loop crossfades |
| `synth-engine-va/` | `MPL-2.0` | L2 | PolyBLEP/3rd-order B-spline, PolyBLAMP, Cytomic/TPT SVF, ZDF Ladder (fixed-iter NR), MNA WDF, branchless ADAA1/2 |
| `synth-engine-fm/` | `MPL-2.0` | L2 | Thru-zero 6–8 operator PM/FM with `u32` phase accumulators and SLEEF-style branchless Estrin FMA transcendentals |
| `synth-engine-wavetable/` | `MPL-2.0` | L2 | Bandlimited mip-mapped wavetables + pitch-synchronous single-cycle XY morphing (decoupled attack transient) |
| `synth-engine-physical/` | `MPL-2.0` | L2 | Passive heterogeneous exciter–resonator–radiation graphs (modal banks + optional 1D/banded waveguides) |
| `synth-engine-granular/` | `MPL-2.0` | L2 | COLA/NOLA dual-window grain clouds coupled to `synth-resampler` in cross-voice SoA SIMD |
| `synth-fx-spatial/` | `MPL-2.0` | L2 | Reuses `rtfft-rs`/`rtconv-simd` (NUPOLS `clearance > 0`), unilossless FDN, FVN, AllRAD/MagLS, Giannoulis, 4× TP limiter, BS.1770-5 |
| `synth-neural-ctrl/` | `MPL-2.0` | L3 | Optional decoupled 100–500 Hz neural control plane feeding `ControlPacket` SPSC queue with deterministic overrun fallback |

**License Dependency Law:** `Apache-2.0` crates MUST NEVER depend on `MPL-2.0` crates.
