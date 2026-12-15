<!-- SPDX-License-Identifier: Apache-2.0 -->

# Limitations, Engineering Risks & Mitigations `[WIP]`

Documenting hard physical, computational, and legal ceilings upfront prevents overpromising and guides target-specific tuning.

## 1. Compute, Memory & Polyphony Ceilings

| Target | Primary Constraint | Engineering Mitigation |
| :--- | :--- | :--- |
| **ESP32-P4 rev 1.3** | Limited internal SRAM (~768 KB) and external PSRAM bandwidth/latency compared to mobile LPDDR4X; RV32IMAFC + PIE 128-bit throughput limits simultaneous heavy VA/FDN/PCM polyphony. | Keep RT voice state and DMA buffers in internal SRAM/TCM; stream large PCM banks carefully or offload heavy math primitives (Farrow ASRC, C-slowed SVF, FM) to `XC7A50T` via Mode A. |
| **Motorola Moto G8 (`rav`)** | ~3.56 GiB total RAM (shared with OS/runtime) risks OOM on multi-gigabyte uncompressed sample libraries; Android/Linux scheduler jitter and thermal DVFS throttling affect tail latency (`p99.9`). | Stream/cap PCM pool via `TargetCapabilityProfile.memoryBudget`; pin RT audio thread to performance cores; keep `KB` tuned for AArch64 NEON 32 V-regs; use A/A benchmarks with thermal cooldown. |
| **Artix-7 `XC7A50T`** | `120 × DSP48E1` and `2.7 Mb` (`337.5 KB`) BRAM cannot hold multi-megabyte PCM sample ROMs internally without external SDRAM/HyperRAM/DDR3 or host streaming. | Use BRAM for wavetables, Farrow coefficients, FDN delay segments, and classic-slot scratchpad; stream large PCM/ROM data from external board DRAM or host bus. |

## 2. FPGA Timing, Multi-Board Clocking & Board Revision Drift

* **Multi-FPGA Wordclock Skew:** Cascading multiple FPGA boards on a TDM backplane without a unified star-routed `MCLK`/`BCLK`/`LRCLK` causes slip and audible clicks. One node (either host codec or designated FPGA `MMCM` master via `TDM_MASTER_EN`) must own the master audio clock domain, while all control buses cross via Gray Async FIFOs.
* **Colorlight / Muse Lab Revision Drift:** Board revisions (e.g., `i9+ v6.1` `XC7A50T` vs. `i5 v7.0` `BG381` vs. `iCESugar-Pro` `BG256`) place oscillators (`K4` vs. `P3` vs. `P6`) and bank voltages on incompatible pins. Physical silkscreen verification against upstream pinouts is mandatory prior to generating bitstreams.

## 3. DSP & Synthesis Algorithmic Trade-Offs

* **ADAA Latency & HF Attenuation:** ADAA1 introduces a `0.5`-sample group delay and slight HF roll-off near Nyquist; ADAA2 introduces `1.0`-sample delay. For bright lead tones or extreme distortion, pair ADAA1 with `2×` oversampling.
* **Pitch-Synchronous Cycle Morphing Limits:** Single-cycle morphing (UltraWave-style) excels on periodic/quasi-periodic harmonic timbres with separated attack transients, but cannot represent strongly inharmonic percussion or dense stochastic textures without pairing a parallel noise/modal or granular layer.
* **DDSP / Neural Control Bounds:** Neural parameter estimators exhibit finite statistical error floors (`10^-2` to `10^-5`) and can produce abrupt out-of-distribution parameter jumps; mandatory slew-rate clamping, energy passivity checks, and deterministic `FallbackAction` guard live playback.

## 4. Legal & Clean-Room Risks (See `LEGAL.md`)

* **Classic Hardware Emulation:** Emulating vintage synthesizer architectures requires strict clean-room discipline. Contributors must never submit proprietary ROMs, disassembled firmware listings, or GPL-licensed emulator source code into TesseraSyn.
