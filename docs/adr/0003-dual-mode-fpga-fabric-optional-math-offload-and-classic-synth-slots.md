<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0003: Dual-Mode FPGA Fabric — Optional Math Offload and Expandable Classic Hardware Slots

* **Status:** Accepted
* **Date:** 2026-12-15

## Context

A modular synthesizer workstation spans two fundamentally different FPGA workloads:
1. **Optional Math Acceleration:** Offloading heavy deterministic DSP (polyphase+Farrow resampling, C-slowed SVF cascades, CORDIC/FM operator banks, FDN delay tanks) when the host MCU cannot sustain full polyphony natively.
2. **Expandable Classic Hardware Emulation:** Running cycle-accurate clean-room RTL recreations of classic digital synthesizers (which execute user-supplied original instrument firmware and wave-ROMs) by plugging additional FPGA boards into an expandable backplane.

## Decision

Both workloads share a single **fixed, vendor-neutral SystemVerilog Shell** (`rtl/bridges/` + `spec/synth-fabric-csr.rdl`), hosting **Amaranth-generated Mode A DSP datapaths** (`rtl/core/accel/`, per `ADR-0011`) and **SystemVerilog Mode B classic cores** (`rtl/core/classic_shell/`):

1. **Unified Streaming & Control Fabric:** Internal pipelines use **ARM AMBA AXI4-Stream** (`tdata`/`tvalid`/`tready`/`tlast`), CSR registers are generated from `spec/synth-fabric-csr.rdl`, and inter-board audio transport uses synchronized multi-channel **TDM / Philips I2S** locked to a single master wordclock domain.
2. **Optionality Invariant:** When `fpgaFabric.present == false` (e.g., standalone Motorola Moto G8 `rav` or desktop host), the entire math-offload layer compiles out or falls back transparently to native `fearless_simd` engines in `crates/synth-*`.
3. **Linear Multi-Slot Expansion (`CLASSIC_EMULATION_SLOT`):** Up to 16 slots (`SLOT_ID` `0..15`) may populate a shared TDM backplane. Each slot exposes `CLASSIC_SLOT_CTRL`, `CLASSIC_ROM_BASE`, and `CLASSIC_ROM_LEN` so the host loads legally user-owned firmware/ROM dumps into the slot's external SDRAM/PSRAM before releasing `CLASSIC_CORE_HOLD_RESET`, then routes the slot's TDM audio channels straight into the host workstation mixer and shared FX/spatial bus.
4. **Strict VLSI & CDC Discipline:**
   * All `rtl/core/` datapaths (whether generated via Amaranth `amaranth.lib.wiring` in `rtl/core/accel/` or authored in SystemVerilog `always_ff`/`always_comb`) enforce exact $Q_{m.n}$ bit-growth, convergent round-half-to-even, and symmetric saturation (zero unintended wrap-around).
   * Recursive audio filters (SVF/IIR) obey Parhi's iteration bound $T_\infty$ using **C-slowing** so a single registered DSP pipeline time-multiplexes $C$ voices/channels.
   * Every control-clock (`SPI`/`AXI`) to audio-clock (`MCLK`/`BCLK`) transfer uses Cummings **Gray-code Asynchronous FIFOs** (multi-bit) or 2-FF/3-FF `ASYNC_REG` synchronizers (single-bit), with verified RDC sequencing and zero blind global `set_false_path`.

## Consequences

* Adding classic synthesizer emulation capacity scales linearly by plugging another FPGA board into the TDM backplane rather than rewriting host DSP code.
* Zero proprietary firmware or ROM images are ever committed to the repository (`LEGAL.md`).
