<!-- SPDX-License-Identifier: Apache-2.0 -->

# Limitations, Engineering Risks & Mitigations `[WIP]`

Documenting hard physical, computational, and legal ceilings upfront prevents overpromising and guides target-specific tuning.

## 1. Compute, Memory & Polyphony Ceilings

| Target | Primary Constraint | Engineering Mitigation |
| :--- | :--- | :--- |
| **ESP32-P4 rev 1.3** | Limited internal SRAM (~768 KB) and external PSRAM bandwidth/latency compared to mobile LPDDR4X; 32-bit RV32IMAFC + PIE cannot run 64-bit `Gearmulator` JIT or heavy C++ x86-oriented bridges directly. | Keep RT voice state and DMA buffers in internal SRAM/TCM; offload heavy math primitives (Farrow ASRC, C-slowed SVF, FM) to `XC7A50T` via Mode A and classic synths to Mode B FPGA slots or native HLE engines. |
| **Motorola Moto G8 (`rav`)** | ~3.56 GiB total RAM (shared with OS/runtime) risks OOM on multi-gigabyte uncompressed sample libraries; Android/Linux scheduler jitter and thermal DVFS throttling affect tail latency (`p99.9`); upstream C++ bridges like `FSVR` (`AVX2`/`SSE2`/scalar) and `VOP3` (`AsmJit`) require AArch64/NEON verification or interpreter/scalar fallback. | Stream/cap PCM pool via `TargetCapabilityProfile.memoryBudget`; pin RT audio thread to performance cores; keep `KB` tuned for AArch64 NEON 32 V-regs; verify NEON or interpreter fallbacks for C++ bridges; use A/A benchmarks with thermal cooldown. |
| **Artix-7 `XC7A50T`** | `120 × DSP48E1` and `2.7 Mb` (`337.5 KB`) BRAM cannot hold multi-megabyte PCM sample ROMs internally without external SDRAM/HyperRAM/DDR3 or host streaming, nor fit a complete modern 40-bit VLIW SHARC+ soft-core. | Use BRAM for wavetables, Farrow coefficients, FDN delay segments, and Mode B 68k/FM/`YSS236` scratchpads; pair physical SHARC+ daughterboards on the TDM backplane for native SHARC workloads (`targets/sharc-cces/`). |

## 2. FPGA Timing, Multi-Board Clocking & Board Revision Drift

* **Multi-FPGA Wordclock Skew:** Cascading multiple FPGA boards on a TDM backplane without a unified star-routed `MCLK`/`BCLK`/`LRCLK` causes slip and audible clicks. One node (either host codec or designated FPGA `MMCM` master via `TDM_MASTER_EN`) must own the master audio clock domain, while all control buses cross via Gray Async FIFOs.
* **Colorlight / Muse Lab Revision Drift:** Board revisions (e.g., `i9+ v6.1` `XC7A50T` vs. `i5 v7.0` `BG381` vs. `iCESugar-Pro` `BG256`) place oscillators (`K4` vs. `P3` vs. `P6`) and bank voltages on incompatible pins. Physical silkscreen verification against upstream pinouts is mandatory prior to generating bitstreams.

## 3. DSP, Emulation & Synthesis Algorithmic Trade-Offs

* **ADAA Latency & HF Attenuation:** ADAA1 introduces a `0.5`-sample group delay and slight HF roll-off near Nyquist; ADAA2 introduces `1.0`-sample delay. For bright lead tones or extreme distortion, pair ADAA1 with `2×` oversampling.
* **Pitch-Synchronous Cycle Morphing Limits:** Single-cycle morphing excels on periodic/quasi-periodic harmonic timbres with separated attack transients, but cannot represent strongly inharmonic percussion or dense stochastic textures without pairing a parallel noise/modal or granular layer.
* **Classic ASIC Coverage & SHARC+ Emulation Limits:** While the Yamaha **`YSS236` (`VOP3`)** synthesis DSP now has an open `BSD-3-Clause` interpreter/JIT and ISA specification (`musicastudio/VOP3`, unlocking `FS1R`, `AN1x`, `PLG150-AN`, and `EX5-AN` paths alongside `musicastudio/FSVR`), companion undocumented ASICs such as **`YSS233-F` (`MDSP`)** and **`YSS217B-F`/`XM662A00` (`DSP-V` on `PLG150-VL`)** still require HLE or further hardware reverse engineering. Likewise, modern SHARC+ software JIT emulation runs slower than real time (`docs/references/reusable-ecosystem.md`).
* **DDSP / Neural Control Bounds:** Neural parameter estimators exhibit finite statistical error floors (`10^-2` to `10^-5`) and can produce abrupt out-of-distribution parameter jumps; mandatory slew-rate clamping, energy passivity checks, and deterministic `FallbackAction` guard live playback.

## 4. Legal & Licensing Boundaries (See `LEGAL.md` & `LICENSING.md`)

* **Strong-Copyleft Compatibility (`ADR-0009`):** Under Option A (`GPL-3.0-or-later` for software/RTL, `CERN-OHL-S-2.0` for hardware, `Apache-2.0` for `spec/` & `docs/`), GPL-3.0-compatible open-source emulators, synthesis cores, UI/patch tools, and RTL cores (`Gearmulator`, `FSVR`, `VOP3`, `Hollow`, `synp`, `Zynthian`, `MAME`, `jotego/jt*`, `fx68k`) may be integrated with full attribution.
* **Strictly Prohibited Assets & Licenses:** Contributors must never commit proprietary ROMs/firmwares, factory preset/demo dumps extracted from commercial synths, `GPL-2.0-only` code, or **non-commercial / source-available** code incompatible with GPLv3 (such as `PolyForm Noncommercial 1.0.0`, e.g., `nd-matrix-1`).
