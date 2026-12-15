<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/core/classic_shell/` — Mode B Expandable Classic Synthesizer Shell `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Language:** Pure vendor-neutral **SystemVerilog (IEEE 1800-2017)** per [`ADR-0003`](../../../docs/adr/0003-dual-mode-fpga-fabric-optional-math-offload-and-classic-synth-slots.md) and [`ADR-0011`](../../../docs/adr/0011-hybrid-amaranth-systemverilog-gateware.md).
* **Clean-Room & Legal Invariant:** Zero proprietary firmware images, mask ROMs, or commercial wave-ROMs may ever be committed here (`LEGAL.md`). External ROM/table images are loaded strictly at runtime by the user from legally owned hardware via the `CLASSIC_SLOT` / `YSS236_VOP3` CSR windows in `spec/synth-fabric-csr.rdl`.

## Planned Shell Modules & Classic Cores

* `classic_slot_shell.sv` — Fixed vendor-neutral slot wrapper exposing `SLOT_CAPS`, synchronous `HOLD_IN_RESET`, CRC32-verified user-ROM load window (`0x0200` bank), timestamped MIDI FIFO, and phase-locked TDM audio injection.
* **[`yss236/`](yss236/README.md)** — Clean-room Yamaha **`YSS236` (`VOP3`)** 512-step VLIW audio DSP core (`ADR-0010`) supporting `PLG150-AN`, `AN1x`, `FS1R VOP3-1`, and `FS1R VOP3-2` (with external SDRAM) profiles.
* **Third-Party Core Wrappers (`rtl/third_party/` integration):** Thin SystemVerilog adapters wiring GPL-3.0/LGPL-2.1/BSD upstream cores (`jotego/jt12`, `jotego/jt51`, `jotego/jtopl`, `ijor/fx68k`, `J-Core`) to `classic_slot_shell.sv` while keeping upstream files and license headers untouched under `rtl/third_party/`.
