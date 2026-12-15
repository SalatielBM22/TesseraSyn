<!-- SPDX-License-Identifier: Apache-2.0 -->

# Stratified Strong-Copyleft Licensing Policy (`TesseraSyn`)

TesseraSyn adopts **Option A** — a **strong-copyleft** policy for all software, DSP engines, firmware targets, verification harnesses, synthesizable RTL gateware, and physical hardware designs, while keeping machine-checkable boundary contracts (`spec/`) and documentation (`docs/`) permissively licensed under `Apache-2.0` for frictionless external interoperability (see [`ADR-0009`](docs/adr/0009-strong-copyleft-licensing-and-ecosystem-reuse.md)).

## 1. License-to-Layer Matrix

| License (SPDX Identifier) | Scope / Directories | Engineering Rationale | Canonical Text URL |
| :--- | :--- | :--- | :--- |
| **`GPL-3.0-or-later`** *(Primary Software, DSP, Firmware & Gateware RTL License)* | `crates/` (all Rust crates, synthesis engines, drivers, and Layer 3 emulator/plugin bridges), `targets/` (`esp32p4-idf`, `moto-g8-rav`, `host-sim`, `linux-sbc`, `stm32-embassy`, `sharc-cces`, `desktop-plugin`), `sim/` (`cocotb/`, `oracles/`, `formal/`), and `rtl/` (`rtl/core/`, `rtl/bridges/`, `rtl/targets/*`, `.core` manifests) | Strong reciprocal copyleft with direct legal compatibility across the open audio/synthesis and FPGA RTL ecosystem: enables clean integration/reuse of `dsp56300/gearmulator` (`GPL-3.0-only`, combined works under GPLv3), `zynthian` (`GPL-3.0-or-later` / `LGPL-3.0`), `surge-synthesizer/sst-*` (`GPL-3.0-or-later`), `asb2m10/dexed` (`GPL-3.0-or-later`), `mamedev/mame` (`GPL-2.0-or-later`), `FluidSynth` (`LGPL-2.1-or-later`), `jotego/jt12`/`jt51`/`jtopl` (`GPL-3.0`), and `ijor/fx68k` (`LGPL-2.1`) without cross-copyleft friction. | `https://www.gnu.org/licenses/gpl-3.0.html` |
| **`CERN-OHL-S-2.0`** *(Primary Physical Hardware License)* | `hardware/` (schematics, KiCad PCBs, BOMs, codec modules, multi-FPGA TDM backplane, mechanical enclosures) | CERN Open Hardware Licence v2 — **Strongly Reciprocal**: purpose-built strong copyleft for physical electronics, ensuring hardware derivatives and backplane improvements remain open hardware. | `https://cern-ohl.web.cern.ch/` |
| **`Apache-2.0`** *(Authoritative Contracts & Documentation)* | `spec/` (JSON Schemas, Protobuf, SystemRDL 2.0), `docs/`, root governance files (`README.md`, `LEGAL.md`, `LICENSING.md`, `CONTRIBUTING.md`, `REUSE.toml`, `NOTICE`, `.gitignore`) | Permissive with explicit patent grant; allows third-party tools, DAWs, patch editors, and verification scripts to parse TesseraSyn's schemas and specifications freely. | `https://www.apache.org/licenses/LICENSE-2.0` |

## 2. SPDX File Header Convention

Every source, schema, RTL, and documentation file must carry an explicit `SPDX-License-Identifier` matching `REUSE.toml`:

* **Contracts & Docs (`Apache-2.0`):**
  * SystemRDL / Protobuf: `// SPDX-License-Identifier: Apache-2.0`
  * Markdown: `<!-- SPDX-License-Identifier: Apache-2.0 -->`
  * JSON / TOML: governed by `REUSE.toml`
* **Software, DSP, Firmware, Verification & Gateware RTL (`GPL-3.0-or-later`):**
  * Rust / C / C++ / SystemVerilog / SVA: `// SPDX-License-Identifier: GPL-3.0-or-later`
  * Python / Julia / Shell / Constraints (`.xdc`, `.lpf`, `.sdc`, `.cst`): `# SPDX-License-Identifier: GPL-3.0-or-later`
* **Physical Hardware Artifacts (`CERN-OHL-S-2.0`):**
  * Markdown / KiCad / BOM / Scripts under `hardware/`: `CERN-OHL-S-2.0`

## 3. Third-Party Compatibility & Prohibited Licenses

1. **Permitted Inbound Licenses (Software & RTL):** `GPL-3.0-or-later`, `GPL-3.0-only` (combined works distributed under GPL-3.0 terms; isolate `GPL-3.0-only` code in dedicated crates/submodules with original headers intact), `GPL-2.0-or-later`, `LGPL-2.1-or-later`, `LGPL-3.0-or-later`, `MPL-2.0`, `Apache-2.0`, `MIT`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `BSL-1.0`.
2. **Strictly Prohibited Inbound Licenses:**
   * **Non-commercial / Source-Available licenses** (e.g., `PolyForm Noncommercial 1.0.0`, CC-BY-NC, custom "personal use only" terms — such as `ymatrix1/nd-matrix-1`): these impose further restrictions incompatible with GPLv3 Section 7/10 and **must never** be copied or statically linked into TesseraSyn.
   * **`GPL-2.0-only`** (without *"or later"*): incompatible with `GPL-3.0`.
   * **Proprietary binaries/ROMs:** Zero copyrighted synthesizer firmware, mask ROMs, or commercial sample banks may ever be committed to Git ([LEGAL.md](LEGAL.md)).
3. **Submodule Provenance:** Third-party RTL or C/C++ cores integrated directly (e.g., `rtl/third_party/jt12/`, `crates/bridge-gearmulator/`) MUST preserve upstream copyright notices, license files, and exact SPDX identifiers.
