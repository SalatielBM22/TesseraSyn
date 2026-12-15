<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/driver-fpga-accel/` — Layer 3 Mode A FPGA Math Offload Driver `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`; generic over `embedded-hal` 1.0 (`SpiDevice`) or MMIO register traits.
* **Authoritative Contract:** Generated strictly from [`spec/synth-fabric-csr.rdl`](../../spec/synth-fabric-csr.rdl) (`FABRIC_ID`, `SLOT_CAPS`, `FABRIC_CTRL`, `FABRIC_STATUS`, `TDM_ROUTING`, and `MATH_ACCEL @ 0x0100`).

## Planned Responsibilities

* Probes `FABRIC_ID == 0x5453594E` (`"TSYN"`), `CONTRACT_VER`, and `SLOT_CAPS.CAP_BITMAP` at initialization, failing loudly on contract mismatch.
* Programs Mode A Amaranth accelerator parameter banks (`Q1.31`) with atomic frame-aligned commits (`FABRIC_CTRL.ATOMIC_COMMIT`).
* Monitors sticky saturation, CDC FIFO overflow/underflow, PLL lock, and WCET overrun flags in `FABRIC_STATUS`.
* 100% host-testable via `embedded-hal-mock`.
