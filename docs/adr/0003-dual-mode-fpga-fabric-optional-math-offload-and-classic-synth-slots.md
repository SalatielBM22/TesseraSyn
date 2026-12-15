<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0003: Dual-Mode FPGA Fabric — Optional Math Offload & Expandable Classic Hardware Slots

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** Parhi (*VLSI Digital Signal Processing Systems*, 1999); Cummings (*SNUG 2002 / 2008* — CDC & Gray Async FIFO); Accellera SystemRDL 2.0; ARM AXI4-Stream (`IHI 0051B`); `OpenStrata` ADR-0003.

## Context

TesseraSyn requires FPGAs to fulfill two distinct engineering roles without maintaining incompatible gateware stacks:
* **Mode A (Optional Math Acceleration):** Accelerating high-polyphony or high-cost mathematical operators (polyphase/Modified Farrow ASRC, C-slowed TDM Cytomic SVF banks, FM/CORDIC operators, FDN delay tanks) when paired with constrained MCUs or extreme polyphony rigs.
* **Mode B (Expandable Classic Synthesizer Emulation):** Allowing users to plug additional FPGA modules into a synchronized multi-slot bus to run clean-room hardware models of classic digital/hybrid synthesizers executing user-supplied original firmware/ROMs in real time.

## Decision

Standardize a single **Fixed FPGA Shell** (`rtl/bridges/` + `spec/synth-fabric-csr.rdl`) across all supported FPGA vendors:

1. **Unified Control & Audio Interconnect:**
   * Control plane: `SPI` / `QSPI` / `AXI4-Lite` translated to canonical CSR registers defined in `spec/synth-fabric-csr.rdl`.
   * Audio plane: Internal vendor-neutral **AXI4-Stream** pipelines bridged externally to a clock-synchronized **multi-slot TDM bus** (plus Philips I2S local codec ports) sharing a single master wordclock (`48 / 96 kHz`).
2. **Strict CDC, RDC & Fixed-Point Hygiene:**
   * Every crossing between host control clock (`SCLK`/`ACLK`) and audio master clock (`MCLK`/`BCLK`) uses Cummings Gray-code Asynchronous FIFOs (multi-bit) or 2-FF/3-FF `ASYNC_REG` synchronizers (single-bit) with documented MTBF.
   * All datapaths enforce exact $Q_{m.n}$ bit-growth, convergent *round-half-to-even*, and symmetric saturation (zero silent truncation bias or wrap-around).
   * Recursive filter banks (`rtl/core/accel/`) apply Parhi's **C-slowing** so a single registered DSP slice pipelines $C$ polyphonic voices in TDM without violating the iteration bound $T_\infty$.
3. **Clean-Room Classic Emulation Boundary:**
   * Mode B slots expose a standard reset/ROM-load window (`CLASSIC_SLOT` bank in `synth-fabric-csr.rdl`) and timestamped MIDI FIFO.
   * Zero proprietary firmware, OS images, or wave-ROMs are committed to the repository (`LEGAL.md`).

## Consequences

* Adding more classic synth emulations or math polyphony scales linearly by attaching additional FPGA boards to the TDM/CSR backplane.
* Core RTL remains 100% portable across Artix-7, ECP5, Gowin, and Cyclone silicon.
