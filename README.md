<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn `[WIP, Work In Progress]`

**An open-source, contract-first, multi-paradigm modular synthesizer architecture with optional FPGA math acceleration, native/emulated classic synth ecosystems, and expandable hardware emulation slots.**

> **Project Status:** `[WIP, Work In Progress]` — Currently in **Phase 0 (Documentation-First & Contract-First Architecture Skeleton)**. No unverified placeholder DSP or RTL code is committed before mathematical specifications, boundary schemas (`spec/`), and verification oracles pass Gates G1–G5.

---

## 1. Engineering Vision

**TesseraSyn** (*tessera*: modular interlocking tile; *syn*: synthesis) is a hardware-agnostic, real-time polyphonic synthesis and sound-design workstation architecture. Conceptually, it combines the plug-and-play multi-engine versatility of modular open synth appliances (interoperating with **Zynthian** / LV2 ecosystems and hosting **Gearmulator** LLE engines on 64-bit targets) with the tightly integrated multi-part performance architecture of flagship workstations (multi-part layers/splits, macro/Super-Knob morphing, and unified FX/spatial routing), built on two architectural pillars:

1. **Multi-Paradigm Deterministic Synthesis Core (`crates/`):** A `#![no_std]`, `#![forbid(unsafe_code)]`, zero-allocation Rust DSP core hosting plug-and-play synthesis engines — **PCM/Multisample (ASRC)**, **Virtual Analog (VA/ZDF/WDF/ADAA)**, **FM/PM**, **Wavetable & Pitch-Synchronous Cycle Morphing**, **Physical Modeling (Modal & Banded Waveguides)**, and **Granular** — alongside a shared **Spatial, Reverb, Dynamics & Leveling Bus** (reusing layered primitives such as `rtfft-rs` / `TimeLessFFT` and `rtconv-simd`) and optional Layer 3 bridges for 64-bit LLE emulators (`dsp56300/gearmulator`, `musicastudio/FSVR`, `musicastudio/VOP3`, selected `MAME` audio cores) and LV2/CLAP plugin ecosystems.
2. **Dual-Mode Expandable FPGA Fabric (`rtl/`):**
   * **Mode A — Optional Math Acceleration:** On powerful native targets (e.g., ARM64 NEON, x86-64 AVX2/AVX-512), engines execute natively via portable SIMD (`fearless_simd`). On constrained MCUs or extreme polyphony workloads, heavy arithmetic primitives (polyphase/Farrow resampling, C-slowed TDM SVF banks, CORDIC/FM operator arrays, FDN delay tanks) can be transparently offloaded to one or more FPGAs over the same `spec/` contract — generated via **Amaranth HDL (Python)** from `>128-bit` Python/Julia quantized manifests (`spec/dsp-coeff-manifest.schema.json`) inside a fixed **SystemVerilog** shell (`ADR-0011`).
   * **Mode B — Expandable Classic Synthesizer Emulation Slots:** Additional FPGA boards plug into a synchronized TDM + CSR backplane to run clean-room or GPL-3.0-compatible RTL cores (`jotego/jt12`, `jt51`, `jtopl`, `ijor/fx68k`, `J-Core`, and the planned `YSS236`/`VOP3` core per [`ADR-0010`](docs/adr/0010-yss236-vop3-mode-b-fpga-architecture.md)) executing user-supplied firmware/ROMs loaded at runtime (**zero proprietary ROMs or firmware are distributed in this repository**), mixed natively into TesseraSyn's multi-part rig and spatial effects bus.

---

## 2. Five-Layer Ports & Adapters Topology

