<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn `[WIP, Work In Progress]`

**An open-source, contract-first, multi-paradigm modular synthesizer architecture with optional FPGA math acceleration and expandable classic hardware emulation slots.**

> **Project Status:** `[WIP, Work In Progress]` — Currently in **Phase 0 (Documentation-First & Contract-First Architecture Skeleton)**. No unverified placeholder DSP or RTL code is committed before mathematical specifications, boundary schemas (`spec/`), and verification oracles pass Gates G1–G5.

---

## 1. Engineering Vision

**TesseraSyn** (*tessera*: modular interlocking tile; *syn*: synthesis) is a hardware-agnostic, real-time polyphonic synthesis and sound-design workstation architecture. Conceptually, it pursues the plug-and-play multi-engine versatility of modular Linux synth appliances (such as Zynthian) paired with the tightly integrated multi-part performance architecture of flagship workstations (such as the Yamaha Montage — multi-part layers/splits, macro/Super-Knob morphing, and unified FX/spatial routing), while eliminating monolithic host lock-in through two architectural pillars:

1. **Multi-Paradigm Deterministic Synthesis Core (`crates/`):** A `#![no_std]`, `#![forbid(unsafe_code)]`, zero-allocation Rust DSP core hosting plug-and-play synthesis engines — **PCM/Multisample (ASRC)**, **Virtual Analog (VA/ZDF/WDF/ADAA)**, **FM/PM**, **Wavetable & Pitch-Synchronous Cycle Morphing**, **Physical Modeling (Modal & Banded Waveguides)**, and **Granular** — alongside a shared **Spatial, Reverb, Dynamics & Leveling Bus** (reusing layered primitives such as `rtfft-rs` / `TimeLessFFT` and `rtconv-simd` rather than duplicating kernels).
2. **Dual-Mode Expandable FPGA Fabric (`rtl/`):**
   * **Mode A — Optional Math Acceleration:** On powerful native targets (e.g., ARM64 NEON, x86-64 AVX2/AVX-512), engines execute natively via portable SIMD (`fearless_simd`). On constrained MCUs or extreme polyphony workloads, heavy arithmetic primitives (polyphase/Farrow resampling, C-slowed TDM SVF banks, CORDIC/FM operator arrays, FDN delay tanks) can be transparently offloaded to one or more FPGAs over the same `spec/` contract.
   * **Mode B — Expandable Classic Synthesizer Emulation Slots:** Additional FPGA boards plug into a synchronized TDM + CSR backplane to run clean-room RTL recreations of classic synthesizer hardware (executing user-supplied original firmware/ROMs loaded at runtime — **zero proprietary ROMs or firmware are distributed in this repository**), mixed natively into TesseraSyn's multi-part rig and spatial effects bus.

---

## 2. Five-Layer Ports & Adapters Topology

```text
Layer 1: Machine-Checkable Contracts (spec/)
         TargetCapability, EngineManifest, PerformanceRig, ControlPacket (.proto), SynthFabricCSR (.rdl)
                                    │
Layer 2: Pure Portable Core & Synthesis Engines (crates/synth-*)
         #![no_std], #![forbid(unsafe_code)], no_alloc callbacks, SoA SIMD, passivity-bounded DSP
                                    │
Layer 3: Execution Adapters & Drivers (crates/driver-*, targets/*)
         Native CPU/SIMD dispatch vs. Optional FPGA Offload; DMA/Cache/RTOS/TDM/I2S/ALSA/AAudio bridges
                                    │
Layer 4: Vendor-Neutral Gateware & Silicon Adapters (rtl/core/, rtl/bridges/, rtl/targets/*)
         IEEE 1800 SystemVerilog (AXI4-Stream + Gray CDC + SystemRDL CSR + TDM) + thin board wrappers
                                    │
Layer 5: Verification, >128-bit Oracles & Hardware (sim/, hardware/)
         Verilator, Cocotb, SVA/SymbiYosys, >128-bit quantized-input oracles, BMOA, A/A benches, KiCad/BOM
```

---

## 3. Initial Targets (Phase P0) & Portability Matrix

