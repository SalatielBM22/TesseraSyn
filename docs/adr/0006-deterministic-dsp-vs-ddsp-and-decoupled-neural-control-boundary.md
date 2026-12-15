<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0006: Deterministic DSP vs. Strict DDSP and Decoupled Neural Control Boundary

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** Engel et al. (*ICLR* 2020 — DDSP); Shan et al. (*ICASSP* 2022, `arXiv:2111.10003` — Differentiable Wavetable Synthesis); Caspe et al. (*ISMIR* 2022, `arXiv:2208.06169` — DDX7); DMSP (`arXiv:2407.05516`); DiffMoog (`arXiv:2401.12570`); DiffGFDN (`arXiv:2508.06686`); `OpenStrata` ADR-0005.

## Context

Modern audio machine learning offers compelling tools for automatic patch matching, wavetable/modal parameter extraction, and expressive control, yet conflating neural inference with deterministic real-time DSP destroys WCET predictability, introduces aliasing/statistical error floors ($10^{-2}\text{–}10^{-5}$), and risks instability under rapid modulation.

## Decision

Enforce a non-negotiable three-paradigm separation:

1. **Strict DDSP (Offline Analysis & Patch Extraction Only):** Differentiable operators (differentiable wavetables, DDX7 FM matching, DMSP modal fitting, differentiable FDN RIR matching) execute **offline** during sound design or preset creation to distill target recordings into compact, interpretable, deterministic TesseraSyn patches (`spec/performance-rig.schema.json`).
2. **Neural Control of Deterministic DSP (Optional Decoupled Control Plane — `crates/synth-neural-ctrl`):** On capable targets (`Moto G8 rav`, Desktop, SBC), a lightweight learned policy may run on a **separate lower-rate control thread (100–500 Hz)** emitting bounded `ControlPacket` messages (`spec/control-packet.proto`) over a lock-free SPSC queue into the deterministic audio thread.
   * Every parameter trajectory is subject to **slew-rate clamping** and **energy passivity** ($E_{n+1} \le E_n$) inside the DSP engine.
   * On control-thread deadline overrun, the audio callback never waits — it executes the deterministic `FallbackAction` (`HOLD_LAST_SAFE` or `SLEW_TO_ANALYTICAL_BASELINE`).
3. **Direct Neural Audio Synthesis (Out of Hard-RT Core):** End-to-end raw waveform/diffusion generators are explicitly excluded from TesseraSyn's hard-RT core (`crates/synth-core`, MCU, and FPGA paths).

## Consequences

* **Falsifiability Before Complexity:** No neural controller is accepted unless it demonstrably outperforms deterministic A1 (manual DSP) and A2 (analytical/rule controller on the same DSP graph) baselines on leakage-free group splits and blind ITU-R BS.1534-3 (MUSHRA) evaluation.
* Audio callbacks remain 100% deterministic even if neural inference stalls or is disabled.