```text
Layer 1: Machine-Checkable Contracts (spec/) [Apache-2.0]
         TargetCapability, EngineManifest, PerformanceRig, DspCoeffManifest, ControlPacket (.proto), SynthFabricCSR (.rdl)
                                    │
Layer 2: Pure Portable Core & Synthesis Engines (crates/synth-*) [GPL-3.0-or-later]
         #![no_std], #![forbid(unsafe_code)], no_alloc callbacks, SoA SIMD, passivity-bounded DSP
                                    │
Layer 3: Execution Adapters, Emulator/Plugin Bridges & Drivers (crates/driver-*, targets/*) [GPL-3.0-or-later]
         Native CPU/SIMD dispatch vs. Optional FPGA Offload; Gearmulator/FSVR/VOP3/LV2 bridges on 64-bit;
         DMA/Cache/RTOS/TDM/I2S/ALSA/AAudio adapters
                                    │
Layer 4: Vendor-Neutral Gateware & Silicon Adapters (rtl/core/, rtl/bridges/, rtl/targets/*) [GPL-3.0-or-later]
         Amaranth Mode A DSP datapaths + IEEE 1800 SystemVerilog shell (AXI4-S, Gray CDC, CSR, TDM, Mode B)
                                    │
Layer 5: Verification, >128-bit Oracles & Hardware (sim/ [GPL-3.0-or-later], hardware/ [CERN-OHL-S-2.0])
         Amaranth sim, Verilator, Cocotb, SVA/SymbiYosys, >128-bit quantized-input oracles, BMOA, A/A benches
```

---

## 3. Initial Targets (Phase P0) & Portability Matrix

| Priority | Target | Role in TesseraSyn | Key Hardware Invariants |
| :---: | :--- | :--- | :--- |
| **P0** | **ESP32-P4 rev 1.3** (`targets/esp32p4-idf`) | Embedded master controller, UI/MIDI/network, native DSP + SPI/QSPI/I2S/TDM FPGA master | ESP-IDF (`CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`, RV32IMAFC + 128-bit PIE + FPU); 64 B cache-line-aligned GDMA buffers (`Clean+DSB` TX, pre+post `Invalidate+DSB` RX). |
| **P0** | **Motorola Moto G8 (`rav`)** (`targets/moto-g8-rav`) | High-capacity portable native workstation + 64-bit Gearmulator/FSVR/VOP3/LV2 host + optional FPGA host | Qualcomm Snapdragon 665 (AArch64 NEON, 32× V-regs, ~3.56 GiB RAM); native SoA multi-engine polyphony, 64-bit LLE hosting, and decoupled 100–500 Hz neural control thread via SPSC. |
| **P0** | **AMD/Xilinx Artix-7 `XC7A50T-FGG484`** (`rtl/targets/xilinx_colorlight_i9plus_xc7a50t`) | Primary FPGA math accelerator & first classic hardware emulation slot (`YSS236`, `fx68k`, `jt*`) | 120× `DSP48E1` (native signed `25×18` + 48-bit acc), 75× 36 Kb BRAM, 5× `MMCME2_ADV`, 25 MHz osc (`K4`); Vivado + `openXC7`. |
| **P0** | **Host Simulator** (`targets/host-sim`) | Deterministic offline audio harness, golden oracle runner & A/A benchmark driver | Core-pinned Fisher-Yates A/A rounds, BCa 95% CI, per-call tail latency (`p50..max`), ASan/UBSan/Miri. |
| **P1** | **Lattice ECP5** (`lattice_icesugar_pro_v1_3_dock`), **Gowin GW5A** (`gowin_tang_primer_25k`), **STM32** (`stm32-embassy`), **Linux SBC** (`linux-sbc`), **ADI SHARC** (`sharc-cces`) | Multi-vendor FPGA/MCU/DSP portability targets mirroring OpenStrata | Same `rtl/core/` and `crates/synth-*` logic; SHARC+ hardware cards also provide a physical TDM daughterboard path for native SHARC DSP workloads. |
| **P2** | **Generic Xilinx 7-Series** (`xilinx_7series`), **Altera/Intel Cyclone** (`altera_cyclone`), **Desktop Plugin** (`desktop-plugin`) | Extended FPGA & CLAP/LV2/VST3 host/plugin adapters | Thin FFI/wrapper layer over `synth-core` (interoperable with Zynthian LV2). |

---

## 4. Repository Layout

