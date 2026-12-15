<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0011: Hybrid Amaranth + SystemVerilog Gateware Strategy for Mode A DSP Datapaths and Fixed Silicon Shells

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** Amaranth HDL (`https://amaranth-lang.org/`, `amaranth.lib.wiring`, `BSD-2-Clause`); `OpenStrata` ADR-0007; Parhi (*VLSI Digital Signal Processing Systems*, 1999); Cummings (*SNUG 2002 / 2008*); `spec/synth-fabric-csr.rdl`; `ADR-0003`; `ADR-0004`; `ADR-0008`; `ADR-0009`; `ADR-0010`.

## Context

TesseraSyn's dual-mode FPGA fabric (`ADR-0003`) spans two distinct workloads across its Phase P0 target (**AMD/Xilinx Artix-7 `XC7A50T-1FGG484`**) and Phase P1/P2 portability targets (`Lattice ECP5`, `Gowin GW5A`, `Intel/Altera Cyclone`):

1. **Mode A (`rtl/core/accel/`):** Math-driven parameterized audio DSP datapaths (Hybrid Polyphase + Modified/Transposed Farrow ASRC, Parhi *C-slowed* TDM Cytomic SVF banks, pipelined circular CORDIC `1/K_n` / FM operator arrays, FDN MAC/delay blocks, and convergent *round-half-to-even* + symmetric saturation stages) whose bit-growth, $L_1$-norm headroom, and coefficient ROMs are synthesized offline in Python (`mpmath` `>128-bit`) and Julia (`BigFloat >= 256-bit`).
2. **Mode B & Fixed Silicon Shell (`rtl/core/classic_shell/`, `rtl/bridges/`, `rtl/targets/`):** Cycle-exact vintage hardware recreations (such as the `98.304 MHz` 4-cycle `YSS236`/`VOP3` pipeline per `ADR-0010` and upstream Verilog cores `jotego/jt*`, `ijor/fx68k`), `PeakRDL`-generated CSR bridges (`spec/synth-fabric-csr.rdl`), Cummings Gray Async FIFOs, multi-slot TDM/I2S framing, MMCM/PLL clocking, and vendor-specific timing constraints (`.xdc`, `.lpf`, `.cst`/`.sdc`).

Authoring heavily parameterized Mode A DSP datapaths manually in raw SystemVerilog introduces recurring drift between mathematical synthesis scripts and RTL bit-widths/tables. Evaluating modern HDL alternatives (**Amaranth HDL**, **Spade**, and **RHDL**) showed:
* **Amaranth HDL (Python, `BSD-2-Clause`):** Integrates directly with the project's existing Python/Julia `>128-bit` oracle pipeline, enforces typed interfaces via `amaranth.lib.wiring`, emits native Yosys RTLIL (OSS CAD Suite / `openXC7`) and portable Verilog (Vivado / Verilator / Cocotb), and is license-compatible with `GPL-3.0-or-later`.
* **Spade:** Offers compile-time `pipeline(N)` cycle alignment, but uses a separate toolchain (`swim`), lacks Turing-complete offline filter/math synthesis integration with Python/Julia, and does not replace backend STA or DSP-packing closure.
* **RHDL (Rust):** Remains experimental relative to TesseraSyn's strict STA, formal verification, and DSP48E1 packing gates.

## Decision

Adopt a **two-tier hybrid gateware architecture** mirroring `OpenStrata` (`ADR-0007`):

1. **Amaranth HDL (`rtl/core/accel/`, `GPL-3.0-or-later`) for Parameterized Mode A DSP Datapaths:**
   * Author math-driven Mode A audio DSP generators in **Amaranth (Python 3.11+)** using **`amaranth.lib.wiring`** (`Signature`, `Component`), targeting 150–400 LOC per module.
   * Consume **deterministic pre-quantized coefficient manifests** (JSON/TOML carrying exact $Q_{m.n}$ integer coefficients, $L_1$-norm accumulator bit-growth bounds, Parhi folding/C-slowing parameters, nominal gain, and SHA-256 hash) produced by `sim/oracles/` (Python `mpmath` / Julia `BigFloat`). Generators MUST NOT perform implicit floating-point re-quantization.
   * Standardize reusable Amaranth arithmetic building blocks for convergent **round-half-to-even** (`guard`/`round`/`sticky`), explicit **symmetric saturation**, and `DSP48E1`-friendly (`25 × 18` + 25-bit pre-adder) registered pipelines.
2. **Pure Hand-Authored SystemVerilog (`IEEE 1800-2017`) for Silicon Shells, CDC/RDC, CSRs, Formal & Mode B Cores:**
   * Keep **`rtl/targets/<board>/`** (`MMCME2_ADV`, `EHXPLLL`, `DSP48E1`/`MULT18X18D` explicit wrappers when required, pin/STA constraints), **`rtl/bridges/`** (`spi_to_csr`, `qspi_to_csr`, `axil_to_csr`, Cummings Gray Async FIFOs, multi-slot TDM/I2S bridges), **`PeakRDL`** CSR wiring (`spec/synth-fabric-csr.rdl`), **`rtl/core/classic_shell/`** (including `YSS236` per `ADR-0010` and `rtl/third_party/` integration), and **`sim/formal/`** (SVA + SymbiYosys) strictly in SystemVerilog.
3. **Mandatory Verification & Post-Synthesis Packing Audits:**
   * Gate every Amaranth-generated block on: (a) native Python/Amaranth + Verilator/Cocotb **`0 LSB` parity** against its fixed-point golden model certified by `>128-bit` quantized-input oracles (`ADR-0008`), and (b) post-synthesis utilization audits in Vivado (`XC7A50T`) and Yosys (`ECP5`/`openXC7`) confirming registered `DSP48E1`/`MULT18X18D` and BRAM packing with zero unintended LUT spillover and clean STA closure.
4. **Tooling Consolidation:**
   * Defer Spade and RHDL; keep host/MCU/workstation firmware decoupled from FPGA HDL strictly through the authoritative SystemRDL (`spec/synth-fabric-csr.rdl`) and TDM/AXI4-Stream contracts.

## Consequences

* **Positive:** Unifies mathematical filter/resampler synthesis (`mpmath`/`BigFloat`) with RTL generation in one reproducible Python/Julia workflow; eliminates manual bit-width and LUT-sync bugs in Mode A accelerators; preserves full Vivado/`openXC7`/OSS CAD Suite portability and transparent SystemVerilog CDC/STA/Mode B boundaries.
* **Negative:** Emitted Verilog requires careful `amaranth.lib.wiring` modularity for Vivado critical-path traceability and disciplined synchronous-reset usage so DSP/BRAM register packing is never broken.
* **Mitigation:** Automate deterministic Verilog/RTLIL regeneration checks, `0 LSB` scoreboards, and post-synthesis DSP/BRAM utilization audits in CI (`.github/README.md`).
