<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-resampler/` — Layer 2 Bandlimited ASRC & Interpolation Primitives `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc`, cross-voice SoA SIMD (`fearless_simd`).
* **Research Specification:** [`docs/dsp/synthesis-engines-research.md`](../../docs/dsp/synthesis-engines-research.md) §1 and [`ADR-0005`](../../docs/adr/0005-multi-paradigm-synthesis-engines-and-shared-fx-spatial-bus.md).

## Planned Responsibilities

* Two-stage **Hybrid Polyphase + Even-Length Modified Farrow ASRC** (Vesma & Saramäki, 2007) centered at half-sample midpoint $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5]$ (Type-II/IV symmetric subfilters, target `< -140 dB` worst-case imaging across 64–256 dense phases).
* **Transposed Farrow** structure (Vesma, Saramäki & Renfors, 2002) for alias-free arbitrary pitch-up decimation ($f_{\text{out}} < f_{\text{in}}$).
* **Unser (1999) B-Splines** ($n = 3, 5$) strictly paired with causal/anti-causal IIR prefiltering and **O-MOMS** (Blu, Thévenaz & Unser, 2001).
* Validated against `>128-bit` quantized-input oracles (`sim/oracles/`) with BMOA (`<B, M, O>`) attribution; naive unprotected Lagrange interpolation is prohibited.
