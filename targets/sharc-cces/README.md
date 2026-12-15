<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `targets/sharc-cces/` — Phase P1 Super Harvard SHARC+ DSP Target `[WIP]`

* **Hardware:** Analog Devices ADSP-214xx / ADSP-215xx (SHARC / SHARC+, CCES toolchain).
* **License:** `GPL-3.0-or-later`.
* **Role:** Both a standalone dedicated DSP target and an optional **physical SHARC+ TDM daughterboard** attached to TesseraSyn's multi-slot backplane (providing real-time SHARC compute where software JIT emulation of modern SHARC+ chips is slower than real time).
* **Microarchitectural Invariants:**
  * Place delay/state (`DM`) and filter/wavetable coefficients (`PM`) in **distinct physical L1 SRAM banks** (`0` bank-conflict stalls).
  * Enforce 64-bit even-word alignment for PEx/PEy SIMD, respect the **1-cycle `PEYEN` effect latency slot**, and restore **`Lx = 0`** on every assembly-to-C ABI return.
  * Use SPORT/DAI/SRU zero-copy TCB ping-pong DMA with explicit cache maintenance on SHARC+ L1/L2 regions.
  * Offload long FIR/IIR/FFT stages to FIRA/IIRA/FFTA accelerators only above crossover length ($N \ge 32\text{–}64$).
