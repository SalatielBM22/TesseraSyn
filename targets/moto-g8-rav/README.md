<!-- SPDX-License-Identifier: MPL-2.0 -->

# `targets/moto-g8-rav/` — Phase P0 High-RAM Native ARM64 Workstation Target `[WIP]`

* **Hardware:** Motorola Moto G8 (`rav`), Qualcomm Snapdragon 665 (AArch64 NEON, 32× 128-bit vector registers `v0..v31`, ~3.56 GiB RAM).
* **Role:** Proves TesseraSyn's **zero-FPGA native full-suite capability** (`canRunNativeFullSuite = true`), hosting multi-engine SoA polyphony (`fearless_simd`), large PCM multisample banks (bounded against OOM), shared NUPOLS/FDN/MagLS spatial FX, and an optional decoupled **100–500 Hz neural control thread** communicating exclusively via lock-free `Acquire`/`Release` SPSC ring buffers.
* **Build & Audit Rules:**
  * Cross-compile clean AArch64 targets (auditing NEON FMA `fmla`/`fmls`, `0` redundant `fneg`, `0` inner-loop panic edges, `0` vector spills, `peak_stack <= 1024 B`).
  * Pin audio threads to performance cores (`taskset` / CPU affinity) and measure real tail latency (`p50..p99.9..max`) alongside thermal-controlled A/A rounds.
  * Supports optional external FPGA slot expansion via USB-SPI/Ethernet bridge when Mode B classic hardware slots are attached.
