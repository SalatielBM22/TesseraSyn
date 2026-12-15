<!-- SPDX-License-Identifier: Apache-2.0 -->

# Synthesis Engines Research Specification `[WIP]`

This document locks the mathematical models, numerical stability invariants, anti-aliasing strategies, and hardware acceleration opportunities for TesseraSyn's six native synthesis paradigms (plus Mode B classic FPGA slots).

---

## 1. PCM / Multisample Engine (`crates/synth-engine-pcm` + `crates/synth-resampler`)

* **Core Problem:** Transposing multi-layer instrument recordings across wide pitch ranges and continuous vibrato/pitch-bend without spectral imaging (`> -140 dB` target) or high-frequency passband droop.
* **Canonical Architecture:**
  * **Two-Stage Hybrid Polyphase + Modified Farrow ASRC** (Farrow, 1988; Vesma & Saramäki, 2007): Fixed $2\times\text{–}8\times$ minimax/Kaiser polyphase upsampler (with explicit prototype **gain $L$**) cascading into an even-length ($N = 6\text{–}12$) polynomial Modified Farrow interpolator ($P = 3\text{–}5$) centered at the half-sample midpoint $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5]$. Centering enforces Type-II symmetry (even $p$) and Type-IV antisymmetry (odd $p$), halving multipliers via pre-adders and Horner evaluation.
  * **Arbitrary Pitch-Up (Decimation, $f_{\text{out}} < f_{\text{in}}$):** Uses the **Transposed Farrow structure** (Vesma, Saramäki & Renfors, 2002) or pre-filtered mip-map octaves so the anti-aliasing stopband scales automatically with transposition ratio.
  * **Smooth Interpolation Alternative:** Unser (1999) B-splines ($n = 3, 5$) **strictly paired** with their causal + anti-causal IIR prefilter $(b^n)^{-1}(z)$ (precomputed offline on sample import) or Blu–Thévenaz–Unser (2001) O-MOMS.
  * **Rejected Anti-Patterns:** Naive linear or time-domain Lagrange/Hermite interpolation (`-20` to `-40 dB` HF imaging).
* **FPGA Mode A Mapping (`XC7A50T`):** Subfilter pre-adders map natively onto `DSP48E1`'s 25-bit pre-adder (`D ± A`) + `25×18` multiplier + 48-bit accumulator.

---

## 2. Virtual Analog (VA) Engine (`crates/synth-engine-va`)

