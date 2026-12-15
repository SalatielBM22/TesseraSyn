<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `sim/` — Layer 5 Verification, Formal Proofs & `>128-Bit` Oracles `[WIP]`

* **License:** `GPL-3.0-or-later` (`sim/cocotb/`, `sim/oracles/`, `sim/formal/`; see `REUSE.toml` / `ADR-0009`).

## Planned Subdirectories

* `sim/oracles/` — Python (`mpmath` `mp.dps = 50`, 169-bit) and Julia (`BigFloat >= 256-bit`) quantized-input ($x_q$) golden oracles for oscillators, Cytomic SVF/ZDF/WDF, ADAA, Modified/Transposed Farrow ASRC, FDN, BS.1770-5, and BMOA `<B, M, O>` 5-family stress harnesses.
* `sim/cocotb/` — Bit-exact Verilator + Cocotb co-simulation scoreboards verifying **`0 LSB` parity** between `rtl/core/` SystemVerilog modules and fixed-point golden models.
* `sim/formal/` — SVA (`assert`/`assume`/`cover`) and SymbiYosys (BMC, $k$-induction, `equiv_*`) harnesses proving Cummings Gray Async FIFO pointer safety, CSR reset/CDC integrity, and saturation bounds.
