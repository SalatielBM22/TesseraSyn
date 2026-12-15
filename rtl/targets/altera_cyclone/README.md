<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/targets/altera_cyclone/` — Phase P2 Intel/Altera Cyclone Target `[WIP]`

* **Silicon Family:** Intel/Altera Cyclone IV / Cyclone V.
* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Scope:** Thin silicon wrapper mapping `rtl/core/` AXI4-Stream pipelines onto Cyclone PLL (`ALTPLL`), M9K/M10K BRAM, and variable-precision DSP blocks via Quartus `.qsf`/`.sdc`.
