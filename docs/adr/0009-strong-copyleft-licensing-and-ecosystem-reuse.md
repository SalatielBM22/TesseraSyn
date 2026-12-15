<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0009: Strong-Copyleft Licensing (Option A) and Open-Source Ecosystem Reuse

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** `LICENSING.md`; `REUSE.toml`; `docs/references/reusable-ecosystem.md`; GNU GPLv3; CERN-OHL-S-2.0; `dsp56300/gearmulator`; `zynthian/*`; `jotego/jt12`.

## Context

TesseraSyn aims to avoid reinventing mature synthesis engines, low-level classic synthesizer emulators, and verified FPGA audio chips. Many of the strongest open-source components in audio DSP and hardware preservation — including `dsp56300/gearmulator` (`GPL-3.0-only`), `zynthian` (`GPL-3.0-or-later` / `LGPL-3.0`), `surge-synthesizer/sst-*` (`GPL-3.0-or-later`), `asb2m10/dexed` (`GPL-3.0-or-later`), `mamedev/mame` (`GPL-2.0-or-later`), and `jotego/jt12`/`jt51`/`jtopl` (`GPL-3.0`) — use strong copyleft licenses that cannot be merged into weak-copyleft (`MPL-2.0` / `CERN-OHL-W-2.0`) or permissive-only codebases without complex process-isolation barriers.

At the same time, TesseraSyn's hardware backplane and open-source hardware modules benefit from a strong reciprocal open-hardware license (`CERN-OHL-S-2.0`), while machine-checkable boundary schemas (`spec/`) and architecture docs (`docs/`) remain most useful when external tools can consume them permissively.

## Decision

Adopt **Option A (Strong-Copyleft Software & RTL + Strongly Reciprocal Hardware + Permissive Contracts)**:

1. **Software, DSP, Firmware, Verification & Gateware RTL (`crates/`, `targets/`, `sim/`, `rtl/`):** Licensed under **`GPL-3.0-or-later`**.
   * Placing `rtl/` under `GPL-3.0-or-later` (rather than mixing `CERN-OHL-S-2.0` with `GPL-3.0` Verilog inside the same synthesis tree) eliminates copyleft incompatibility when instantiating GPL-3.0 Verilog sound cores (`jotego/jt12`, `jt51`, `jtopl`) and LGPL-2.1 soft CPUs (`ijor/fx68k`) inside TesseraSyn's Mode B classic FPGA shell.
   * Third-party `GPL-3.0-only` software/RTL modules (`gearmulator`, `jotego/*`) are kept in isolated Layer 3 bridges or `rtl/third_party/` submodules with upstream headers intact (the resulting combined binary/bitstream is distributed under GPLv3).
2. **Physical Hardware (`hardware/`):** Licensed under **`CERN-OHL-S-2.0`** (*CERN Open Hardware Licence v2 — Strongly Reciprocal*).
3. **Contracts & Documentation (`spec/`, `docs/`, root governance):** Licensed under **`Apache-2.0`**.
4. **Architectural Isolation of Heavy Third-Party Runtimes:**
   * `dsp56300/gearmulator` (64-bit C++ JIT) and `Zynthian`/LV2 plugin hosting bind strictly at **Layer 3** on 64-bit targets (`targets/moto-g8-rav`, `targets/linux-sbc`, `targets/host-sim`) behind `EngineManifest` — never polluting Layer 2 `#![no_std]` Rust crates or breaking `ESP32-P4`/`STM32` builds.
   * Non-commercial / source-available licenses (e.g., `PolyForm Noncommercial 1.0.0`, such as `ymatrix1/nd-matrix-1`) and `GPL-2.0-only` code remain **strictly prohibited** due to legal incompatibility with GPLv3.

## Consequences

* TesseraSyn can legally reuse, adapt, and compose the strongest GPL/LGPL/MIT/Apache/BSD synthesis crates, C/C++ DSP libraries, emulators, and FPGA audio cores under one coherent strong-copyleft umbrella.
* Classic hardware targets with open or actively reverse-engineered chips (`DSP56300` Nord Lead 2X / Virus / microQ via Gearmulator; `YM2612`/`YM2151`/`OPL` + `68k` via Jotego/`fx68k`; Yamaha `SWP30` via MAME) gain an immediate integration path, while undocumented ASICs (Yamaha PLG `VOP3`/`MDSP`/`DSP-V`) and modern SHARC+ Nord firmware follow explicit HLE or physical TDM daughterboard tracks (`docs/references/reusable-ecosystem.md`).