```text
TesseraSyn/
├── README.md                                       # Project entry point [WIP]
├── LEGAL.md                                        # Clean-room emulation boundary, incompatible-license guard & safety
├── LICENSING.md                                    # Strong copyleft policy (GPL-3.0-or-later / CERN-OHL-S-2.0 / Apache-2.0)
├── REUSE.toml                                      # Machine-readable SPDX mapping per path
├── CONTRIBUTING.md                                 # 5 engineering gates, 150–400 LOC budget, contract workflow
├── NOTICE                                          # Attribution and third-party provenance notices
├── spec/                                           # [Apache-2.0] Authoritative contracts (JSON Schema, Protobuf, SystemRDL)
├── docs/
│   ├── adr/                                        # [Apache-2.0] Architecture Decision Records (ADR-0001..0011)
│   ├── architecture/                               # [Apache-2.0] Overview, contracts, variants/invariants, risks, glossary
│   ├── dsp/                                        # [Apache-2.0] Synthesis engines & FX/spatial/dynamics research specs
│   ├── literature/                                 # [Apache-2.0] Scoping review (arXiv, SciSpace, Lacuna, IEEE/DAFx/JASA)
│   └── references/                                 # [Apache-2.0] Verified bibliography, hardware dossiers, toolchains & ecosystem
│       ├── bibliography.md                         # Complete verified international, preprint & normative bibliography
│       ├── boards-and-hardware-docs.md             # XC7A50T, ESP32-P4 rev 1.3, Moto G8 rav, codecs, ECP5, GW5A, SHARC, SBCs
│       ├── languages-and-toolchains.md             # Rust, SystemVerilog, Amaranth, SystemRDL, FuseSoC, Vivado/openXC7, audits
│       └── reusable-ecosystem.md                   # Crates, C/C++ DSP, Gearmulator, FSVR, VOP3, Zynthian, RTL cores, PLG/SHARC
├── crates/                                         # [GPL-3.0-or-later] #![no_std] #![forbid(unsafe_code)] Rust core, engines & bridges
├── rtl/                                            # [GPL-3.0-or-later] Multi-vendor gateware (Amaranth Mode A + SystemVerilog shell/Mode B)
│   ├── core/                                       # Vendor-neutral Mode A accel/ (Amaranth) & Mode B classic_shell/ (SystemVerilog)
│   ├── bridges/                                    # SystemVerilog SPI/QSPI/AXIL CSR, Cummings Gray CDC FIFO, TDM & Philips I2S
│   └── targets/                                    # XC7A50T (P0), ECP5 iCESugar-Pro, Gowin Primer 25K, generic 7-Series, Cyclone
├── targets/                                        # [GPL-3.0-or-later] Thin firmware/OS execution adapters (P0/P1/P2)
├── sim/                                            # [GPL-3.0-or-later] Amaranth sim, Verilator, Cocotb, SymbiYosys & >128-bit oracles
├── hardware/                                       # [CERN-OHL-S-2.0] Schematics, BOM (PCM5102A/PCM1808), TDM backplane
└── .github/                                        # [Apache-2.0] Planned CI verification gates (REUSE, schemas, LOC, RTL, oracles)
```

---

## 5. Mandatory Engineering Gates (Pre-Code)

Every synthesis engine, RTL module, or runtime adapter must pass five blocking gates (see [CONTRIBUTING.md](CONTRIBUTING.md)):

| Gate | Requirement |
| :--- | :--- |
| **G1 — Contract & Math Spec** | Schemas in `spec/` frozen before code; transfer functions $H(z)$, iteration bound $T_\infty$, sample/clock rates ($f_s, f_{\text{clk}}$), phase convention, and $Q_{m.n}$ formats declared. |
| **G2 — Stability, Passivity & Bit-Growth** | Energy passivity ($E_{n+1} \le E_n$) under modulation, branchless ADAA cancellation guards, exact accumulator bit-growth, convergent rounding (*half-to-even*), symmetric saturation, and portable subnormal guards. |
| **G3 — RT Isolation, CDC & Coherency** | `no_alloc`/lock-free audio callbacks, `Acquire`/`Release` SPSC rings, cache-line-aligned DMA, Gray Async FIFOs / `ASYNC_REG` synchronizers on every CDC, and closed RDC/STA without global `set_false_path`. |
| **G4 — Portability & WCET Budget** | 0 vendor primitives in `rtl/core/`, 0 inner-loop panic edges / vector spills / scalar `libm` calls in `llvm-objdump`, static stack ceiling, and explicit separation of empirical histograms from static WCET proofs. |
| **G5 — `>128-Bit` Oracles, 0-LSB RTL & BMOA** | `0 LSB` RTL parity vs. fixed-point golden model; `>128-bit` quantized-input ($x_q$) oracle checks; BMOA (`<B, M, O>`) numerical attribution across 5 stress families; AES17-2020 / ITU-R BS.1770-5 compliance; Fisher-Yates A/A benchmarks. |

