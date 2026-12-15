<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/bridge-vop3/` — Layer 3 Optional `musicastudio/VOP3` (`YSS236`) Bridge & Oracle `[WIP]`

* **License:** TesseraSyn adapter glue under `GPL-3.0-or-later`; upstream `musicastudio/VOP3` remains **`BSD-3-Clause`** with original headers intact (`ADR-0009`, [`docs/references/reusable-ecosystem.md`](../../docs/references/reusable-ecosystem.md)).
* **Target Scope:** 64-bit host/SBC/ARM64 targets (`host-sim`, `linux-sbc`, `moto-g8-rav`) plus offline golden verification harness for Mode B RTL (`rtl/core/classic_shell/yss236/`).

## Planned Responsibilities

* Wraps the `musicastudio/VOP3` C++ emulation core for the **Yamaha `YSS236` (`VOP3`)** DSP (**FS1R**, **AN1x**, **PLG150-AN**, **EX5-AN**; verifying `AsmJit` AArch64 support or pinning the bit-exact C++ interpreter on `Moto G8 rav`).
* Provides the differential reference oracle (`yss236_core.h` / `vop3_jit_check` vectors) verifying the clean-room `98.304 MHz` Mode B SystemVerilog core (`ADR-0010`).
* Loads user-supplied microcode/LUT/ROM images strictly at runtime (`LEGAL.md`).
