<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/targets/xilinx_colorlight_i9plus_xc7a50t/` — Phase P0 Primary FPGA Target `[WIP]`

* **Board:** Muse Lab / Colorlight i9+ v6.1 (`AMD/Xilinx Artix-7 XC7A50T-1FGG484`).
* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).

## Verified Silicon & Board Specifications

* **Logic / DSP / Memory:** `52,160` logic cells, **`120 × DSP48E1`** (native signed **`25×18`** multiplier + 25-bit pre-adder + 48-bit accumulator), `75 × 36 Kb` BRAM (`2,700 Kb` / `337.5 KB`), `5` CMTs (`MMCME2_ADV` / `PLLE2_ADV`).
* **Clocking:** Verified `25 MHz` onboard oscillator at pin **`K4`** (verify board silkscreen against `wuxx/Colorlight-FPGA-Projects/colorlight_i9plus_v6.1.md` before flashing).
* **Audio DSP & Mode B Advantage:** A single `DSP48E1` slice natively multiplies 24-bit audio (`Q1.23`) by 18-bit coefficients with pre-addition (ideal for Modified Farrow Type-II/IV symmetric subfilters and C-slowed TDM Cytomic SVF banks), while `52k` LCs comfortably host `ijor/fx68k` + `jotego/jt12`/`jt51`/`jtopl` classic Mode B slots.
* **Toolchains:**
  * Production STA & bitstream closure: **AMD Vivado ML Standard** (`.xdc`).
  * Open-source flow: **`openXC7`** (`yosys synth_xilinx -family xc7`, `nextpnr-xilinx`, `fpga-assembler`, `openFPGALoader`). Note: never pass `-family artix7` to Yosys; always use `-family xc7`.
