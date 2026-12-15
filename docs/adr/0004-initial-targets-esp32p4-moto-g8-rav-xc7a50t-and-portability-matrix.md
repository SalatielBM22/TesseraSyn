<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0004: Initial Hardware Targets (ESP32-P4, Moto G8 `rav`, Artix-7 `XC7A50T`) and Portability Matrix

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** Espressif ESP32-P4 TRM (2024); AMD `DS180`/`DS181`/`UG479` (`DSP48E1`); `wuxx/Colorlight-FPGA-Projects` (`colorlight_i9plus_v6.1.md`); Lattice `FPGA-DS-02012`; `OpenStrata` ADR-0002 & Variants V3–V5.

## Context

Supporting every MCU, SBC, DSP, and FPGA simultaneously in Phase 1 invites dilution and untested stubs. TesseraSyn must lock a concrete, physically accessible **Phase P0 hardware triad** representing all three execution tiers (embedded MCU, high-RAM native ARM64 workstation, and high-DSP FPGA) while preserving OpenStrata's broader portability matrix for P1/P2.

## Decision

Lock three physical **P0** targets plus deterministic host simulation (`host-sim`):

1. **ESP32-P4 rev 1.3 (`targets/esp32p4-idf`):**
   * Built strictly over **ESP-IDF** (never unmaintained/abandoned bare-metal HAL forks) to preserve silicon rev 1.3 errata fixes, RV32IMAFC + 128-bit PIE vector extensions, GDMA, I2S/TDM, SPI/QSPI, and Ethernet/Wi-Fi 6 companion control.
   * Serves as embedded workstation controller, moderate native DSP node, and FPGA bus master.
2. **Motorola Moto G8 (`rav`, Qualcomm Snapdragon 665, `targets/moto-g8-rav`):**
   * AArch64 with 32× 128-bit NEON vector registers (`v0..v31`) and ~3.56 GiB RAM.
   * Validates **native-only full-suite execution** (large PCM multisample banks, multi-engine SoA polyphony via `fearless_simd`, and decoupled 100–500 Hz neural control thread) with zero mandatory FPGA hardware, plus optional USB/SPI/Ethernet bridging to external FPGA slots.
3. **AMD/Xilinx Artix-7 `XC7A50T-FGG484` (`rtl/targets/xilinx_colorlight_i9plus_xc7a50t`):**
   * `52,160` logic cells, **`120 × DSP48E1`** (native signed **`25×18`** multiplier + 25-bit pre-adder + 48-bit accumulator — computing 24-bit `Q1.23` audio × 18-bit coefficients in a single DSP slice), `75 × 36 Kb` BRAM (`2.7 Mb`), 5× `MMCME2_ADV`, verified 25 MHz oscillator (`K4`).
   * Production STA/bitstream closure via AMD Vivado ML Standard with optional FOSS `openXC7` (`yosys synth_xilinx -family xc7`, `nextpnr-xilinx`, `fpga-assembler`).

**P1/P2 Portability Matrix (same `OpenStrata` family):**
* **FPGAs:** Lattice ECP5 (`lattice_icesugar_pro_v1_3_dock` `LFE5U-25F/45F`, `MULT18X18D`+`ALU54B`), Gowin (`gowin_tang_primer_25k` `GW5A-25`), generic Xilinx 7-Series, Intel/Altera Cyclone.
* **MCUs / SBCs / DSPs:** `stm32-embassy`, `linux-sbc` (Orange Pi RV2 / CIX / Rockchip), `sharc-cces` (`ADSP-214xx`/`215xx` Super Harvard PEx/PEy SIMD), and `desktop-plugin` (CLAP/VST3).

## Consequences

* P0 proves both ends of the design spectrum immediately: native ARM64 workstation execution without FPGA (`Moto G8 rav`) and MCU + FPGA co-processing/expansion (`ESP32-P4` + `XC7A50T`).
* Board-specific pinouts and clock primitives stay strictly inside `rtl/targets/<board>/` and `targets/<platform>/`.