| Priority | Target | Role in TesseraSyn | Key Hardware Invariants |
| :---: | :--- | :--- | :--- |
| **P0** | **ESP32-P4 rev 1.3** (`targets/esp32p4-idf`) | Embedded master controller, UI/MIDI/network, native DSP + SPI/QSPI/I2S/TDM FPGA master | ESP-IDF (RV32IMAFC + 128-bit PIE + FPU); 64 B cache-line-aligned GDMA buffers (`Clean+DSB` TX, pre+post `Invalidate+DSB` RX). |
| **P0** | **Motorola Moto G8 (`rav`)** (`targets/moto-g8-rav`) | High-capacity portable native workstation + optional FPGA host | Qualcomm Snapdragon 665 (AArch64 NEON, 32× V-regs, ~3.56 GiB RAM); native SoA multi-engine polyphony + decoupled 100–500 Hz neural control thread via SPSC. |
| **P0** | **AMD/Xilinx Artix-7 `XC7A50T-FGG484`** (`rtl/targets/xilinx_colorlight_i9plus_xc7a50t`) | Primary FPGA math accelerator & first classic hardware emulation slot | 120× `DSP48E1` (native signed `25×18` + 48-bit acc), 75× 36 Kb BRAM, 5× `MMCME2_ADV`, 25 MHz osc (`K4`); Vivado + `openXC7`. |
| **P0** | **Host Simulator** (`targets/host-sim`) | Deterministic offline audio harness, golden oracle runner & A/A benchmark driver | Core-pinned Fisher-Yates A/A rounds, BCa 95% CI, per-call tail latency (`p50..max`), ASan/UBSan/Miri. |
| **P1** | **Lattice ECP5** (`lattice_icesugar_pro_v1_3_dock`), **Gowin GW5A** (`gowin_tang_primer_25k`), **STM32** (`stm32-embassy`), **Linux SBC** (`linux-sbc`), **ADI SHARC** (`sharc-cces`) | Multi-vendor FPGA/MCU/DSP portability targets mirroring OpenStrata | Same `rtl/core/` and `crates/synth-*` binaries/logic; only thin silicon/board adapters vary. |
| **P2** | **Altera/Intel Cyclone** (`altera_cyclone`), **Desktop Plugin** (`desktop-plugin`) | Extended FPGA & CLAP/VST3 host adapters | Thin FFI/wrapper layer over `synth-core`. |

---

## 4. Repository Layout

```text
TesseraSyn/
├── README.md                                       # Project entry point [WIP]
├── LEGAL.md                                        # Clean-room emulation boundary, acoustic safety & liability
├── LICENSING.md                                    # Stratified licensing (MPL-2.0 / CERN-OHL-W-2.0 / Apache-2.0)
├── REUSE.toml                                      # Machine-readable SPDX mapping per path
├── CONTRIBUTING.md                                 # 5 engineering gates, 150–400 LOC budget, contract workflow
├── NOTICE                                          # Apache-2.0 attribution notice
├── spec/                                           # [Apache-2.0] Authoritative contracts (JSON Schema, Protobuf, SystemRDL)
├── docs/
│   ├── adr/                                        # [Apache-2.0] Architecture Decision Records (ADR-0001..0008)
│   ├── architecture/                               # [Apache-2.0] Overview, contracts, variants/invariants, risks, glossary
│   ├── dsp/                                        # [Apache-2.0] Synthesis engines & FX/spatial/dynamics research specs
│   ├── literature/                                 # [Apache-2.0] Scoping review (arXiv, SciSpace, Lacuna, IEEE/DAFx/JASA)
│   └── references/                                 # [Apache-2.0] Complete verified bibliography
├── crates/                                         # [Apache-2.0 / MPL-2.0] #![no_std] #![forbid(unsafe_code)] Rust core & engines
├── rtl/                                            # [CERN-OHL-W-2.0] Multi-vendor SystemVerilog gateware (core, bridges, targets)
├── targets/                                        # [MPL-2.0] Thin firmware/OS execution adapters
├── sim/                                            # [MPL-2.0 / CERN-OHL-W-2.0] Verilator, Cocotb, SymbiYosys & >128-bit oracles
└── hardware/                                       # [CERN-OHL-W-2.0] Schematics, BOM (PCM5102A/PCM1808), TDM backplane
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
| [Architecture Overview](docs/architecture/overview.md) | 5-layer system topology, data/control planes, native vs. FPGA execution paths |
| [Contracts & Interfaces](docs/architecture/contracts-and-interfaces.md) | Contract-first boundary artifacts (`spec/`), one-version rule, atomic mute-swap |
| [Variants & Invariants](docs/architecture/variants-and-invariants.md) | Formal variability matrix (V1–V8) and non-negotiable engineering invariants (I1–I7) |
| [Limitations & Risks](docs/architecture/limitations-and-risks.md) | Known thermal, latency, quantization, memory, and clean-room boundaries |
| [Glossary](docs/architecture/glossary.md) | Single ubiquitous vocabulary shared across Rust, SystemVerilog, C, and docs |
| [Synthesis Engines Research](docs/dsp/synthesis-engines-research.md) | PCM/ASRC, VA/ZDF/WDF/ADAA, FM/PM, Wavetable/Cycle Morphing, Modal/Waveguide, Granular |
| [FX, Spatial, Dynamics & Leveling Research](docs/dsp/fx-spatial-dynamics-leveling-research.md) | NUPOLS, Unilossless/Differentiable FDN, FVN, AllRAD/MagLS, Giannoulis, 4× True-Peak, BS.1770-5 |
| [Literature Review](docs/literature/literature-review.md) | Structured scoping review across arXiv, SciSpace, Lacuna Research Search, IEEE/ACM/JASA/DAFx |
| [Complete Bibliography](docs/references/bibliography.md) | Verified international, preprint (`[Preprint]`), normative, and shared OpenStrata references |
| [Licensing Policy](LICENSING.md) & [Legal Boundaries](LEGAL.md) | Stratified SPDX map (`MPL-2.0` / `CERN-OHL-W-2.0` / `Apache-2.0`) and clean-room hardware policy |
