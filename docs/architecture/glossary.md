<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn Ubiquitous Glossary

One shared vocabulary used identically across `spec/`, `crates/`, `rtl/`, `targets/`, and `docs/`.

| Term | Canonical Definition | Standard Unit / Type |
| :--- | :--- | :--- |
| **Performance Rig** | Top-level playable workstation scene holding 1–16 Parts, zone splits, macros, and shared FX/spatial buses (`spec/performance-rig.schema.json`). | `PerformanceRig` |
| **Part** | One independently addressable synthesizer channel (MIDI channel, note/velocity zone, engine binding, gain, pan) within a Performance Rig. | `PartIndex` (`0..15`) |
| **Engine** | A plug-and-play synthesis module implementing one paradigm (PCM, VA, FM, Wavetable/Cycle, Physical, Granular, or Classic FPGA Slot). | `engineId` |
| **Mode A (Math Offload)** | Optional FPGA execution mode accelerating deterministic DSP operators (Farrow ASRC, C-slowed SVF, FM/CORDIC, FDN) behind native traits. | `SLOT_MODE = 1` |
| **Mode B (Classic Slot)** | Expandable FPGA slot executing a clean-room hardware model of a classic synthesizer using user-supplied runtime firmware/ROMs. | `SLOT_MODE = 2` |
| **Mute-Swap** | Click-free, atomic, zero-allocation scene or topology transition using pre-allocated double buffers and bounded fade ramps. | `transitionPolicy` |
| **SoA (Structure of Arrays)** | Contiguous memory layout grouping identical voice fields across `W` SIMD lanes (`[f32; W]`) to achieve $\eta_{\text{vec}} \to W$ with zero horizontal shuffles. | `f32x4` / `f32x8` |
| **C-Slowing** | Parhi VLSI transformation replacing each unit delay $z^{-1}$ with $z^{-C}$ so a single pipelined DSP slice interleaves $C$ independent TDM audio voices. | `C` voices |
| **TPT / Cytomic SVF** | Topology-Preserving Transform trapezoidal State-Variable Filter with coefficients bounded in `[0, 2]`, stable under audio-rate FM. | `cutoff_hz`, `q_factor` |
| **ADAA1 / ADAA2** | First/second-order Antiderivative Antialiasing with $F_1(0) = 0$ and branchless midpoint fallback when $|x_n - x_{n-1}| < \epsilon$. | `latency_samples` (`0.5` / `1.0`) |
| **Modified Farrow ASRC** | Even-length polynomial fractional-delay interpolator centered at half-sample midpoint $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5]$ with symmetric Type-II/IV subfilters. | $\tilde{\mu} \in [-0.5, 0.5]$ |
| **NUPOLS** | Non-Uniform Partitioned Overlap-Save convolution using Wefers practical partitions (`clearance(i) > 0`) and 3-bin spectral IR crossfades. | `clearance > 0` |
| **Unilossless FDN** | Feedback Delay Network with unitary feedback matrix ($U^H U = I$) and decoupled frequency-dependent absorption ($|H_i(\omega)| < 1$). | $T_{60}(f)$ (`s`) |
| **BMOA (`<B, M, O>`)** | Baseline–Mechanism–Outcome attribution separating numerical deviation from a baseline vs. error against a `>128-bit` quantized-input oracle (strictly distinct from cycle profiling). | `ULP`, `dB`, `L2/L_inf` |
| **Empirical Latency vs. WCET** | Measured runtime cycle percentiles (`p50..max` via hardware counters) vs. formal static Worst-Case Execution Time proof. | `cycles`, `µs` |
