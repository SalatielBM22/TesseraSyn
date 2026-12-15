<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/` — Layer 2 & 3 Rust Workspace Skeleton `[WIP]`

* **License:** `GPL-3.0-or-later` (`SPDX-License-Identifier: GPL-3.0-or-later`; see `LICENSING.md` / `REUSE.toml` / `ADR-0009`).
* **Layer 2 Invariants:** All `synth-*` crates enforce `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` audio callbacks, and the 150–400 LOC target file budget (`CONTRIBUTING.md`).
* **Layer 3 Bridges:** Optional C/C++ emulator, plugin, UI, and patch-catalog bridges (`bridge-gearmulator`, `bridge-fsvr`, `bridge-vop3`, `bridge-lv2`, `ui-hollow`, `patch-catalog-synp`) reside strictly at Layer 3 so MCU targets (`ESP32-P4`, `STM32`) never pull `std` or FFI dependencies.

## Crate Map

| Crate | License | Layer | Role |
| :--- | :---: | :---: | :--- |
| [`synth-contract/`](synth-contract/README.md) | `GPL-3.0-or-later` | L1/L2 | Validated types derived from `spec/` (`Apache-2.0`), branded newtypes (`Hz`, `Cents`, `SlotId`), `#[non_exhaustive]` `SynthError` |
| [`synth-core/`](synth-core/README.md) | `GPL-3.0-or-later` | L2 | 16-part `PerformanceRig`, voice allocator, Super-Knob/XY macro matrix, atomic Mute-Swap transitions, capability planner |
| [`driver-fpga-accel/`](driver-fpga-accel/README.md) | `GPL-3.0-or-later` | L3 | Transport-agnostic Mode A math offload driver over generated `synth-fabric-csr.rdl` register maps |
| [`driver-fpga-classic-shell/`](driver-fpga-classic-shell/README.md) | `GPL-3.0-or-later` | L3 | Clean-room Mode B classic slot discovery, user ROM window loader, atomic `VOP3` CSR window, and timestamped MIDI/TDM bridge |
| [`synth-resampler/`](synth-resampler/README.md) | `GPL-3.0-or-later` | L2 | Hybrid Polyphase + Minimax Modified/Transposed Farrow ASRC (`< -140 dB` imaging) & Unser B-splines |
| [`synth-engine-pcm/`](synth-engine-pcm/README.md) | `GPL-3.0-or-later` | L2 | Multi-layer PCM/multisample engine (`.sf2` parsing informed by `rustysynth`) over `synth-resampler` |
| [`synth-engine-va/`](synth-engine-va/README.md) | `GPL-3.0-or-later` | L2 | PolyBLEP/3rd-order B-spline, PolyBLAMP, Cytomic/TPT SVF, ZDF Ladder (fixed-iter NR), MNA WDF (`chowdsp_wdf` refs), branchless ADAA1/2 |
| [`synth-engine-fm/`](synth-engine-fm/README.md) | `GPL-3.0-or-later` | L2 | Thru-zero 6–8 operator PM/FM (`u32` phase, SLEEF-style Estrin FMA transcendentals, `.syx`/DX7 HLE informed by `dexed`/`msfa`, 8+8 formant concepts informed by `FSVR`) |
| [`synth-engine-wavetable/`](synth-engine-wavetable/README.md) | `GPL-3.0-or-later` | L2 | Bandlimited mip-mapped wavetables + pitch-synchronous single-cycle XY morphing (decoupled attack transient) |
| [`synth-engine-physical/`](synth-engine-physical/README.md) | `GPL-3.0-or-later` | L2 | Passive heterogeneous exciter–resonator–radiation graphs (modal banks + waveguides; `pichenettes/eurorack` refs) |
| [`synth-engine-granular/`](synth-engine-granular/README.md) | `GPL-3.0-or-later` | L2 | COLA/NOLA dual-window grain clouds coupled to `synth-resampler` in cross-voice SoA SIMD |
| [`synth-fx-spatial/`](synth-fx-spatial/README.md) | `GPL-3.0-or-later` | L2 | Reuses `rtfft-rs`/`rtconv-simd` (NUPOLS `clearance > 0`), unilossless FDN, FVN, AllRAD/MagLS, Giannoulis, 4× TP limiter, BS.1770-5 |
| [`synth-neural-ctrl/`](synth-neural-ctrl/README.md) | `GPL-3.0-or-later` | L3 | Optional decoupled 100–500 Hz neural control plane feeding `ControlPacket` SPSC queue with deterministic overrun fallback |
| [`bridge-gearmulator/`](bridge-gearmulator/README.md) *(opt., 64-bit)* | `GPL-3.0-only` *(upstream)* | L3 | Optional 64-bit FFI bridge hosting `dsp56300/gearmulator` (Nord Lead 2X, Virus, microQ, JP-8000) behind `EngineManifest` |
| [`bridge-fsvr/`](bridge-fsvr/README.md) *(opt., host/ARM64)* | `GPL-3.0` *(upstream)* | L3 | Optional Layer 3 bridge hosting `musicastudio/FSVR` (Yamaha FS1R 8+8 FM/formant + `Fseq`; user-supplied ROM extraction only; scalar/NEON handling on `Moto G8 rav`) |
| [`bridge-vop3/`](bridge-vop3/README.md) *(opt., host/ARM64)* | `BSD-3-Clause` *(upstream)* | L3 | Optional Layer 3 bridge hosting `musicastudio/VOP3` (Yamaha `YSS236` DSP for AN1x/PLG150-AN/FS1R/EX5; also serves as golden oracle for future Mode B RTL) |
| [`bridge-lv2/`](bridge-lv2/README.md) *(opt., Linux/ARM64)* | `GPL-3.0-or-later` | L3 | Optional LV2/Zynthian-ecosystem plugin host adapter for `linux-sbc` and `moto-g8-rav` |
| [`ui-hollow/`](ui-hollow/README.md) *(opt., Layer 3)* | `GPL-3.0` *(upstream)* | L3 | Optional portable data-driven GUI adapter informed by `musicastudio/Hollow` (JSON layouts + PNG art + software renderer) |
| [`patch-catalog-synp/`](patch-catalog-synp/README.md) *(opt., Layer 3)* | `MIT` *(upstream)* | L3 | Optional searchable SQLite multi-synth patch catalog adapter informed by `WouterVanNifterick/synp` |
