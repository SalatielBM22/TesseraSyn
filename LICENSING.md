<!-- SPDX-License-Identifier: Apache-2.0 -->

# Stratified Licensing Policy (`TesseraSyn`)

TesseraSyn mirrors the stratified open-source and open-hardware licensing model established in `OpenStrata`, aligning legal boundaries with physical and architectural layers so that contracts and generic core abstractions remain maximally permissive while DSP kernels, runtime targets, and physical hardware/RTL retain file-level reciprocity.

## 1. License-to-Layer Matrix

| License (SPDX Identifier) | Scope / Directories | Engineering Rationale | Canonical Text URL |
| :--- | :--- | :--- | :--- |
| **`MPL-2.0`** *(Primary Software & DSP License)* | `crates/synth-resampler/`, `crates/synth-engine-*`, `crates/synth-fx-spatial/`, `crates/synth-neural-ctrl/`, `targets/` (`esp32p4-idf`, `moto-g8-rav`, `host-sim`, `linux-sbc`, `stm32-embassy`, `sharc-cces`, `desktop-plugin`), `sim/cocotb/`, `sim/oracles/` | File-level weak copyleft: modifications to TesseraSyn's DSP synthesis engines, platform adapters, and verification oracles must be shared under `MPL-2.0`, while remaining compatible with `Apache-2.0` and `GPL-3.0` Larger Works. | `https://www.mozilla.org/en-US/MPL/2.0/` |
| **`CERN-OHL-W-2.0`** *(Primary Hardware & Gateware License)* | `hardware/` (schematics, KiCad PCB, BOM, TDM backplane), `rtl/` (`rtl/core/`, `rtl/bridges/`, `rtl/targets/*`, `.core` manifests), `sim/formal/` | CERN Open Hardware Licence v2 (Weakly Reciprocal): designed specifically for physical electronics and synthesizable HDL/RTL; requires sharing modifications to covered gateware/hardware files while permitting integration alongside permissive blocks. | `https://cern-ohl.web.cern.ch/` |
| **`Apache-2.0`** *(Contracts, Core Traits, Generic Drivers & Docs)* | `spec/` (JSON Schemas, Protobuf, SystemRDL 2.0), `crates/synth-contract/`, `crates/synth-core/`, `crates/driver-*`, `docs/`, root governance files (`README.md`, `LEGAL.md`, `LICENSING.md`, `CONTRIBUTING.md`, `REUSE.toml`, `NOTICE`) | Permissive with explicit patent grant/retaliation, `NOTICE` attribution retention, and trademark clarity; enables third parties to build compatible plug-and-play synthesis engines, FPGA slot shells, and host UIs without license friction. | `https://www.apache.org/licenses/LICENSE-2.0` |

## 2. SPDX File Header Convention

Every source, schema, RTL, and documentation file must carry an explicit `SPDX-License-Identifier` matching `REUSE.toml`:

* **Contracts, Core Traits, Drivers & Docs (`Apache-2.0`):**
  * Rust / C / SystemRDL / Protobuf: `// SPDX-License-Identifier: Apache-2.0`
  * Markdown / HTML: `<!-- SPDX-License-Identifier: Apache-2.0 -->`
  * JSON / TOML / YAML: governed by `REUSE.toml`
* **DSP Engines, Targets & Oracles (`MPL-2.0`):**
  * Rust / C / C++: `// SPDX-License-Identifier: MPL-2.0`
  * Python / Julia / Shell: `# SPDX-License-Identifier: MPL-2.0`
* **RTL Gateware & Hardware Artifacts (`CERN-OHL-W-2.0`):**
  * SystemVerilog / SVA: `// SPDX-License-Identifier: CERN-OHL-W-2.0`
  * Constraints (`.xdc`, `.lpf`, `.sdc`, `.cst`): `# SPDX-License-Identifier: CERN-OHL-W-2.0`

## 3. Dependency Direction & Clean-Room Invariants

1. **Strict Dependency Direction:** `Apache-2.0` crates (`synth-contract`, `synth-core`, `driver-*`) MUST NOT depend on `MPL-2.0` crates. Synthesis engines (`MPL-2.0`) depend downward on `synth-contract` and `synth-core` (`Apache-2.0`).
2. **Zero Copyleft Contamination:** Strong-copyleft (`GPL`, `AGPL`) source code (such as GPLv3 software synthesizers or emulators) MUST NEVER be copied or paraphrased into TesseraSyn crates or RTL. When studying algorithms published in academic papers or third-party projects, derive implementations strictly from primary mathematical equations, public IC datasheets, and clean-room specifications.
3. **Zero Proprietary Binary Assets:** No copyrighted synthesizer firmware, mask ROM dumps, wavetable ROMs, or commercial sample libraries may ever be committed to this repository (see [LEGAL.md](LEGAL.md)).
