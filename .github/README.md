<!-- SPDX-License-Identifier: Apache-2.0 -->

# `.github/` — Planned CI Verification Gates `[WIP]`

Automated workflows will be committed locally with `workflow`-scoped credentials once Phase 1 crate and RTL code lands. Planned CI gates:

1. **REUSE / SPDX Compliance (`reuse lint`):** Enforces [`REUSE.toml`](../REUSE.toml) stratified license purity and verifies zero `Apache-2.0 -> MPL-2.0` reverse dependencies.
2. **Contract Validation:** Validates all JSON Schemas (`spec/*.schema.json`), `protoc` compilation of `spec/control-packet.proto`, and `peakrdl` syntax check of `spec/synth-fabric-csr.rdl`.
3. **File-Size & Clean-Room Hygiene Guard:** Rejects non-generated source files exceeding 800 LOC and blocks prohibited proprietary binary extensions (`.rom`, `.syx`, `.nsmp4`, `.npno`, `.sf2`, `.bit`).
4. **Safe-Rust, Sanitizers & Assembly Audit:** Runs `#![no_std]` checks, `cargo +nightly miri test` where applicable, and loop-scoped `llvm-objdump` checks (`0` inner-loop panic edges, `0` vector spills, `0` scalar `libm` calls).
5. **RTL Lint & Formal Gate:** Runs `verilator --lint-only -Wall`, Cocotb bit-exact `0 LSB` scoreboards, and SymbiYosys formal proofs for CDC FIFOs and CSR bridges.
