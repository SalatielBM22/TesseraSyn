<!-- SPDX-License-Identifier: CERN-OHL-W-2.0 -->

# `rtl/targets/gowin_tang_primer_25k/` — Phase P1 Gowin Target `[WIP]`

* **Board:** Sipeed Tang Primer 25K (`Gowin GW5A-LV25MG121`).
* **License:** `CERN-OHL-W-2.0`.

## Hardware Notes

* **Primitives:** `MULT18X18` / `MULTALU18X18` / `ALU54D`, `BSRAM` (18 Kb), `rPLL` / `CLKDIV`.
* **Toolchain:** Gowin EDA for final STA/bitstream closure (`.cst`/`.sdc`), paired with Verilator/SymbiYosys for RTL verification. Check `YosysHQ/apicula` + `nextpnr-himbaechel` maturity for GW5A before relying on FOSS P&R.
