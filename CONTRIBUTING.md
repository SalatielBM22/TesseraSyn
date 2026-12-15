<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contributing to TesseraSyn

TesseraSyn is a **documentation-first, contract-first, verification-driven** engineering repository. Code that compiles without mathematical specification, numerical error budgeting, and measured verification against an oracle does not meet the repository bar.

## 1. Contract-First Workflow

Never change an implementation first and retrofit the contract afterward:

1. Propose the architectural change or new engine/hardware boundary via an ADR (`docs/adr/`) or `spec/` diff.
2. Update the single authoritative contract artifact (`spec/*.schema.json`, `spec/control-packet.proto`, or `spec/synth-fabric-csr.rdl`).
3. Verify schema validity and backward compatibility (prefer additive optional fields; respect Hyrum's Law and the One-Version Rule).
4. Implement or update Rust (`crates/`), RTL (`rtl/`), and target adapters (`targets/`) against the locked contract.
5. Pass all five mandatory engineering gates before opening a PR.

## 2. Stratified Licensing Discipline (See `LICENSING.md`)

Every new file MUST include a valid `SPDX-License-Identifier` matching `REUSE.toml`:

* **`Apache-2.0`** for `spec/`, `docs/`, `crates/synth-contract/`, `crates/synth-core/`, and `crates/driver-fpga-*`.
* **`MPL-2.0`** for `crates/synth-dsp/`, `crates/synth-resampler/`, `crates/synth-fx-spatial/`, `crates/synth-neural-ctrl/`, `targets/`, `sim/cocotb/`, and `sim/oracles/`.
* **`CERN-OHL-W-2.0`** for `hardware/`, `rtl/`, and `sim/formal/`.

`Apache-2.0` crates MUST NOT depend on `MPL-2.0` crates. Zero GPL/AGPL source copying and zero proprietary ROMs/firmwares.

## 3. File-Size & Anti-Bloat Discipline

* Target **150–400 LOC** per Rust/SystemVerilog source file.
* Crossing **600–800 LOC** (excluding generated LUTs or register maps) blocks merge until decomposed along a cohesive design axis (Parnas information hiding).
* Generic catch-all modules (`utils.rs`, `misc.sv`, `helpers.c`) are prohibited.
* Public Rust crates must compile with `#![no_std]` and `#![forbid(unsafe_code)]`, exposing fallible `Result<_, SynthError>` boundaries and zero dynamic allocation in real-time processing paths.

## 4. Five Mandatory Engineering Gates

Every implementation PR description MUST include the pre-code gate header:

`G1: PASS/FAIL | G2: PASS/FAIL | G3: PASS/FAIL | G4: PASS/FAIL | G5: PASS/FAIL`

1. **G1 (Contract & Math Spec):** `spec/` updated; transfer functions, sample/clock rates, $T_\infty$, $Q_{m.n}$ bit-growth, and phase conventions explicitly stated.
2. **G2 (Stability, Passivity & Numerical Hygiene):** Time-varying passivity ($E_{n+1} \le E_n$), branchless ADAA midpoint guard, convergent round-half-to-even, symmetric saturation, TPDF dither, and portable denormal guards verified.
3. **G3 (Real-Time Isolation, CDC & Coherency):** Zero alloc/locks in audio callbacks, `Acquire`/`Release` SPSC queues, cache-line-aligned DMA (`Clean+DSB` / pre+post `Invalidate+DSB`), and Gray Async FIFO / 2-FF `ASYNC_REG` for every FPGA CDC/RDC.
4. **G4 (Portability, Safe-SIMD & WCET):** Zero vendor primitives in `rtl/core/`; loop-scoped `llvm-objdump` confirms `0` panic edges, `0` vector spills, `0` scalar `libm` calls; empirical latency (`p50..max`) reported separately from formal static WCET.
5. **G5 (Bit-Exact RTL, `>128-Bit` Oracle & BMOA):** `0 LSB` RTL vs. fixed-point model; `f64`/fixed-point audited against `>128-bit` oracles over exact quantized inputs $x_q$; BMOA (`<B, M, O>`) attribution on the 5 stress families; single-process Fisher-Yates A/A benchmarks for any speedup claim.
