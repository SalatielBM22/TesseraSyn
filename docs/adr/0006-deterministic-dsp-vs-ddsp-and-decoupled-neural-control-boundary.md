<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0006: Deterministic DSP vs. Strict DDSP and Decoupled Neural Control Boundary

* **Status:** Accepted
* **Date:** 2026-12-15

## Context

Modern sound design increasingly pairs classical DSP with differentiable optimization (DDSP) and neural parameter controllers. Conflating offline differentiable parameter fitting with real-time neural audio generation introduces unbounded latency, aliasing, statistical bias, and stability hazards on embedded/FPGA targets.

## Decision

TesseraSyn enforces a strict three-way paradigm fence (`crates/synth-neural-ctrl/`):

1. **Strict DDSP (Offline Analysis & Patch Fitting Only):** Differentiable oscillators, wavetable dictionaries (Shan et al., 2022, `arXiv:2111.10003`), differentiable FM (DDX7 — Caspe et al., 2022, `arXiv:2208.06169`), differentiable modal banks (`arXiv:2407.05516`), and differentiable FDNs (Dal Santo et al., 2024, `arXiv:2402.11216`; Mezza et al., 2024, `arXiv:2404.00082`) run strictly **offline** (host workstation / Python / Julia) to fit interpretable parameters exported as validated `spec/` presets.
2. **Neural Control of Deterministic DSP (Optional Low-Rate Control Thread):** Lightweight policies predicting expressive performance trajectories (e.g., macro/timbre curves, physical excitation parameters) execute exclusively on a **decoupled control thread at `100–500 Hz`** on capable hosts (`Moto G8 rav`, Linux SBC, Desktop). Outputs pass through boundary clamping, slew-rate limiting (`max_slew_per_sec`), and lock-free SPSC `ControlPacket` rings (`spec/control-packet.proto`). On any deadline overrun, the audio callback seamlessly holds or reverts to a deterministic rule-based fallback (`neural_overrun_fallback = true`).
3. **Direct Neural Audio Synthesis (Out of Hard-RT Core Scope):** Raw waveform/diffusion/flow-matching neural generators are excluded from Layer 2 deterministic callbacks and FPGA cores because they carry finite statistical error floors ($10^{-2}\text{–}10^{-5}$) and violate hard-RT WCET budgets.

## Falsifiability & Evaluation Requirement

No neural controller is merged until deterministic baselines on the exact same DSP graph — **A0** (reference samples), **A1** (manual DSP patch), and **A2** (analytical/physical-rule controller) — satisfy passivity ($E_{n+1} \le E_n$), aliasing, and RT budgets, evaluated on strictly leakage-free instrument/geometry group splits and loudness-matched double-blind **ITU-R BS.1534-3 (MUSHRA)** listening tests.
