<!-- SPDX-License-Identifier: CERN-OHL-S-2.0 -->

# `hardware/` — Open-Hardware Audio I/O & Multi-FPGA TDM Backplane `[WIP]`

* **License:** `CERN-OHL-S-2.0` (CERN Open Hardware Licence Version 2 — **Strongly Reciprocal**; see `LICENSING.md` / `REUSE.toml` / `ADR-0009`).

## Planned Contents

* **Codec & Analog I/O Modules:** Low-BOM verified schematics and BOMs for external **`PCM5102A`** (24-bit I2S DAC) and **`PCM1808`** (24-bit I2S ADC) bring-up on `ESP32-P4` and `XC7A50T`, plus multi-channel TDM codec expansion.
* **Expandable Multi-FPGA & SHARC TDM + CSR Backplane:** Star-routed low-jitter master audio clock (`MCLK`/`BCLK`/`LRCLK`), shared TDM audio slots, and addressed SPI/QSPI CSR bus enabling plug-and-play Mode A (math offload), Mode B (classic hardware emulation) FPGA cards, and optional physical SHARC+ daughterboards.
* **Bench Metrology Logs:** Verified board revision pinout audits (`Colorlight i9+ v6.1 XC7A50T`, `ESP32-P4 rev 1.3`), rail-voltage checks, and AES17-2020 loopback distortion/noise-floor captures.
