<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/patch-catalog-synp/` — Layer 3 Optional Multi-Synth Patch Catalog (`synp`) `[WIP]`

* **License:** TesseraSyn adapter glue under `GPL-3.0-or-later`; upstream `WouterVanNifterick/synp` reference remains **`MIT`** (`ADR-0009`, [`docs/references/reusable-ecosystem.md`](../../docs/references/reusable-ecosystem.md)).
* **Architectural Isolation:** Runs strictly off the audio thread on `std` targets (`moto-g8-rav`, `linux-sbc`, `host-sim`, `desktop-plugin`).

## Planned Responsibilities

* Indexes native `spec/performance-rig.schema.json` presets alongside user-owned DX7/FS1R/LV2/classic patch banks in a searchable SQLite catalog informed by `WouterVanNifterick/synp`.
* Emits validated preset loads through the idempotent atomic Mute-Swap protocol (`idempotencyKey`).
