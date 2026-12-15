<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn `[WIP, Work In Progress]`

**TesseraSyn** is an open-source, documentation-first, contract-first, multi-paradigm modular synthesizer architecture designed as a hardware-agnostic workstation ("Super Workstation") spanning embedded microcontrollers, mobile/desktop SIMD CPUs, dedicated SHARC DSPs, and expandable FPGAs.

> **Status:** `[WIP, Work In Progress]` — Phase 0 (Architecture, Contracts, ADRs, Literature Review, and Verification Gates). No production DSP/RTL binaries are claimed complete until all five engineering gates pass.

---

## 1. Core Architectural Vision

TesseraSyn separates **deterministic synthesis physics** from **host compute topology**:

1. **Multi-Paradigm Plug-and-Play Engines:** First-class support for multi-layer PCM/multisample (with high-SFDR ASRC), Virtual Analog (PolyBLEP/PolyBLAMP, TPT/Cytomic SVF, ZDF ladders, WDF, ADAA), Thru-Zero FM/PM, Wavetable & pitch-synchronous single-cycle morphing, Physical Modeling (modal banks, waveguides, exciter-resonator graphs), and Granular synthesis — unified behind a single fallible `#![no_std]` engine contract (`spec/engine-manifest.schema.json`).
2. **Optional FPGA Mathematical Acceleration:** When targeting high-throughput CPUs (e.g., AArch64 NEON, x86-64 AVX2/AVX-512), all engines execute natively in cross-voice SoA SIMD (`#![forbid(unsafe_code)]`). On resource-constrained hosts or extreme polyphony/oversampling workloads, the capability router transparently offloads math-intensive primitives (polyphase+Farrow resampling, C-slowed SVF cascades, CORDIC/FM banks, FDN delay tanks) to an attached FPGA over a SystemRDL + AXI4-Stream/TDM bus.
3. **Expandable Multi-FPGA Classic Hardware Emulation Slots:** Additional FPGA boards attach to a synchronized multi-slot TDM backplane using a fixed SystemVerilog shell (`rtl/core/classic_shell/`). Each slot hosts clean-room RTL hardware recreations capable of executing user-supplied original instrument firmware/ROM images in cycle-accurate lockstep with the host mixer and spatial FX bus. **Zero proprietary ROMs or firmware binaries are distributed in this repository** (see [`LEGAL.md`](LEGAL.md)).
4. **Decoupled DDSP & Neural Control Boundary:** Strict DDSP (differentiable parameter extraction, FDN/modal fitting) runs offline, while optional neural control policies run exclusively on a low-rate control thread (100–500 Hz) feeding bounded packets via lock-free SPSC ring buffers to the deterministic hard-real-time audio callback.

---

## 2. Target Hardware Matrix

### Phase P0 (Primary Bring-Up Targets)
| Target | Directory | Role | Primary Execution Model |
| :--- | :--- | :--- | :--- |
| **ESP32-P4 (rev 1.3)** | `targets/esp32p4-idf/` | Embedded workstation controller, MIDI/UI/network, native DSP + SPI/QSPI/I2S/TDM master | ESP-IDF (`RV32IMAFC` + PIE 128-bit + FPU), cache-aligned GDMA ping-pong, zero-alloc audio ISR |
| **Motorola Moto G8 (`rav`)** | `targets/moto-g8-rav/` | Portable high-capacity workstation host (Snapdragon 665, AArch64 NEON, ~3.56 GiB RAM) | Native SoA NEON (`fearless_simd`), large PCM banks, decoupled 100–500 Hz control plane, optional FPGA host |
| **AMD/Xilinx Artix-7 (`XC7A50T-FGG484`)** | `rtl/targets/xilinx_colorlight_i9plus_xc7a50t/` | First FPGA math-offload accelerator and first expandable classic hardware slot | `120 × DSP48E1` (25×18 native), `75 × 36 Kb` BRAM, Vivado STA + optional `openXC7` FOSS flow |
| **Host Simulator** | `targets/host-sim/` | Deterministic offline bench, WAV render, A/A benchmarking, Verilator/Cocotb co-sim | Native x86-64/ARM64 CLI with `>128-bit` oracle harnesses |

