<!-- SPDX-License-Identifier: Apache-2.0 -->

# Limitations, Engineering Risks & Mitigations `[WIP]`

Documenting hard physical, silicon, computational, numerical, and legal ceilings upfront prevents overpromising and guides target-specific engineering trade-offs.

---

## 1. Compute, Silicon, Memory & Real-Time Ceilings

| Target | Primary Constraint | Engineering Mitigation |
| :--- | :--- | :--- |
| **ESP32-P4 rev 1.3** | Bare-metal `esp-hal` dropped pre-v3.0 silicon (`Rev 1.3` caps at `360 MHz`); limited internal SRAM (~768 KB) and external PSRAM latency; 32-bit `RV32IMAFC` + PIE cannot run 64-bit `Gearmulator` JIT or x86-oriented C++ bridges directly. | Build strictly against **ESP-IDF v5.5/v6.x** (`esp-rs/esp-idf`) with `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` (`ADR-0004`); keep RT voice state and 64 B cache-aligned GDMA buffers in internal SRAM/TCM; offload heavy math (Farrow ASRC, C-slowed SVF, FM) to `XC7A50T` Mode A and classic synths to Mode B FPGA slots or native HLE engines. |
| **Motorola Moto G8 (`rav`)** | ~3.56 GiB total RAM (shared with OS) risks OOM on multi-gigabyte uncompressed sample libraries; Android/Linux scheduler jitter and thermal DVFS throttling impact tail latency (`p99.9`); upstream C++ bridges (`FSVR` `AVX2`/`SSE2`/scalar, `VOP3` `AsmJit`) require AArch64 NEON or interpreter/scalar verification. | Cap PCM pool via `TargetCapabilityProfile.nativeCompute.ramBytes`; pin RT audio thread to performance cores; tune `KB = 1` for AArch64 NEON 32 V-regs; verify NEON or interpreter fallbacks for C++ bridges; run thermal-controlled Fisher-Yates A/A benchmarks. |
| **Artix-7 `XC7A50T`** | `120 × DSP48E1` and `2.7 Mb` (`337.5 KB`) BRAM cannot hold multi-megabyte PCM sample ROMs or `FS1R VOP3-2` ($2^{18}$-word delay ring) purely on-chip, nor fit a complete modern 40-bit VLIW SHARC+ soft-core; Colorlight i9+ v6.1 8 MB SDRAM straps `DQM[3:0] = GND` (whole 32-bit word writes only). | Use BRAM for wavetables, Farrow coefficients, FDN segments, and Mode B on-chip profiles (`PLG150-AN`, `AN1x`, `FS1R VOP3-1`); use whole-word 32-bit SDRAM controller for `VOP3-2`/large ROMs; pair physical SHARC+ daughterboards on the TDM backplane (`targets/sharc-cces/`). |
| **FreeRTOS / Android / Linux WCET** | Neither FreeRTOS (ESP-IDF) nor Android/standard Linux provides formal static Worst-Case Execution Time (WCET) proofs out of the box (Wilhelm et al., 2008). | Always report hardware cycle histograms (`p50..max`) explicitly as `EMPIRICAL_PERCENTILES_ONLY`, separate from `STATIC_WCET_PROVEN`; reserve formal static WCET claims for deterministic TCM/L1 targets (`STM32` RTIC / `SHARC+`) with call-graph stack verification. |

---

## 2. FPGA Timing, Multi-Board Clocking, Hybrid HDL & Board Revision Drift

* **Multi-FPGA Wordclock Skew:** Cascading multiple FPGA boards on a TDM backplane without a unified star-routed `MCLK`/`BCLK`/`LRCLK` causes audio slip and audible clicks. One node (host codec or designated FPGA `MMCM` master via `TDM_MASTER_EN`) must own the master audio clock domain, while all control buses cross via Cummings Gray Async FIFOs.
* **Colorlight / Muse Lab Revision Drift:** Board revisions (`i9+ v6.1` `XC7A50T` vs. `i5 v7.0` `BG381` vs. `iCESugar-Pro` `BG256`) place oscillators (`K4` vs. `P3` vs. `P6`) and bank voltages on incompatible pins, and `LFE5U` has **0 hard SERDES**. Physical silkscreen verification against upstream pinouts (`docs/references/boards-and-hardware-docs.md`) is mandatory before flashing.
* **Amaranth Generated-Verilog STA & DSP Packing Risk (`ADR-0011`):** Generated Verilog is less readable than hand-authored SystemVerilog during deep STA critical-path debugging, and careless async resets or 1-bit width mismatches in Python generators can silently break `DSP48E1` / `MULT18X18D` / BRAM inference into fabric LUTs. **Mitigation:** Enforce small `amaranth.lib.wiring` module boundaries, synchronous resets (`syncResetRequired: true`), fail-loud `spec/dsp-coeff-manifest.schema.json` validation, and automated post-synthesis `targetResourceBudgets` checks in Vivado and Yosys.

---

## 3. DSP, Emulation & Synthesis Algorithmic Trade-Offs

* **ADAA Latency & HF Attenuation:** ADAA1 introduces a `0.5`-sample group delay and slight HF roll-off near Nyquist; ADAA2 introduces `1.0`-sample delay. For bright lead tones or extreme distortion, pair ADAA1 with `2×` oversampling.
* **Pitch-Synchronous Cycle Morphing Limits:** Single-cycle morphing excels on periodic/quasi-periodic harmonic timbres with separated attack transients, but cannot represent strongly inharmonic percussion or dense stochastic textures without pairing a parallel noise/modal or granular layer.
* **Classic ASIC Coverage & SHARC+ Emulation Limits:** While the Yamaha **`YSS236` (`VOP3`)** synthesis DSP now has an open `BSD-3-Clause` interpreter/JIT and ISA specification (`musicastudio/VOP3`, unlocking `FS1R`, `AN1x`, `PLG150-AN`, and `EX5-AN` paths alongside `musicastudio/FSVR` and `ADR-0010`), companion undocumented ASICs such as **`YSS233-F` (`MDSP`)** and **`YSS217B-F`/`XM662A00` (`DSP-V` on `PLG150-VL`)** still require HLE or further hardware reverse engineering. Likewise, modern SHARC+ software JIT emulation runs slower than real time (`docs/references/reusable-ecosystem.md`).
* **DDSP / Neural Control Bounds:** Neural parameter estimators exhibit finite statistical error floors (`10^-2` to `10^-5`) and can produce abrupt out-of-distribution parameter jumps; mandatory slew-rate clamping, energy passivity checks ($E_{n+1} \le E_n$), and deterministic `neural_overrun_fallback` guard live playback.

---

## 4. Legal & Licensing Boundaries (See `LEGAL.md` & `LICENSING.md`)

* **Strong-Copyleft Compatibility (`ADR-0009`):** Under Option A (`GPL-3.0-or-later` for software/RTL, `CERN-OHL-S-2.0` for hardware, `Apache-2.0` for `spec/` & `docs/`), GPL-3.0-compatible open-source emulators, synthesis cores, UI/patch tools, and RTL cores (`Gearmulator`, `FSVR`, `VOP3`, `Hollow`, `synp`, `Zynthian`, `MAME`, `jotego/jt*`, `fx68k`, `amaranth-lang/amaranth`) may be integrated with full provenance attribution.
* **Strictly Prohibited Assets & Licenses:** Contributors must never commit proprietary ROMs/firmwares, factory preset/demo dumps extracted from commercial synths, `GPL-2.0-only` code, or **non-commercial / source-available** code incompatible with GPLv3 (such as `PolyForm Noncommercial 1.0.0`, e.g., `nd-matrix-1`).
