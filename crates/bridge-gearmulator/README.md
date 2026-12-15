<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/bridge-gearmulator/` — Layer 3 Optional 64-Bit `dsp56300/gearmulator` Bridge `[WIP]`

* **License:** TesseraSyn adapter glue under `GPL-3.0-or-later`; upstream `dsp56300/gearmulator` submodule remains **`GPL-3.0-only`** with original headers intact (combined distribution follows GPLv3 per [`ADR-0009`](../../docs/adr/0009-strong-copyleft-licensing-and-ecosystem-reuse.md)).
* **Target Restriction:** 64-bit targets only (`targets/moto-g8-rav`, `targets/linux-sbc`, `targets/host-sim`). Strictly excluded from 32-bit MCU builds (`ESP32-P4`, `STM32`).
* **Legal Boundary:** Loads legally user-supplied ROM dumps strictly at runtime — zero vendor ROMs or firmware binaries are stored in Git (`LEGAL.md`).

## Planned Responsibilities

* Wraps `Gearmulator` (`dsp56300`, `mc68k`, `coldfire`, `h8300h`, `sh2`) behind TesseraSyn's `EngineManifest` (`spec/engine-manifest.schema.json`) so classic synths (**Clavia Nord Lead / Rack 2X**, **Access Virus A/B/C/TI**, **Waldorf microQ / MW II / XT**, **Roland JP-8000**, **MT-32 / SC-88 / JD-990**) play inside the 16-part rig and route into `synth-fx-spatial`.
* Isolates all C++ FFI `unsafe` code behind audited, allocation-free audio buffer boundaries.
