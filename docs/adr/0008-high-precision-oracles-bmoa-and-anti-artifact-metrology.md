<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0008: High-Precision Oracles (`>128-Bit`), BMOA Attribution, and Anti-Artifact Metrology

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** IEEE Std 754-2019; Muller et al. (*Handbook of Floating-Point Arithmetic*, 2018); Joldes, Muller & Popescu (*ACM TOMS*, 2017); AES17-2020; ITU-R BS.1770-5; EBU Tech 3341/3342; ABNT NBR 5891:2014; JCGM 100:2008 (GUM); Jiang et al. (`arXiv:2607.27270v1` `[Preprint]` — BMOA).

## Context

Validating optimized SIMD or FPGA fixed-point DSP kernels against a same-precision `f64` reference only bounds the sum of two rounding errors, while informal speed benchmarks suffer from thermal drift, layout bias, and frequency scaling. Furthermore, compiler FMA contractions or SIMD reordering are frequently misdiagnosed as accuracy regressions without distinguishing baseline deviation from true reference error.

## Decision

1. **Strict Quantized-Input Oracle Hierarchy:**
   * `f32`, `Q1.31`, `Q1.15`, and FPGA fixed-point datapaths are validated against `f64` and `>128-bit` references, with **0 LSB** bit-exact parity required between RTL (`sim/cocotb`, Verilator) and the fixed-point golden model.
   * `f64` and `Double64` kernels are validated **strictly against `>128-bit` oracles** (`mpmath` `mp.dps = 50` / 169-bit or Julia `BigFloat >= 256-bit`) evaluated on the **exact quantized IEEE 754 input samples $x_q$**, never unquantized ideal analytic signals.
2. **BMOA (`<B, M, O>`) Numerical Attribution:**
   * Separate **Baseline deviation** $D_s = d(y_c, y_s)$ from **Reference error** $E_i = d(y_i, r)$ via paired ablations across the 5 deterministic stress families (cancellation, large dynamic range, mixed magnitude, near-threshold, near-zero denominator).
   * Treat disassembly (`llvm-objdump -d --demangle`) as corroborating evidence, never as sole causal proof, and keep numerical BMOA records strictly separate from performance profiling.
3. **Normative Audio & Anti-Artifact Performance Metrology:**
   * Audio tests use AES17-2020 prime tones (`997 Hz`), `-60 dBFS` dynamic-range/limit-cycle probes, `>= 10 s` silent decay tails (denormal check), `+6 dBFS` overload + `NaN`/`Inf` recovery, and ITU-R BS.1770-5 / EBU Tech 3341–3342 compliance (`<= 0.05 LU`, `<= 0.1 dBTP`).
   * Performance claims require core-pinned single-process **Fisher-Yates interleaved A/A rounds** (`>= 31` publication / `>= 7` gate), BCa 95% bootstrap CIs (`WITHIN_AA_NOISE` check), and per-call tail latency (`>= 2,000` calls). Unmeasured predictions are labeled `[ANALYTICAL HYPOTHESIS]`.
   * Published technical tables apply **ABNT NBR 5891:2014** half-to-even rounding and **JCGM GUM** uncertainty propagation while preserving unrounded raw CSVs.

## Consequences

* Prevents false claims of accuracy or speedup across SIMD, MCU, and FPGA backends.
* Establishes reproducible, publication-grade metrology from day one.
