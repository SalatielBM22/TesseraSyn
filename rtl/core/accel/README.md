<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/core/accel/` — Mode A Amaranth HDL Math Accelerators `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Language & Strategy:** **Amaranth HDL (Python 3.11+, `amaranth.lib.wiring`)** per [`ADR-0011`](../../../docs/adr/0011-hybrid-amaranth-systemverilog-gateware.md).
* **Authoritative Input Contract:** Every parameterized DSP generator MUST load and verify a pre-quantized manifest conforming to [`spec/dsp-coeff-manifest.schema.json`](../../../spec/dsp-coeff-manifest.schema.json) (dual SHA-256 integrity, $Q_{m.n}$ bounds, exact $L_1$-norm accumulator width, and Parhi folding/C-slowing proof) prior to elaboration — zero silent floating-point re-quantization is allowed.

## Planned Amaranth Generators (150–400 LOC Target Each)

* `manifest_loader.py` — Fail-loud JSON Schema + dual SHA-256 + $L_1$-norm + Parhi $D_F \ge 0$ verifier shared by all Mode A generators.
* `convergent_round_sat.py` — Reusable `amaranth.lib.wiring` convergent *round-half-to-even* (`guard`/`round`/`sticky`) + explicit symmetric saturation stage (`Q_{m.n}` width reduction with zero `-0.5 LSB` DC bias).
* `farrow_asrc.py` — Even-$N$ Vesma–Saramäki Modified ($\tilde{\mu} = \mu - 0.5$) & Transposed Farrow ASRC exploiting `DSP48E1` 25-bit pre-adders (`D ± A`) on `Q1.23` audio × 18-bit subfilter taps.
* `cslow_cytomic_svf.py` — Parhi *C-slowed* TDM Cytomic/TPT SVF bank time-multiplexing $C$ polyphonic voices through a single registered DSP pipeline without violating $T_\infty$.
* `cordic_fm_bank.py` — Time-division multiplexed pipelined circular CORDIC (pre-scaled by exact $1/K_n \approx 0.607253$) driving multi-operator thru-zero PM/FM voice banks.
* `fdn_tank_accel.py` — Unilossless orthogonal FDN matrix (`Householder`/`Hadamard`) + decoupled absorption filters + BRAM delay-line address generator.

## Verification & Packing Gates

1. `0 LSB` bit-exact parity in Amaranth's native Python simulator and Verilator/Cocotb against fixed-point golden models certified by `sim/oracles/` (`>128-bit`).
2. Synchronous-reset discipline (`syncResetRequired: true`) and automated post-synthesis `targetResourceBudgets` audits in Vivado (`DSP48E1`/`RAMB36E1`) and Yosys (`MULT18X18D`/`DP16KD`).
