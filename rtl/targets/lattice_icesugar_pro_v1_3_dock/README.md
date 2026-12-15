<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/targets/lattice_icesugar_pro_v1_3_dock/` — Phase P1 Lattice ECP5 Target `[WIP]`

* **Board:** Muse Lab iCESugar-Pro v1.3 + Ext-Board (`Lattice LFE5U-25F-6BG256C` / `LFE5U-45F`).
* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).

## Hardware Notes

* **Primitives:** `MULT18X18D` + `ALU54B` (18×18 multipliers; 24-bit audio requires multi-slice split or 18-bit datapath scaling), `DP16KD` (18 Kb BRAM), `EHXPLLL` (`ecppll`), `DCCA`/`DCSC`.
* **Silicon Caveats:** `LFE5U` contains **0 hard SERDES**; oscillator pin is `P6` on iCESugar-Pro (`P3` on Colorlight i5/i9 — verify exact silkscreen/package revision before generating `.lpf`).
* **Toolchain:** Fully FOSS **OSS CAD Suite** (`yosys synth_ecp5`, `nextpnr-ecp5`, `ecppack`, `openFPGALoader` / `icesprog`).
