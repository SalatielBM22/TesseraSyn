<!-- SPDX-License-Identifier: Apache-2.0 -->

# `.github/` — Planned CI Verification Gates `[WIP]`

Planned automated workflows enforcing TesseraSyn's five engineering gates and **Option A** strong-copyleft compliance (`ADR-0009`):

1. **SPDX / REUSE Check:** Verify every file header matches `REUSE.toml` (`Apache-2.0` for `spec/` & `docs/`, `GPL-3.0-or-later` for `crates/`, `targets/`, `sim/`, `rtl/`, and `CERN-OHL-S-2.0` for `hardware/`) and block prohibited non-commercial/source-available licenses.
2. **Contract Validation (`spec/`):** Lint JSON Schemas (`target-capability`, `engine-manifest`, `performance-rig`, `dsp-coeff-manifest`), `control-packet.proto`, and `synth-fabric-csr.rdl` (PeakRDL).
3. **Rust MSRV, File-Size & Layering Guard:** Enforce **MSRV Rust 1.93** + stable checks, the 150–400 LOC target (blocking >600–800 LOC authored files), `#![no_std]`/`#![forbid(unsafe_code)]` in Layer 2 `crates/synth-*`, and zero vendor primitives in `rtl/core/`.
4. **RTL, Amaranth & Oracle Gates:** Deterministic Amaranth Verilog/RTLIL regeneration check (`ADR-0011`), `verilator --lint-only -Wall`, post-synthesis DSP/BRAM packing audit (`DSP48E1`/`MULT18X18D`), SymbiYosys formal CDC/FIFO proofs, `0 LSB` Amaranth/Cocotb scoreboards, and `>128-bit` quantized-input oracle / BMOA suites.
