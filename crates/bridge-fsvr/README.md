<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/bridge-fsvr/` — Layer 3 Optional `musicastudio/FSVR` (FS1R) Bridge `[WIP]`

* **License:** TesseraSyn adapter glue under `GPL-3.0-or-later`; upstream `musicastudio/FSVR` remains **`GPL-3.0`** with original copyright notices intact (`ADR-0009`, [`docs/references/reusable-ecosystem.md`](../../docs/references/reusable-ecosystem.md)).
* **Target Scope:** 64-bit host/SBC/ARM64 targets (`host-sim`, `linux-sbc`, `moto-g8-rav`). Excluded from 32-bit MCUs (`ESP32-P4`, `STM32`).
* **Legal Boundary:** Requires user-extracted ROM tables supplied strictly at runtime; zero Yamaha factory ROM data or demo songs may be committed (`LEGAL.md`).

## Planned Responsibilities

* Exposes `musicastudio/FSVR` (Yamaha FS1R 8 voiced FM/formant + 8 unvoiced operators, `Fseq`, voice filters, DX/FS1R patch importer) as a plug-and-play `EngineManifest` module feeding `synth-fx-spatial`.
* Selects upstream `AVX2`/`SSE2` kernels on x86-64 and verifies scalar fallback or an AArch64 NEON lane backend on `Moto G8 rav` via core-pinned Fisher-Yates A/A benchmarks.
