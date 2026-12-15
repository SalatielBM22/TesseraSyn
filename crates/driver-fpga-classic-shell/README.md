<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/driver-fpga-classic-shell/` — Layer 3 Mode B Classic Slot & `YSS236` CSR Driver `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`; generic over `embedded-hal` 1.0 (`SpiDevice`) or QSPI/MMIO bus traits.
* **Authoritative Contract:** Derived strictly from [`spec/synth-fabric-csr.rdl`](../../spec/synth-fabric-csr.rdl) (`CLASSIC_SLOT @ 0x0200` and additive `YSS236_VOP3 @ 0x0300` bank per [`ADR-0010`](../../docs/adr/0010-yss236-vop3-mode-b-fpga-architecture.md)).

## Planned Responsibilities

* Enumerates attached Mode B FPGA slots (`SLOT_ID 0..15`) on the multi-FPGA TDM backplane and assigns non-overlapping TDM channel ranges.
* Streams legally user-supplied external firmware/ROM/LUT images into the slot ROM window (`CLASSIC_SLOT` or `VOP3_EXT_MEM_ADDR`/`DATA`) while held in synchronous reset, verifying `IMAGE_CRC32_VALID` before releasing execution.
* Drives the race-free atomic `{SELECT_WORD, TARGET_REG, DATA_WORD}` Gray CDC FIFO register window (`VOP3_ATOMIC_SELECT` / `VOP3_ATOMIC_DATA`) and timestamped `MIDI_TX_FIFO`.
* 100% host-testable via `embedded-hal-mock`; contains zero proprietary ROMs (`LEGAL.md`).