### Phase P1 / P2 (Portability Matrix — Mirrors OpenStrata)
* **FPGAs:** Lattice ECP5 (`rtl/targets/lattice_icesugar_pro_v1_3_dock/`), Gowin GW5A (`rtl/targets/gowin_tang_primer_25k/`), generic Xilinx 7-Series (`rtl/targets/xilinx_7series/`), Altera/Intel Cyclone (`rtl/targets/altera_cyclone/`).
* **MCUs / SBCs / DSPs:** Linux RT SBCs (`targets/linux-sbc/` — Orange Pi RV2 / CIX / Rockchip), STM32 Cortex-M (`targets/stm32-embassy/` — RTIC / dedicated interrupt executor), ADI SHARC/SHARC+ (`targets/sharc-cces/` — PM/DM bank isolation, PEx/PEy SIMD, SPORT).

---

## 3. Repository Topology

```text
TesseraSyn/
├── README.md                                       # [WIP] Project overview, hardware matrix, gates
├── LICENSING.md                                    # Stratified SPDX policy (MPL-2.0 / CERN-OHL-W-2.0 / Apache-2.0)
├── REUSE.toml                                      # Machine-readable SPDX mapping per path
├── LICENSE-APACHE                                  # Apache-2.0 canonical license text
├── NOTICE                                          # Attribution and third-party provenance notices
├── LEGAL.md                                        # Clean-room emulation policy, electrical/acoustic safety
├── CONTRIBUTING.md                                 # Contract-first workflow, file budgets, 5 mandatory gates
├── spec/                                           # Authoritative machine-checkable contracts (JSON Schema, Proto, SystemRDL)
├── docs/
│   ├── adr/                                        # Architecture Decision Records (ADR-0001 through ADR-0008)
│   ├── architecture/                               # Overview, contracts, variants/invariants, risks, glossary
│   ├── dsp/                                        # Synthesis engines, resampling, spatial/FX/dynamics research
│   ├── literature/                                 # Scoping literature review (arXiv, SciSpace, IEEE/ACM/DAFx/JAES)
│   └── references/                                 # Complete verified bibliography
├── crates/                                         # Pure Rust #![no_std] + #![forbid(unsafe_code)] layers
│   ├── synth-contract/                             # Validated contract types & fallible error taxonomy (Apache-2.0)
│   ├── synth-core/                                 # Multi-part rig, voice allocator, macro/XY router, mute-swap (Apache-2.0)
│   ├── synth-dsp/                                  # Shared VA/FM/WT/Physical/Granular safe-SIMD DSP kernels (MPL-2.0)
│   ├── synth-resampler/                            # Polyphase + Modified/Transposed Farrow ASRC & B-splines (MPL-2.0)
│   ├── synth-fx-spatial/                           # NUPOLS (rtconv-simd), FDN, FVN, AllRAD/MagLS, dynamics, BS.1770-5 (MPL-2.0)
│   ├── synth-neural-ctrl/                          # Decoupled 100-500 Hz neural/DDSP control bridge (MPL-2.0)
│   ├── driver-fpga-accel/                          # Transparent CPU <-> FPGA math offload driver (Apache-2.0)
│   └── driver-fpga-classic-shell/                  # Multi-slot TDM discovery, bitstream/ROM loader, MIDI bridge (Apache-2.0)
├── rtl/                                            # Vendor-neutral SystemVerilog core/ + thin target adapters (CERN-OHL-W-2.0)
│   ├── core/                                       # Portable math accelerators and clean-room classic shell
│   ├── bridges/                                    # AXI4-Stream, Gray Async FIFO (CDC), SystemRDL CSR, Multi-Slot TDM, I2S
│   └── targets/                                    # XC7A50T (P0), ECP5 iCESugar-Pro, Gowin Primer 25K, 7-Series, Cyclone
├── targets/                                        # Thin OS/bare-metal adapters (ESP32-P4, Moto G8 rav, host-sim, SBC, STM32, SHARC)
├── sim/                                            # Verilator, Cocotb, SymbiYosys/SVA, >128-bit oracles & BMOA harnesses
├── hardware/                                       # DAC/ADC schematics (PCM5102A/PCM1808), multi-FPGA TDM backplane BOMs
└── .github/                                        # Planned CI verification gates (SPDX/REUSE, schema lint, LOC budget)
```

