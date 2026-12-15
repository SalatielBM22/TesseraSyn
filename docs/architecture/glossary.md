<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn Ubiquitous Language Glossary

> **Status:** `[WIP, Work In Progress]` — Canonical Vocabulary (Evans, 2003)

All layers of TesseraSyn — `spec/` schemas, SystemRDL registers, Amaranth signatures, SystemVerilog ports, Rust traits/errors, C/C++ Layer 3 bridges, and documentation — MUST use these exact terms, suffixes, and physical units. Synonym drift (e.g., mixing `freq`, `pitch_hz`, and `f0` for the same public parameter) is prohibited.

---

## 1. Domain Nouns, DSP Concepts & Physical Units

| Canonical Term | Canonical Definition | Standard Unit / Type |
| :--- | :--- | :--- |
| **Performance Rig** | Top-level playable workstation scene holding 1–16 Parts, zone splits, macros, and shared FX/spatial buses (`spec/performance-rig.schema.json`). | `PerformanceRig` |
| **Part** | One independently addressable synthesizer channel (MIDI channel, note/velocity zone, engine binding, voice budget, FX sends) within a Performance Rig. | `PartIndex` (`0..15`) |
| **Engine** | A plug-and-play synthesis or emulation module implementing one paradigm (PCM, VA, FM/PM, Wavetable/Cycle, Physical, Granular, or Classic FPGA Slot). | `engineId` |
| **Mode A (Math Offload)** | Optional FPGA execution mode accelerating deterministic DSP operators (Farrow ASRC, C-slowed SVF, FM/CORDIC, FDN) generated via Amaranth HDL behind native traits (`ADR-0011`). | `SLOT_MODE = 1` |
| **Mode B (Classic Slot)** | Expandable FPGA slot executing a clean-room or GPL-3.0-compatible RTL model of classic synthesizer hardware (e.g., `YSS236`, `jt12`, `fx68k`) using user-supplied runtime firmware/ROMs (`ADR-0003`, `ADR-0010`). | `SLOT_MODE = 2` |
| **Mute-Swap** | Click-free, atomic, zero-allocation scene or topology transition using pre-allocated double buffers and bounded fade ramps. | `TransitionPolicy` |
| **SoA (Structure of Arrays)** | Contiguous memory layout grouping identical voice fields across `W` SIMD lanes (`[f32; W]`) to maximize vectorization efficiency ($\eta_{\text{vec}} \to W$) with zero horizontal shuffles. | `f32x4` / `f32x8` |
| **C-Slowing** | Parhi VLSI transformation replacing each unit delay $z^{-1}$ with $z^{-C}$ so a single pipelined DSP slice interleaves $C$ independent TDM audio voices without violating $T_\infty$. | `cSlowFactorC` |
| **TPT / Cytomic SVF** | Topology-Preserving Transform trapezoidal State-Variable Filter with coefficients bounded in `[0, 2]`, unconditionally stable under audio-rate FM. | `cutoff_hz`, `q_factor` |
| **ADAA1 / ADAA2** | First/second-order Antiderivative Antialiasing with $F_1(0) = 0$ and branchless midpoint fallback when $|x_n - x_{n-1}| < \epsilon$. | `latency_samples` (`0.5` / `1.0`) |
| **Modified Farrow ASRC** | Even-length polynomial fractional-delay interpolator centered at half-sample midpoint $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5]$ with symmetric Type-II/IV subfilters (`< -140 dB` imaging behind polyphase upsampling). | $\tilde{\mu} \in [-0.5, 0.5]$ |
| **NUPOLS** | Non-Uniform Partitioned Overlap-Save convolution using Wefers practical partitions (`clearance(i) > 0`) and 3-bin $\sin^2/\cos^2$ spectral IR crossfades. | `clearance > 0` |
| **Unilossless FDN** | Feedback Delay Network with unitary feedback matrix ($U^H U = I$) and decoupled frequency-dependent absorption ($|H_i(\omega)| < 1$). | `t60_s`, `M` lines |
| **Pre-Quantized Coeff Manifest** | Authoritative JSON artifact (`spec/dsp-coeff-manifest.schema.json`) transferring exact $Q_{m.n}$ integer taps, $L_1$-norm bounds, Parhi schedule proofs, and dual SHA-256 hashes from `sim/oracles/` to Amaranth generators. | `dsp-coeff-manifest` |
| **Audio Loudness & Level** | Full-scale digital amplitude (`dBFS`, AES17-2020), inter-sample true peak (`dBTP`, 4× ITU-R BS.1770-5), and integrated loudness (`LUFS`/`LKFS`, EBU R128). | `dBFS`, `dBTP`, `LUFS` |
| **BMOA (`<B, M, O>`)** | Baseline–Mechanism–Outcome attribution separating numerical deviation from a baseline vs. error against a `>128-bit` quantized-input oracle (strictly distinct from cycle/A/A profiling). | `ULP`, `dB`, `L2`/`L_inf` |
| **Empirical Latency vs. WCET** | Measured runtime cycle percentiles (`p50..max` via hardware counters, `EMPIRICAL_PERCENTILES_ONLY`) vs. formal static Worst-Case Execution Time proof (`STATIC_WCET_PROVEN`). | `*_cycles`, `*_ns` |