* **Drift-Free Phase Accumulation:** Store oscillator phase in `u32` (exact modular wrapping modulo $2^{32}$) or `f64`, converting to `f32` only during waveform/residual evaluation to eliminate low-frequency pitch quantization.
* **Alias-Free Oscillators:**
  * **Sawtooth & Pulse ($C^0$ step discontinuities):** 2-point PolyBLEP and 4-point 3rd-order integrated B-spline residuals scaled by exact fractional delay $D = \phi / \Delta\phi$ (Välimäki, Pekonen & Nam, *JASA* 2012), perceptually alias-free up to `7.8 kHz` @ `44.1 kHz`.
  * **Triangle & Polygonal ($C^1$ slope discontinuities):** PolyBLAMP residual cancelling derivative jumps (Esqueda, Välimäki & Bilbao, *IEEE/ACM TASLP* 2016) achieving `~80 dB` SNR without oversampling.
  * **Hard Sync:** Scale BLEP ($\Delta y$) and BLAMP ($\Delta y'$) by exact fractional reset instant.
* **Audio-Rate Modulated VA Filters:**
  * **Cytomic / TPT Trapezoidal SVF** (Zavalishin, 2018; Simper, 2011–2013): $a_1 = 1/(1 + g(g + k))$, $a_2 = g a_1$, $a_3 = g a_2 \in [0, 2]$; orthogonal cutoff/Q under audio-rate FM and simultaneous LP/BP/HP/Notch/Shelf outputs. Direct Form II is **strictly prohibited** for modulated filters.
  * **Nonlinear Moog & Diode Ladders:** ZDF trapezoidal discretization (D'Angelo & Välimäki, *IEEE/ACM TASLP* 2014) solved with a **fixed iteration cap (`2–4` Newton–Raphson/Halley steps)** to guarantee deterministic WCET.
  * **Wave Digital Filters (WDF):** Arbitrary multiport tone stacks and nonlinear diode clippers modeled via Modified Nodal Analysis (MNA) R-type adaptors (Werner, Smith & Abel, *DAFx-15*) and Vector WDF two-port extensions (Bernardini, Maffezzoni & Sarti, *IEEE TCAS-I*), preserving energetic passivity.
* **Antiderivative Antialiasing (ADAA):**
  * ADAA1 and ADAA2 (Parker, Zavalishin & Le Bivic, *DAFx-16*; Bilbao et al., *IEEE SPL* 2017) plus Stateful ADAA (Holters, 2019) inside feedback loops.
  * **Mandatory Guard:** Enforce $F_1(0) = 0$ and branchless SIMD fallback to $f((x_n + x_{n-1})/2)$ whenever $|x_n - x_{n-1}| < \epsilon$ (`1e-5` in `f32`, `1e-9` in `f64`).
* **FPGA Mode A Mapping:** C-slowed Cytomic SVF banks time-multiplex $C$ polyphonic voices across a single registered `DSP48E1` pipeline without violating Parhi's iteration bound $T_\infty$.

---

## 3. FM / PM Synthesis Engine (`crates/synth-engine-fm`)

* **Architecture:** 6-to-8-operator arbitrary routing matrix supporting classic DX-style algorithms and free feedback topologies using **thru-zero Phase Modulation (PM)** for pitch-stable modulation depth.
* **Branchless SIMD Transcendentals:** Zero scalar `libm` (`sinf`/`expf`) calls inside sample loops; implement SLEEF-style (Shibata & Petrogalli, *IEEE TPDS* 2020) Cody-Waite range reduction + Estrin FMA minimax polynomials (`<= 1 ULP` for pitch/ratio tables, `<= 3.5 ULP` for oscillator/waveshaping paths).
* **Offline DDSP Preset Extraction:** Connects offline to differentiable FM inversion (e.g., DDX7 — Caspe, McPherson & Sandler, `arXiv:2208.06169`; DiffMoog — `arXiv:2401.12570`) to generate compact deterministic FM patches without embedding neural inference in the audio loop.
* **FPGA Mode A Mapping:** Time-division multiplexed pipelined circular CORDIC (pre-scaled by exact $1/K_n \approx 0.607253$) driving high-polyphony operator banks (`arXiv:2502.00231` TDM CORDIC precedent).

---

## 4. Wavetable & Pitch-Synchronous Cycle Morphing Engine (`crates/synth-engine-wavetable`)

* **Mip-Mapped Wavetable:** Bandlimited octave/half-octave mip-map tables preventing harmonic foldover at high MIDI notes, indexed by a `u32` phase accumulator with cubic/Hermite or Farrow intra-table interpolation and linear/cosine inter-frame morphing.
* **Pitch-Synchronous Cycle Morphing (UltraWave-Class / Differentiable Wavetable):**
  * **Offline Analysis:** Decompose source recordings into normalized single-cycle waveforms, fundamental pitch trajectory $f_0(t)$, amplitude envelope $A(t)$, and a decoupled transient attack sample (avoiding Phase Vocoder *phasiness* and transient smearing), optionally refined via Differentiable Wavetable Synthesis (`arXiv:2111.10003`, Shan et al., *ICASSP* 2022).
  * **Real-Time Synthesis:** A phase accumulator ($\phi[n] = (\phi[n-1] + f_0[n]/f_s) \bmod 1$) scans single-cycle frames while interpolating cycles across Time, Velocity, Note Range, and 2D **Note × Velocity XY** grids, with independent parameter locking (e.g., preserving source A's $f_0(t)$ while morphing timbre/cycles with source B).

---

## 5. Physical Modeling & Neuro-Physical Engine (`crates/synth-engine-physical`)

* **Heterogeneous Exciter–Resonator–Radiation Graph:**
  * Rejects blind 1D waveguide stacking across every timbre; composes exciters (bow, pluck, strike, reed/air-jet) with the physically matched resonator: **1D/banded digital waveguides** (strings, bores, bars) or **modal banks** (membranes, plates, bells).
  * Enforces global time-varying passivity ($E_{n+1} \le E_n$ under zero excitation) and smooth state crossfading on topology switches.
  * Supports offline modal/physical parameter fitting via Differentiable Modal Synthesis (`arXiv:2407.05516` — DMSP) and Perceptual–Neural–Physical sound matching (`DOI: 10.1109/icassp49357.2023.10095391`), executed at runtime strictly as deterministic DSP or via the decoupled 100–500 Hz neural control thread (`ADR-0006`).

---

## 6. Granular Engine (`crates/synth-engine-granular`)

* **Windowing & Phase Discipline:** Enforces **COLA/NOLA** window overlap constraints (Hann / Blackman-Harris / Tukey) with explicit dual synthesis normalization to prevent amplitude modulation ripple during dense grain clouds.
* **Bandlimited Grain Playback:** Reuses `synth-resampler` (Modified/Transposed Farrow) per active grain voice arranged in SoA SIMD lanes (`W` grains processed simultaneously) with deterministic voice-stealing bounds.

---

## 7. SIMD & Codegen Invariants (All Native Engines)

* **Cross-Voice SoA Layout:** Pack `W = 4/8/16` simultaneous voices per vector register (`fearless_simd`) for $\eta_{\text{vec}} \to W$ and zero horizontal shuffles.
* **Register-File Budgeting:** Respect 32 vector registers on AArch64 NEON (`Moto G8 rav`) vs. 16 YMM registers on x86-64 AVX2 (`KB = 1`, shallow `.zip()` chains, `simd.vectorize` wrapper on every `#[inline(never)]` SIMD function, `(-a).mul_add(b, c)` to eliminate NEON `fneg`).
* **Subnormal & Non-Finite Hygiene:** Portable denormal guards in every feedback state + `NaN`/`Inf` sanitization at block boundaries.