---

## 6. Documentation Index

| Document | Scope |
| :--- | :--- |
| [Legal Boundaries](LEGAL.md) & [Licensing Policy](LICENSING.md) | Clean-room emulation boundaries, acoustic/electrical safety, strong-copyleft Option A SPDX map |
| [Architecture Overview](docs/architecture/overview.md) | 5-layer dependency matrix, native vs. FPGA topologies, DMA/cache coherency, hybrid gateware |
| [Contracts & Interfaces](docs/architecture/contracts-and-interfaces.md) | Contract-first boundary registry (`B1–B7`), CSR map, `SynthError` semantics, 7-step change protocol |
| [Variants & Invariants](docs/architecture/variants-and-invariants.md) | Formal variability matrix (V1–V8) and non-negotiable engineering invariants (I1–I7) |
| [Limitations & Risks](docs/architecture/limitations-and-risks.md) | Silicon, thermal, WCET, hybrid HDL packing, ASIC coverage, and licensing boundaries |
| [Ubiquitous Glossary](docs/architecture/glossary.md) | Canonical vocabulary, SI/audio units, $Q_{m.n}$ formats, and cross-language naming conventions |
| [Synthesis Engines Research](docs/dsp/synthesis-engines-research.md) | PCM/ASRC, VA/ZDF/WDF/ADAA, FM/PM, Wavetable/Cycle Morphing, Modal/Waveguide, Granular |
| [FX, Spatial, Dynamics & Leveling Research](docs/dsp/fx-spatial-dynamics-leveling-research.md) | NUPOLS, Unilossless/Differentiable FDN, FVN, AllRAD/MagLS, Giannoulis, 4× True-Peak, BS.1770-5 |
| [YSS236 (`VOP3`) Mode B FPGA Architecture (`ADR-0010`)](docs/adr/0010-yss236-vop3-mode-b-fpga-architecture.md) | `98.304 MHz` 4-cycle pipeline, `Q8.16` datapath, `XC7A50T` DSP48E1/BRAM/MMCM budget & atomic CSR window |
| [Hybrid Amaranth + SystemVerilog Gateware (`ADR-0011`)](docs/adr/0011-hybrid-amaranth-systemverilog-gateware.md) | Amaranth Mode A DSP datapaths (`amaranth.lib.wiring`) under fixed SystemVerilog shells & CDC |
| [Literature Review](docs/literature/literature-review.md) | Scoping review with evidence extraction & confidence grading across arXiv, SciSpace, Lacuna, IEEE/DAFx/JASA |
| [Complete Bibliography](docs/references/bibliography.md) | Verified international, preprint (`[Preprint]`), normative, and shared OpenStrata references |
| [Boards & Hardware Dossier](docs/references/boards-and-hardware-docs.md) | Datasheet-verified specs, pinouts, rail voltages, codecs & bring-up checklists for every target |
| [Languages & Toolchains](docs/references/languages-and-toolchains.md) | Language subsets, crates, Amaranth/SystemVerilog EDA flows (Vivado, `openXC7`, OSS CAD), formal & codegen audits |
| [Reusable Ecosystem, PLG & SHARC Catalog](docs/references/reusable-ecosystem.md) | Crates, C/C++ DSP libraries, Gearmulator, FSVR, VOP3, Zynthian, MAME, Amaranth/RTL cores, Yamaha PLG & Nord SHARC feasibility |
