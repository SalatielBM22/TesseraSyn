<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contributing to TesseraSyn

TesseraSyn follows a strict **documentation-first**, **contract-first**, and **verification-first** engineering workflow inspired by `OpenStrata`. Pull requests that add unverified code, bypass schema contracts, or violate file-size and licensing boundaries will not be merged.

## 1. Five Mandatory Engineering Gates

Every implementation PR must include an explicit pre-merge gate summary:

```text
G1: PASS | G2: PASS | G3: PASS | G4: PASS | G5: PASS
```

1. **G1 — Contract & Mathematical Specification:** Update `spec/` first. State transfer functions $H(z)$, iteration bound $T_\infty$ (for recursive blocks), $f_s$, $f_{\text{clk}}$, STFT/oscillator phase convention, and $Q_{m.n}$ bit-widths before writing implementation code.
2. **G2 — Stability, Passivity & Bit-Growth:** Prove energy passivity ($E_{n+1} \le E_n$) under modulation, enforce branchless ADAA cancellation guards (`|dx| < eps`), exact fixed-point accumulator bit-growth, convergent rounding (*round-half-to-even*), explicit symmetric saturation, and portable subnormal guards.
3. **G3 — Real-Time Isolation, CDC & Memory Coherency:** Zero heap allocations, zero blocking locks, and zero syscalls in audio callbacks. Document `Acquire`/`Release` SPSC queues, DMA cache-line alignment (32 B / 64 B) with `Clean`/`Invalidate` + `DSB`, and Gray Async FIFOs / `ASYNC_REG` synchronizers on every FPGA clock crossing.
4. **G4 — Portability, File Budget & WCET Discipline:**
   * Keep `crates/synth-*` 100% `#![no_std]` + `#![forbid(unsafe_code)]` with zero OS/HAL dependencies, and `rtl/core/` 100% vendor-neutral SystemVerilog.
   * **File-Size Budget:** Target **150–400 LOC** per source file; split review is mandatory above **600–800 LOC** (excluding generated code or static LUTs). Never create catch-all `utils.rs` or `misc.sv` files.
   * Audit hot loops via `llvm-objdump -d --demangle` (`0` inner-loop panic edges, `0` vector spills, `0` scalar `libm` calls). Never present empirical latency histograms as formal static WCET proofs.
5. **G5 — `>128-Bit` Oracles, 0-LSB RTL Parity & BMOA:**
   * Validate `f32`/`Q1.31`/`Q1.15` against `f64` or `>128-bit`; validate `f64` strictly against **`>128-bit`** (`mpmath` 169-bit / `BigFloat`) evaluated on **exact quantized inputs $x_q$**.
   * Gate RTL on `verilator --lint-only -Wall`, `0 LSB` scoreboard parity vs. fixed-point golden models, and SymbiYosys/SVA formal checks for FIFOs/FSMs.
   * Attribute numerical deviations via **BMOA (`<B, M, O>`)** over the 5 deterministic stress families, kept strictly separate from single-process Fisher-Yates **A/A** performance benchmarks.

## 2. Stratified Licensing Discipline (See `LICENSING.md`)

Every new file MUST match `REUSE.toml`:
* **`Apache-2.0`** for `spec/`, `crates/synth-contract/`, `crates/synth-core/`, `crates/driver-*`, and `docs/`.
* **`MPL-2.0`** for `crates/synth-resampler/`, `crates/synth-engine-*`, `crates/synth-fx-spatial/`, `crates/synth-neural-ctrl/`, `targets/`, `sim/cocotb/`, and `sim/oracles/`.
* **`CERN-OHL-W-2.0`** for `hardware/`, `rtl/`, and `sim/formal/`.

`Apache-2.0` crates must never depend on `MPL-2.0` crates, and `GPL`/`AGPL` source code must never be copied into TesseraSyn.

## 3. Contract-First Change Protocol

1. Propose schema/register changes in `spec/` first (`*.schema.json`, `*.proto`, `*.rdl`).
2. Keep changes additive whenever possible (One-Version Rule; avoid breaking existing engines or FPGA slots).
3. Regenerate derived types/register headers and verify both provider and consumer tests against the same canonical artifact.
4. Keep Git history clean: concise imperative commit subjects, zero stubs/placeholders, zero proprietary binaries, and no local hostnames or scratch logs.
