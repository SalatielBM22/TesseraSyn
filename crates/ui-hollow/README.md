<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/ui-hollow/` — Layer 3 Optional Data-Driven GUI Adapter (`Hollow`) `[WIP]`

* **License:** TesseraSyn adapter glue under `GPL-3.0-or-later`; upstream `musicastudio/Hollow` reference remains **`GPL-3.0`** (`ADR-0009`, [`docs/references/reusable-ecosystem.md`](../../docs/references/reusable-ecosystem.md)).
* **Architectural Isolation:** Strictly confined to the non-RT Layer 3 UI plane; communicates with `synth-core` exclusively via validated `spec/performance-rig.schema.json` scenes and lock-free `spec/control-packet.proto` SPSC updates.

## Planned Responsibilities

* Renders portable workstation and desktop-plugin control panels from declarative JSON layouts + PNG assets using a single software renderer without heavy GPU framework lock-in.
* Binds Super-Knob, 2D XY morphing pads, and per-part engine parameter controls dynamically from `spec/engine-manifest.schema.json`.
