<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/core/classic_shell/yss236/` — Clean-Room Yamaha `YSS236` (`VOP3`) Mode B Core `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Architectural Specification:** Locked in [`ADR-0010`](../../../../docs/adr/0010-yss236-vop3-mode-b-fpga-architecture.md) and [`spec/synth-fabric-csr.rdl`](../../../../spec/synth-fabric-csr.rdl) (`YSS236_VOP3 @ 0x0300`, `CAP_BITMAP[5]`).
* **Clean-Room Provenance:** Derived from public ISA, microcode, pinout, and memory-map documentation in `musicastudio/VOP3` (`BSD-3-Clause`), validated against `vop3_jit_check` and bit-exact fixed-point golden models. Zero Yamaha ROMs or microcode binaries are stored in this repository (`LEGAL.md`).

## Locked Microarchitectural Parameters (`XC7A50T` P0 Target)

* **Clocking:** **`98.304 MHz`** ($4 \times 24.576\text{ MHz} = 2048 f_s$, 4 pipeline cycles `T0..T3` per VOP3 step) derived via integer `MMCME2_ADV` multiplication from the backplane master audio clock (`MCLK = 24.576` / `12.288 MHz`).
* **Fixed-Point Datapath:** `r[128]` / `m[64]` in signed **`Q8.16`** (24-bit $\to$ `DSP48E1` port `A[24:0]`); gain `g` in signed **`Q2.15`** (17-bit $\to$ port `B[17:0]`); running accumulator `p` in signed **`Q9.16`** (25-bit aligned `<< 15` into `C[47:0]`); convergent *round-half-to-even* + explicit YSS236 `clamp` modes `0..3`.
* **Silicon Budget:** **3× `DSP48E1`** (2 if LFO+EG folded); **`2.0 RAMB36E1`** (`FS1R VOP3-1`), **`14.5 RAMB36E1`** (`PLG150-AN`), **`34.0 RAMB36E1`** (`AN1x`), or external 32-bit SDRAM for **`FS1R VOP3-2`** (`CAPMIN = 5..11` steps = 20–44 cycles @ `98.304 MHz`).

## Planned Submodules (150–400 LOC Target Each)

* `yss236_vliw_pipeline.sv` — 4-cycle (`T0..T3`) fetch/execute/MAC/commit pipeline, `LAT = 3` write queues, `gate`/`cskip`, and 12-slot `CAPMIN` capture shift register.
* `yss236_lfo_eg_unit.sv` — Time-multiplexed 16-channel LFO and 16-channel EG engines with `256×18` sine / `k[256]` LUTs and `EG_IRQN` / `EG_STATUS` snapshot.
* `yss236_atomic_csr_bridge.sv` — Bridges `VOP3_ATOMIC_SELECT` + `VOP3_ATOMIC_DATA` (`0x0300` bank) across a Cummings Gray-code Async FIFO into the `98.304 MHz` domain without `SELECT`-latch interleaving.
* `yss236_ext_mem_if.sv` — Profile-selectable backing interface (`None`, on-chip `RAMB36E1` LUT/ROM loaded via `VOP3_EXT_MEM_*`, or external 32-bit SDRAM controller for `VOP3-2`).
* `yss236_top.sv` — Structural top integrating pipeline, LFO/EG, atomic CSR FIFO, and `VOP3_SERIAL_MAP` TDM backplane routing.
