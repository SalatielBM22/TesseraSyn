<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0008: High-Precision Oracles, BMOA Attribution, and Anti-Artifact Metrology

* **Status:** Accepted
* **Date:** 2026-12-15

## Context

Validating `f64` kernels against `f64` references only bounds the sum of two rounding errors, evaluating spectra on unquantized analytic tones conflates input quantization with algorithm error, and attributing SIMD differences from disassembly alone leads to false conclusions.

## Decision

1. **Strict Oracle Separation & Quantized-Input Discipline:**
   * `f32`, `Q1.23`, `Q1.31`, and `Q1.15` DSP kernels are validated against `f64` or `>128-bit` oracles.
   * `f64` and `Double64` kernels (filter design, twiddles, K-weighting, Farrow prototype synthesis) are validated strictly against **`>128-bit` oracles** (`mpmath` `mp.dps = 50` / 169-bit or Julia `BigFloat >= 256-bit`) evaluated over the **exact quantized IEEE 754 input samples $x_q$**.
   * Synthesizable RTL (`rtl/core/`) must achieve **0 LSB bit-exact parity** against a bit-accurate fixed-point golden model in Verilator/Cocotb, with that model's error budget certified against the `>128-bit` oracle.
2. **BMOA (`<B, M, O>`) Numerical Attribution:** Separate **Baseline deviation** $D_s = d(y_c, y_s)$ from **Reference error** $E_i = d(y_i, r)$ across the five deterministic stress families (cancellation, large dynamic range, mixed magnitude, near-threshold, near-zero denominator). Treat disassembly as corroborating evidence only — never as causal proof of numerical error, and never conflate BMOA with speedup profiling.
3. **Anti-Artifact Performance & Assembly Auditing:**
   * Every speedup prediction prior to hardware runs is labeled `[ANALYTICAL HYPOTHESIS]`.
   * Benchmarks execute single-process globally interleaved **Fisher-Yates rounds** (`>= 31` publication, `>= 7` CI gate) with an independent **A/A control** and BCa 95% bootstrap CI on core-pinned hardware (`taskset`), plus `>= 2,000–10,000` per-call tail latency samples.
   * Loop-scoped `llvm-objdump -d --demangle` audits confirm `0` inner-loop panic edges (`lo <= addr <= hi`), `0` alloc calls, `0` scalar `libm` calls, `0` vector spills, `0` NEON `fneg`, `0` inner-loop `vzeroupper`, and bounded stack frames (`<= 1024 B` AArch64, `<= 2048 B` x86-64).
4. **Normative Audio & Metrological Reporting:** Enforce **AES17-2020** (`997 Hz` prime tones, `-60 dBFS` notched dynamic range, 4-term Blackman–Harris window), **ITU-R BS.1770-5 / EBU Tech 3341–3342** (`<= 0.05 LU`, `<= 0.1 dBTP`, chunk-size determinism `1..4096`), `>= 10 s` silent decay tail + `-60 dBFS` limit-cycle checks, **ABNT NBR 5891:2014** round-half-to-even reporting, and **JCGM 100:2008 (GUM)** uncertainty propagation.
