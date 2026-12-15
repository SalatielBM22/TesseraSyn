<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0005: Multi-Paradigm Synthesis Engines and Shared Spatial, Dynamics & Leveling Bus

* **Status:** Accepted
* **Date:** 2026-12-15

## Context

To surpass single-paradigm embedded synths and match or exceed flagship multi-engine hardware workstations, TesseraSyn must unify heterogeneous sound generators alongside a broadcast-grade shared effects, spatialization, and output-protection bus without duplicating core DSP primitives.

## Decision

### 1. Synthesis Engine Families (`crates/synth-dsp/`, `crates/synth-resampler/`)
* **PCM / Multi-Layer Sampler:** Arbitrary pitch-transposition via two-stage **Hybrid Polyphase + Modified Farrow ASRC** (Vesma & Saramäki, 2007 — `< -140 dB` worst-case imaging across 64–256 fractional phases $\tilde{\mu} \in [-0.5, 0.5]$) and **Transposed Farrow** (Vesma et al., 2002) for alias-free high-ratio decimation; optional IIR-prefiltered B-splines (Unser, 1999) / O-MOMS.
* **Virtual Analog (VA):** Drift-free `u32`/`f64` phase accumulators; **PolyBLEP / 3rd-order integrated B-spline** (Välimäki et al., 2012) and **PolyBLAMP** (Esqueda et al., 2016) oscillators; audio-rate-stable **Cytomic / TPT SVF** (Simper, 2011; Zavalishin, 2018), **ZDF nonlinear ladders** (D'Angelo & Välimäki, 2014) with fixed 2–4 iteration Newton–Raphson/Halley WCET bounds, **MNA R-type Wave Digital Filters** (Werner et al., 2015; Chowdhury, 2022), and **ADAA1/ADAA2 / Stateful ADAA** (Parker et al., 2016; Bilbao et al., 2017; Holters, 2019) with mandatory branchless midpoint fallback (`|dx| < eps`).
* **FM / PM Engine:** 8+ operator thru-zero phase modulation using exact modular `u32` phase accumulation and branchless SLEEF-style Estrin FMA sine approximations (`<= 1 ULP` pitch/tuning tier; `<= 3.5 ULP` waveshaping tier; zero scalar `libm` calls).
* **Wavetable & Pitch-Synchronous Cycle Morphing:** Mip-mapped bandlimited wavetables plus pitch-synchronous single-cycle interpolation (separated attack transient + normalized period cycles + decoupled $f_0(t)$ / $A(t)$ trajectories for 2D Note×Velocity XY morphing).
* **Physical Modeling:** Heterogeneous exciter–resonator–radiation–room graphs combining modal banks, 1D/banded digital waveguides (never forced onto inharmonic percussion), and passive state crossfading ($E_{n+1} \le E_n$).
* **Granular Engine:** COLA/NOLA-verified grain windowing paired with bandlimited Farrow/polyphase pitch resampling to suppress grain-edge aliasing.

### 2. Shared Spatial, Dynamics & Leveling Bus (`crates/synth-fx-spatial/`)
* **Partitioned Convolution (IR Reverb / Cabinet / Acoustic Body):** Delegates ordered/unordered FFT and NUPOLS convolution to clean-room layered crates (`rtconv-simd`, `rtfft-rs` / `TimeLessFFT`) enforcing Wefers (2015) practical partitions (`clearance(i) > 0`) and 3-bin $\sin^2/\cos^2$ frequency-domain IR crossfades.
* **Algorithmic & Hybrid Reverb:** Unilossless orthogonal **FDN** ($M = 4, 8, 16$, $U^H U = I$, decoupled Jot $T_{60}(\omega)$ absorption, tape-like modulation) and **Filtered Velvet Noise (FVN)** ($\ge 2000\text{–}3000$ pulses/s).
* **Spatial Audio:** HOA Ambisonics **AllRAD + max-$r_E$** for speaker arrays, Wigner-D scene rotation, and binaural **MagLS / Masked MagLS** ($f_c \approx 2\text{–}3\text{ kHz}$).
* **Dynamics & Output Protection:** Giannoulis et al. (2012) log-domain feed-forward compressor (detector in dB *after* $C^1$ soft-knee gain computer), piecewise-polynomial ADAA soft clipper, **$O(1)$ zero-overshoot 4× polyphase lookahead true-peak limiter** (Hämäläinen, 2002), and **ITU-R BS.1770-5 / EBU R128** loudness metering (`f64` bilinear-recomputed K-weighting for `fs != 48 kHz`).

## Consequences

* Eliminates Direct Form II biquads under modulation, naive Lagrange resampling, unguarded ADAA divisions, and zero-clearance NUPOLS partitions across every engine in the platform.
