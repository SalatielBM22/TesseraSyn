<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0005: Multi-Paradigm Synthesis Engines and Shared FX/Spatial/Leveling Bus

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** Välimäki et al. (*JASA* 2012); Esqueda et al. (*IEEE/ACM TASLP* 2016); Zavalishin (2018); Simper/Cytomic (2011); Vesma & Saramäki (*CSSP* 2007); Wefers (2015); Schlecht & Habets (*IEEE/ACM TASLP* 2019); Giannoulis et al. (*JAES* 2012); ITU-R BS.1770-5.

## Context

Commercial workstations achieve musical depth by combining multiple specialized synthesis engines feeding a unified modulation matrix, reverb/spatial engine, and broadcast-safe mastering output chain. TesseraSyn must deliver this breadth while preserving strict `#![no_std]`/`no_alloc` real-time guarantees and avoiding algorithm duplication across the ecosystem.

## Decision

Organize Layer 2 into orthogonal, plug-and-play synthesis crates feeding a shared FX/Spatial/Dynamics bus:

1. **PCM / Multisample (`synth-engine-pcm` + `synth-resampler`):** Hybrid Polyphase + Minimax Modified/Transposed Farrow ASRC (`< -140 dB` image rejection, exact half-sample midpoint $\tilde{\mu} = \mu - 0.5$) and Unser IIR-prefiltered B-splines; strictly prohibits naive Lagrange interpolation at high transposition ratios.
2. **Virtual Analog (`synth-engine-va`):** `u32`/`f64` phase accumulators, PolyBLEP / 3rd-order integrated B-spline ($C^0$) and PolyBLAMP ($C^1$) oscillators, Cytomic/TPT SVF (bounded `[0, 2]` coefficients under audio-rate FM), ZDF Moog/Diode ladders with fixed-iteration (`2–4`) Newton–Raphson/Halley solvers, MNA R-type WDF circuits, and branchless ADAA1/ADAA2 (`F1(0)=0`, `|dx| < eps` midpoint fallback).
3. **FM / PM (`synth-engine-fm`):** Multi-operator thru-zero phase modulation with drift-free `u32` phase, SLEEF-style branchless Estrin FMA transcendentals (zero scalar `libm` calls), and passivity-bounded self-feedback.
4. **Wavetable & Pitch-Synchronous Cycle Morphing (`synth-engine-wavetable`):** Mip-mapped bandlimited wavetables plus pitch-synchronous single-cycle interpolation ($f_0(t)$ curve + $A(t)$ envelope + decoupled attack transient + 2D Note×Velocity XY morphing).
5. **Physical Modeling (`synth-engine-physical`):** Heterogeneous exciter–resonator–radiation graphs combining modal banks, 1D/banded digital waveguides (never blindly forced onto inharmonic percussion), and passive state crossfading.
6. **Granular (`synth-engine-granular`):** COLA/NOLA dual-window grain clouds coupled to bandlimited Farrow/polyphase pitch shifting.
7. **Shared FX, Spatial, Dynamics & Leveling (`synth-fx-spatial`):** Reuses layered FFT/convolution primitives (`rtfft-rs` / `TimeLessFFT`, `rtconv-simd` with Wefers practical NUPOLS `clearance > 0` and 3-bin spectral crossfades), unilossless/differentiable FDNs ($U^H U = I$, decoupled $T_{60}(f)$, tape-like modulation), Filtered Velvet Noise, HOA AllRAD + binaural MagLS, Giannoulis log-domain feed-forward compressor, ADAA soft clipper, $O(1)$ zero-overshoot `4×` true-peak lookahead limiter, and ITU-R BS.1770-5 metering.

## Consequences

* Cross-voice **SoA** SIMD layouts (`fearless_simd`) maximize vectorization efficiency ($\eta_{\text{vec}} \to W$) with zero horizontal shuffles.
* Every engine inherits the same mastering protection and loudness compliance chain automatically.
