<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/bridge-lv2/` — Layer 3 Optional LV2 / Zynthian Interoperability Bridge `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Target Scope:** Linux/ARM64 targets (`targets/linux-sbc`, `targets/moto-g8-rav`, `targets/host-sim`). Strictly excluded from `#![no_std]` MCU targets (`ESP32-P4`, `STM32`).

## Planned Responsibilities

* Hosts **Zynthian**-compatible LV2 synthesis and effects plugins behind TesseraSyn's `EngineManifest` contract (`spec/engine-manifest.schema.json`) so external LV2 instruments participate cleanly in 16-part rigs and `synth-fx-spatial` routing.
* Supports bidirectional interoperability (`docs/references/reusable-ecosystem.md`) without ever coupling Layer 2 `synth-core` to Python, JACK, or LV2 host libraries.
