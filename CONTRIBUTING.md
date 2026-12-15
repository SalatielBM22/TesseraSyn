<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contributing to TesseraSyn

TesseraSyn follows a strict **documentation-first**, **contract-first**, and **verification-first** engineering workflow aligned with `OpenStrata`. Pull requests that add unverified code, bypass schema contracts, or violate file-size and licensing boundaries will not be merged.

## 1. Five Mandatory Engineering Gates

Every implementation PR must include an explicit pre-merge gate summary:

```text
G1: PASS | G2: PASS | G3: PASS | G4: PASS | G5: PASS
```

1. **G1 — Contract & Mathematical Specification:** Update `spec/` first (`*.schema.json`, `control-packet.proto`, `synth-fabric-csr.rdl`). State transfer functions $H(z)$, iteration bound $T_\infty$ (for recursive blocks), $f_s$, $f_{\text{clk}}$, STFT/oscillator phase convention, and $Q_{m.n}$ bit-widths before writing implementation code.
2. **G2 — Stability, Passivity & Bit-Growth:** Prove energy passivity ($E_{n+1} \le E_n$) under modulation, enforce branchless ADAA cancellation guards (`|dx| < eps`), exact fixed-point accumulator bit-growth ($L_1$-norm / Hogenauer bounds), convergent rounding (*round-half-to-even*), explicit symmetric saturation, and portable subnormal guards.
3. **G3 — Real-Time Isolation, CDC & Memory Coherency:** Zero heap allocations, zero blocking locks, and zero syscalls in audio callbacks. Document `Acquire`/`Release` SPSC queues, DMA cache-line alignment (32 B / 64 B) with `Clean`/`Invalidate` + `DSB`, and Gray Async FIFOs / `ASYNC_REG` synchronizers on every FPGA clock crossing.
4. **G4 — Portability, Hybrid Gateware, File Budget & WCET Discipline:**
   * Keep Layer 2 `crates/synth-*` 100% `#![no_std]` + `#![forbid(unsafe_code)]` with zero OS/HAL dependencies, and `rtl/core/` free of vendor primitives (Amaranth `amaranth.lib.wiring` generators consuming `spec/dsp-coeff-manifest.schema.json` in `rtl/core/accel/`; pure IEEE 1800 SystemVerilog in `rtl/core/classic_shell/`, `rtl/bridges/`, and `rtl/targets/` per `ADR-0011`).
   * Keep C/C++ third-party bridges (`Gearmulator`, `FSVR`, `VOP3`, `LV2`, `MAME`) strictly isolated in Layer 3 adapters so embedded MCU targets (`ESP32-P4`, `STM32`) remain unaffected.
   * **File-Size Budget:** Target **150–400 LOC** per authored source file; split review is mandatory above **600–800 LOC** (excluding generated code, static LUTs, or unmodified third-party submodules). Never create catch-all `utils.rs` or `misc.sv` files.
   * Audit hot loops via `llvm-objdump -d --demangle` (`0` inner-loop panic edges, `0` vector spills, `0` scalar `libm` calls). Never present empirical latency histograms as formal static WCET proofs.
5. **G5 — `>128-Bit` Oracles, 0-LSB RTL Parity, Packing & BMOA:**
   * Validate `f32`/`Q1.31`/`Q1.23`/`Q1.15` against `f64` or `>128-bit`; validate `f64` strictly against **`>128-bit`** (`mpmath` 169-bit / Julia `BigFloat`) evaluated on **exact quantized inputs $x_q$**.
   * Gate RTL on `verilator --lint-only -Wall`, fail-loud `dsp-coeff-manifest.schema.json` SHA-256/Parhi checks, `0 LSB` Amaranth/Cocotb scoreboard parity vs. fixed-point golden models, post-synthesis DSP/BRAM packing audits (`targetResourceBudgets`), and SymbiYosys/SVA formal checks for FIFOs/FSMs.
   * Attribute numerical deviations via **BMOA (`<B, M, O>`)** over the 5 deterministic stress families, kept strictly separate from single-process Fisher-Yates **A/A** performance benchmarks.

## 2. Strong-Copyleft Licensing Discipline (See `LICENSING.md`)

Every new file MUST include a valid `SPDX-License-Identifier` matching `REUSE.toml`:
* **`Apache-2.0`** for `spec/`, `docs/`, and root governance files.
* **`GPL-3.0-or-later`** for `crates/`, `targets/`, `sim/`, and `rtl/` *(third-party `GPL-3.0-only` modules such as `Gearmulator` or `jotego` cores remain isolated with original headers intact)*.
* **`CERN-OHL-S-2.0`** for `hardware/`.

**Prohibited:** Non-commercial/source-available code (`PolyForm Noncommercial 1.0.0`, CC-BY-NC), `GPL-2.0-only` code, and proprietary ROMs/firmwares.

## 3. Contract-First Change Protocol

1. Propose schema/register changes in `spec/` first (`*.schema.json`, `*.proto`, `*.rdl`).
2. Keep changes additive whenever possible (One-Version Rule; avoid breaking existing engines, manifests, or FPGA slots).
3. Regenerate derived types/register headers and Amaranth RTL outputs, then verify both provider and consumer tests against the same canonical artifact.
4. Keep Git history clean: concise imperative commit subjects, zero stubs/placeholders, zero proprietary binaries, and no local hostnames or scratch logs.
