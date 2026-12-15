<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/` — Multi-Vendor Synthesizable Gateware (SystemVerilog + Amaranth) `[WIP]`

* **License:** `GPL-3.0-or-later` (`SPDX-License-Identifier: GPL-3.0-or-later`; see `LICENSING.md` / `REUSE.toml` / `ADR-0009`).
* **Hybrid Gateware Strategy (`ADR-0011`):** Math-driven parameterized Mode A DSP datapaths ([`rtl/core/accel/`](core/accel/README.md)) are authored in **Amaranth HDL (Python, `amaranth.lib.wiring`)** consuming pre-quantized `Q_{m.n}` manifests (`spec/dsp-coeff-manifest.schema.json`) from `sim/oracles/`; fixed silicon shells, CDC/RDC boundaries, PeakRDL CSR wiring, Mode B cores, and SVA formal harnesses remain pure hand-authored **SystemVerilog (IEEE 1800-2017)**.
* **Third-Party Cores:** Upstream GPL-3.0/LGPL-2.1 Verilog cores (e.g., `jotego/jt12`, `jt51`, `jtopl`, `ijor/fx68k`, `J-Core`) live in `rtl/third_party/` with upstream copyright and license headers intact, wired cleanly into [`rtl/core/classic_shell/`](core/classic_shell/README.md).

## Layering Invariants

* **[`rtl/core/`](core/README.md)** — 100% vendor-neutral gateware interconnected exclusively via **AXI4-Stream** (`IHI 0051B`). Zero vendor primitives allowed.
  * [`rtl/core/accel/`](core/accel/README.md) — **Amaranth HDL (`amaranth.lib.wiring`)** Mode A optional math accelerators: `Qm.n` NCO, Modified/Transposed Farrow ASRC, C-slowed TDM Cytomic SVF, pipelined circular CORDIC (`1/Kn`), FDN MAC/delay blocks, and convergent rounding + symmetric saturation stages (emitting native Yosys RTLIL and portable Verilog).
  * [`rtl/core/classic_shell/`](core/classic_shell/README.md) — Pure SystemVerilog Mode B clean-room shell interfaces and cores (including [`yss236/`](core/classic_shell/yss236/README.md) per `ADR-0010`) for expandable classic synthesizer hardware emulation slots (reset control, external ROM window, timestamped MIDI FIFO, TDM audio tap).
* **[`rtl/bridges/`](bridges/README.md)** — Pure SystemVerilog host-to-CSR adapters (`spi_to_csr`, `qspi_to_csr`, `axil_to_csr`), Cummings Gray-code Asynchronous FIFOs (control clock $\leftrightarrow$ audio wordclock CDC), Multi-Slot TDM router, and Philips I2S codec bridge.
* **`rtl/targets/`** — Pure SystemVerilog thin silicon- and board-specific wrappers isolating PLL/MMCM clocks, explicit DSP slices, BRAM primitives, and verified pin/timing constraints:
  * [`xilinx_colorlight_i9plus_xc7a50t/`](targets/xilinx_colorlight_i9plus_xc7a50t/README.md) — **P0 Primary:** Muse Lab Colorlight i9+ v6.1 (`AMD/Xilinx Artix-7 XC7A50T-1FGG484`).
  * [`lattice_icesugar_pro_v1_3_dock/`](targets/lattice_icesugar_pro_v1_3_dock/README.md) — **P1:** Muse Lab iCESugar-Pro v1.3 + Dock (`Lattice ECP5 LFE5U-25F/45F`).
  * [`gowin_tang_primer_25k/`](targets/gowin_tang_primer_25k/README.md) — **P1:** Sipeed Tang Primer 25K (`Gowin GW5A-LV25MG121`).
  * [`xilinx_7series/`](targets/xilinx_7series/README.md) — **P2:** Generic AMD/Xilinx 7-Series & Zynq-7000 template.
  * [`altera_cyclone/`](targets/altera_cyclone/README.md) — **P2:** Intel/Altera Cyclone IV / V template.

## RTL Coding Gates

1. Separate `always_ff @(posedge clk)` (`<=`) and `always_comb` (`=` with top-of-block defaults) in SystemVerilog; enforce `amaranth.lib.wiring` boundaries, synchronous resets on DSP/BRAM paths, and pre-quantized integer manifests (zero silent re-quantization) in Amaranth generators.
2. Convergent *round-half-to-even* + explicit symmetric saturation at every width reduction (zero silent truncation bias).
3. Zero combinational clock gating (`clk & en`); zero global `set_false_path`.
4. Gate every block on `verilator --lint-only -Wall`, `0 LSB` Amaranth/Cocotb/Verilator scoreboard parity, SymbiYosys formal proofs for CDC FIFOs/FSMs, and post-synthesis DSP/BRAM packing audits (`DSP48E1` / `MULT18X18D` / BRAM inference with zero unintended LUT spillover).
