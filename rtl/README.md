<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/` — Multi-Vendor Synthesizable SystemVerilog Gateware `[WIP]`

* **License:** `GPL-3.0-or-later` (`SPDX-License-Identifier: GPL-3.0-or-later`; see `LICENSING.md` / `REUSE.toml` / `ADR-0009`).
* **Third-Party Cores:** Upstream GPL-3.0/LGPL-2.1 Verilog cores (e.g., `jotego/jt12`, `jt51`, `jtopl`, `ijor/fx68k`, `J-Core`) live in `rtl/third_party/` with upstream copyright and license headers intact, wired cleanly into `rtl/core/classic_shell/`.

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