---

## 2. Fixed-Point Representation Notation ($Q_{m.n}$)

Signed two's-complement format **`Q(m).(n)`** carries 1 sign bit, $m - 1$ integer magnitude bits (0 when $m = 1$), and $n$ fractional bits, with total width $W = m + n$ (aligned identically with `OpenStrata` and `spec/dsp-coeff-manifest.schema.json`):

* **`Q1.15`** (16-bit signed, `i16`): Compact fixed-point audio / control tables (`[-1, 1 - 2^{-15}]`).
* **`Q2.15`** (17-bit signed): `YSS236` gain `g` (`coef` / `t[t]`), fitting Artix-7 `DSP48E1` port `B[17:0]` with exact unity `+1.0` (`ADR-0010`).
* **`Q2.16`** (18-bit signed): Filter/Farrow coefficients exceeding unity (e.g., inverse-sinc compensation), fitting 1× `DSP48E1` / `MULT18X18D` multiplier input.
* **`Q1.23`** (24-bit signed): Primary Mode A FPGA audio sample format, fitting natively into Artix-7 `DSP48E1` port `A[24:0]` with 1 bit of headroom.
* **`Q8.16`** (24-bit signed, `[-128, 128)`): `YSS236` (`VOP3`) internal `r[128]` / `m[64]` register file datapath (`ADR-0010`), paired with `Q9.16` (25-bit) running accumulator `p`.
* **`Q1.31`** (32-bit signed, `i32`): High-dynamic-range CSR parameter transport (`MATH_ACCEL.PARAM_DATA`) and fixed-point host DSP path.

---

## 3. Naming Conventions Across Languages

* **Rust (`crates/*`, `targets/*`):** Follow *Rust API Guidelines* (`C-NAMING`): `as_` (cheap borrow), `to_` (converting/costly), `into_` (consuming), `try_` (fallible), `is_`/`has_` (boolean predicates). Explicit physical unit suffixes (`*_hz`, `*_cents`, `*_db`, `*_dbtp`, `*_samples`, `*_bytes`, `*_ns`, `*_cycles`).
* **SystemVerilog (`rtl/*`):** Lowercase `snake_case`; explicit directional suffixes (`_i` input, `_o` output, `_io` inout), active-low reset suffix `_ni` (`rst_ni`), AXI4-Stream prefixes `s_axis_*` (slave/sink) and `m_axis_*` (master/source), and explicit CDC prefix `cdc_<src>_to_<dst>_*`.
* **Amaranth HDL (`rtl/core/accel/*`):** Python `PascalCase` for `wiring.Component` / `wiring.Signature` classes, `snake_case` for signals/members, explicit `in`/`out` directions via `amaranth.lib.wiring`, and synchronous-reset domain discipline.
* **SystemRDL (`spec/synth-fabric-csr.rdl`):** `UPPER_SNAKE_CASE` for register banks, registers, and bitfields (`FABRIC_CTRL.ATOMIC_COMMIT`, `YSS236_VOP3.VOP3_ATOMIC_DATA`).
* **JSON Schemas (`spec/*.schema.json`) & Protobuf (`spec/control-packet.proto`):** `camelCase` JSON property names with `UPPER_SNAKE_CASE` enum strings; `snake_case` Protobuf field names with prefixed `UPPER_SNAKE_CASE` enum values.
* **Errors (`SynthError`):** Single `#[non_exhaustive]` taxonomy implementing `core::error::Error` (`InvalidParameter`, `SchemaValidationFailed`, `IdempotencyConflict`, `IncompatiblePlan`, `QueueFull`, `BufferOverrun`, `BufferUnderflow`, `BusFault`, `ContractMismatch`, `SlotUnavailable`, `PllUnlockTimeout`, `RomChecksumFailed`).
