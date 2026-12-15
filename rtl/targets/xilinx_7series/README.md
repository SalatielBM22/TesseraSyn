<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/targets/xilinx_7series/` — Phase P2 Generic AMD/Xilinx 7-Series & Zynq-7000 Template `[WIP]`

* **Status:** Generic Portable Vendor Template (for the concrete Phase P0 **Muse Lab Colorlight i9+ v6.1 `XC7A50T-1FGG484`** board target, see [`../xilinx_colorlight_i9plus_xc7a50t/README.md`](../xilinx_colorlight_i9plus_xc7a50t/README.md)).
* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Silicon Scope:** Generic Artix-7 (`XC7A35T`/`XC7A100T`), Kintex-7, and Zynq-7000 (`XC7Z010`/`XC7Z020` PS-PL AXI4-Lite/AXI-DMA).
* **Planned Artifacts:** `top_xilinx_7series.sv`, datasheet-verified `.xdc` constraints (`CFGBVS`, `CONFIG_VOLTAGE`, `MMCME2_ADV` audio clock generation, strictly scoped CDC `set_max_delay -datapath_only`), and FuseSoC/Edalize targets for **AMD Vivado** and **`openXC7`** (`yosys synth_xilinx -family xc7`, never `-family artix7`) wiring `axil_to_csr.sv` (Zynq) or `spi_to_csr.sv` (standalone).
