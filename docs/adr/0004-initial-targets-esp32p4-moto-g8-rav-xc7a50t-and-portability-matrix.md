<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0004: Initial Bring-Up Targets (ESP32-P4, Moto G8 `rav`, XC7A50T) and Portability Matrix

* **Status:** Accepted
* **Date:** 2026-12-15

## Context

To avoid abstract "paperware" while guaranteeing long-term multi-vendor portability matching `OpenStrata`, TesseraSyn defines concrete Phase P0 hardware targets alongside a structured P1/P2 expansion matrix.

## Decision

### Phase P0 Targets (Primary Bring-Up)

1. **ESP32-P4 rev 1.3 (`targets/esp32p4-idf/`):**
   * Uses **ESP-IDF** (aligned with `OpenStrata` ADR-0002 rather than incomplete bare-metal HALs) to unlock `RV32IMAFC`, 128-bit PIE SIMD, hardware FPU, 32 MB PSRAM, USB/Ethernet/Wi-Fi 6 companion control, I2S/TDM, and SPI/QSPI FPGA master control.
   * Serves as the low-cost embedded workstation controller and FPGA backplane master.
2. **Motorola Moto G8 (`rav`, `targets/moto-g8-rav/`):**
   * Qualcomm Snapdragon 665 (`AArch64` NEON with 32 vector registers `v0..v31`, ~3.56 GiB RAM).
   * Serves as the flagship **native-execution** portable workstation host: runs high-polyphony cross-voice SoA SIMD (`fearless_simd`), large multi-layer PCM banks in RAM, NUPOLS convolution, and optional decoupled `100–500 Hz` neural control without requiring an FPGA — while optionally bridging to external FPGAs over USB/SPI gateways.
3. **AMD/Xilinx Artix-7 `XC7A50T-FGG484` (`rtl/targets/xilinx_colorlight_i9plus_xc7a50t/`):**
   * Primary P0 FPGA target (`52,160` logic cells, **`120 × DSP48E1`**, `75 × 36 Kb` BRAM = `2,700 Kb`, 5 CMTs / `MMCME2_ADV`, `25 MHz` oscillator on pin `K4` verified against Colorlight i9+ v6.1 schematics).
   * Key silicon advantage: each `DSP48E1` natively computes signed **`25 × 18`** multiplication with a 25-bit pre-adder and 48-bit accumulator — executing 24-bit audio (`Q1.23`) × 18-bit filter/resampler coefficients in **one single DSP slice**, whereas 18×18 fabrics split 24-bit audio multiplies across multiple slices.
   * Production STA closure via AMD Vivado ML Standard, with optional FOSS flow via `openXC7` (`yosys synth_xilinx -family xc7`, `nextpnr-xilinx`, `fpga-assembler`, `openFPGALoader`).

### Phase P1 / P2 Portability Matrix (Mirrors OpenStrata)

* **FPGAs:** Lattice ECP5 `LFE5U-25F/45F` (`rtl/targets/lattice_icesugar_pro_v1_3_dock/` via OSS CAD Suite / `prjtrellis`; note `LFE5U` has `0` hard SERDES), Gowin `GW5A-25` (`rtl/targets/gowin_tang_primer_25k/`), generic Xilinx 7-Series (`rtl/targets/xilinx_7series/`), Altera Cyclone (`rtl/targets/altera_cyclone/`).
* **CPUs / MCUs / DSPs:** Host simulator (`targets/host-sim/`), Linux RT SBCs (`targets/linux-sbc/` — Orange Pi RV2 / CIX / Rockchip), STM32 Cortex-M (`targets/stm32-embassy/` — RTIC or dedicated interrupt executor), and Analog Devices SHARC/SHARC+ (`targets/sharc-cces/` — isolated PM/DM L1 SRAM banks, DAG circular buffers with `Lx = 0` ABI exit, `PEx/PEy` SIMD respecting 1-cycle `PEYEN` latency).

## Consequences

* Board-specific pinouts, bank voltages (`VCCO`/`VCCIO`), and oscillator pins (`K4` on i9+ vs. `P6` on iCESugar-Pro vs. `P3` on Colorlight i5/i9) are strictly isolated inside `rtl/targets/` and verified against physical board revisions before synthesis.
