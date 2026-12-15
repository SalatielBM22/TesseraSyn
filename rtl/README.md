<!-- SPDX-License-Identifier: CERN-OHL-W-2.0 -->

# `rtl/` — Multi-Vendor Synthesizable SystemVerilog Gateware `[WIP]`

* **License:** `CERN-OHL-W-2.0` (CERN Open Hardware Licence Version 2 — Weakly Reciprocal; see `LICENSING.md` / `REUSE.toml`).

## Layering Invariants

* **`rtl/core/`** — 100% vendor-neutral SystemVerilog (IEEE 1800-2017 subset) interconnected exclusively via **AXI4-Stream** (`IHI 0051B`). Zero vendor primitives allowed.
  * `rtl/core/accel/` — Mode A optional math accelerators: `Qm.n` NCO, Modified/Transposed Farrow ASRC, C-slowed TDM Cytomic SVF, pipelined circular CORDIC (`1/Kn`), and FDN MAC/delay blocks.
  * `rtl/core/classic_shell/` — Mode B clean-room shell interfaces for expandable classic synthesizer hardware emulation slots (reset control, external ROM window, timestamped MIDI FIFO, TDM audio tap).
* **`rtl/bridges/`** — Host-to-CSR adapters (`spi_to_csr`, `qspi_to_csr`, `axil_to_csr`), Cummings Gray-code Asynchronous FIFOs (control clock $\leftrightarrow$ audio wordclock CDC), Multi-Slot TDM router, and Philips I2S codec bridge.
* **`rtl/targets/`** — Thin silicon- and board-specific wrappers isolating PLL/MMCM clocks, DSP slices, BRAM primitives, and verified pin/timing constraints (`.xdc`, `.lpf`, `.cst`/`.sdc`).

## RTL Coding Gates

1. Separate `always_ff @(posedge clk)` (`<=`) and `always_comb` (`=` with top-of-block defaults).
2. Convergent *round-half-to-even* + explicit symmetric saturation at every width reduction (zero silent truncation bias).
3. Zero combinational clock gating (`clk & en`); zero global `set_false_path`.
4. Gate every block on `verilator --lint-only -Wall`, `0 LSB` Cocotb/Verilator scoreboard parity, and SymbiYosys formal proofs for CDC FIFOs/FSMs.
