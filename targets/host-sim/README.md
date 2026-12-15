<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `targets/host-sim/` — Phase P0 Deterministic Host Simulation & Benchmark Harness `[WIP]`

* **License:** `GPL-3.0-or-later`.
* **Role:** Headless, bit-reproducible offline rendering CLI and verification runner executing identical `crates/synth-*` code against:
  * Automated JSON Schema / Protobuf / SystemRDL contract tests (`spec/`).
  * `>128-bit` quantized-input oracle sweeps (`sim/oracles/`) and BMOA (`<B, M, O>`) 5-family stress suites.
  * AES17-2020 (`997 Hz`, `-60 dBFS` limit-cycle probe, `>= 10 s` silent decay tail, `+6 dBFS` overload + `NaN`/`Inf` recovery) and ITU-R BS.1770-5 / EBU Tech 3341–3342 checks.
  * Core-pinned single-process Fisher-Yates interleaved **A/A benchmarks** with BCa 95% CIs and per-call tail latency (`>= 2,000` calls).
  * Memory/aliasing sanitizers (ASan, UBSan, TSan, Miri).