---

## 4. Five Mandatory Engineering Gates

No implementation PR may bypass the five gates documented in [`CONTRIBUTING.md`](CONTRIBUTING.md):

1. **G1 — Contract & Mathematical Specification:** Authoritative `spec/` artifacts closed; $H(z)$, $T_\infty$, $f_s$, $f_{\text{clk}}$, $Q_{m.n}$ bit-growth, and STFT/phase conventions locked.
2. **G2 — Stability, Passivity & Numerical Hygiene:** Time-varying passivity ($E_{n+1} \le E_n$), branchless ADAA midpoint guard (`|dx| < eps`), convergent round-half-to-even, symmetric saturation (zero wrap-around), TPDF dither, and portable denormal guards.
3. **G3 — Real-Time Isolation, CDC & Coherency:** Zero heap allocation and zero locks in audio callbacks; `Acquire`/`Release` SPSC rings; cache-line-aligned DMA (`Clean+DSB` TX, pre+post `Invalidate+DSB` RX); Gray Async FIFOs / 2-FF `ASYNC_REG` for all FPGA CDC/RDC.
4. **G4 — Portability, Safe-SIMD & WCET Accounting:** Zero vendor primitives in `rtl/core/`; `#![forbid(unsafe_code)]` with `0` spills and `0` scalar `libm` calls in hot loops; static stack bounds; strict separation of empirical latency percentiles (`p50..max`) from formal static WCET proofs.
5. **G5 — Bit-Exact RTL, `>128-Bit` Oracles & BMOA:** `0 LSB` parity between RTL and fixed-point models; `f64`/fixed-point certified against `>128-bit` oracles over exact quantized inputs $x_q$; BMOA (`<B, M, O>`) numerical attribution separate from Fisher-Yates interleaved A/A performance benchmarks.

---

## 5. Documentation Index

| Document | Scope |
| :--- | :--- |
| [Architecture Overview](docs/architecture/overview.md) | Five-layer Ports & Adapters topology, native vs. FPGA offload, multi-slot TDM |
| [Contracts & Interfaces](docs/architecture/contracts-and-interfaces.md) | Authoritative `spec/` schemas, ABI rules, Hyrum's Law & error semantics |
| [Variants & Invariants](docs/architecture/variants-and-invariants.md) | Non-negotiable engineering invariants across Rust, RTL, RTOS, and DDSP |
| [Limitations & Risks](docs/architecture/limitations-and-risks.md) | Hardware bottlenecks, thermal/WCET risks, FPGA resource ceilings, licensing risks |
| [Glossary](docs/architecture/glossary.md) | Single ubiquitous vocabulary across specs, crates, RTL, and docs |
| [Synthesis & FX DSP Research](docs/dsp/synthesis-and-fx-research.md) | Mathematical foundations for all synthesis engines, ASRC, spatialization, and dynamics |
| [Literature Review](docs/literature/literature-review.md) | Structured scoping review across arXiv, SciSpace, IEEE/ACM/DAFx/JAES, and OpenStrata |
| [Complete Bibliography](docs/references/bibliography.md) | Verified arXiv preprints, SciSpace links, peer-reviewed papers, and standards |
| [Licensing Policy](LICENSING.md) & [Legal Notice](LEGAL.md) | Stratified SPDX map (`MPL-2.0` / `CERN-OHL-W-2.0` / `Apache-2.0`) and clean-room rules |
