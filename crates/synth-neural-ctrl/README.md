<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-neural-ctrl/` — Layer 3 Optional Decoupled Neural Control Plane `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Architectural Boundary:** Strictly governed by [`ADR-0006`](../../docs/adr/0006-deterministic-dsp-vs-ddsp-and-decoupled-neural-control-boundary.md) (`100–500 Hz` non-RT control thread only; never linked into hard-RT Layer 2 audio callbacks or FPGA cores).

## Planned Responsibilities

* Executes lightweight learned control policies (e.g., expressive macro/physical-excitation trajectories) on capable hosts (`Moto G8 rav`, `linux-sbc`, `host-sim`) off the audio thread.
* Emits bounded `ControlPacket` messages (`spec/control-packet.proto`) over a lock-free `Acquire`/`Release` SPSC ring buffer (`rtrb`), enforcing parameter range clamps and `max_slew_per_sec` passivity bounds.
* Sets `neural_overrun_fallback = true` and yields deterministically to the rule-based/hold baseline whenever control-thread inference misses its deadline.
* Gated on falsifiability against deterministic `A0`/`A1`/`A2` baselines on leakage-free group splits and loudness-matched double-blind **ITU-R BS.1534-3 (MUSHRA)** tests.
