<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0001: Ports and Adapters Five-Layer Modular Architecture

* **Status:** Accepted
* **Date:** 2026-12-15
* **Context:** Mirrors `OpenStrata` ADR-0001 adapted to multi-paradigm audio synthesis and expandable FPGA hardware.

## Context

Monolithic synthesizer codebases tightly couple DSP math, OS audio APIs, GUI state, and vendor-specific FPGA primitives into 2,000+ LOC god-files. That coupling breaks deterministic real-time execution on microcontrollers (`ESP32-P4`, `STM32`), blocks clean porting to high-throughput ARM64 hosts (`Moto G8 rav`), and prevents sharing the same synthesis logic across native SIMD and optional FPGA offload.

## Decision

Adopt a strict **five-layer Ports & Adapters (*Write Core Once, Adapt Everywhere*)** architecture grounded in Parnas (1972) information hiding, Cockburn (2005) hexagonal boundaries, Evans (2003) ubiquitous language, and Ousterhout (2018) deep modules:

1. **Layer 1 — Authoritative Contracts (`spec/`):** JSON Schemas, Protocol Buffers, and SystemRDL CSR maps.
2. **Layer 2 — Pure Core & Engines (`crates/synth-*`):** `#![no_std]`, `#![forbid(unsafe_code)]`, zero-allocation voice orchestration, synthesis engines, resamplers, and spatial/FX bus.
3. **Layer 3 — Execution & Bus Adapters (`crates/driver-*`, `targets/`):** Thin platform adapters bridging OS/RTOS audio I/O, DMA, SIMD dispatch, and optional FPGA SPI/QSPI/TDM transports.
4. **Layer 4 — Portable Gateware (`rtl/core/`, `rtl/bridges/`, `rtl/targets/`):** Vendor-neutral SystemVerilog cores isolated from silicon-specific PLL/DSP/BRAM/pad-ring wrappers.
5. **Layer 5 — Verification & Hardware (`sim/`, `hardware/`):** Verilator/Cocotb/SymbiYosys formal harnesses, `>128-bit` numerical oracles, BMOA audits, and PCB/backplane designs.

## Consequences

* Source files target **150–400 LOC** (mandatory split review above **600–800 LOC**).
* `Apache-2.0` orchestration and contract crates never depend on `MPL-2.0` DSP crates; target binaries wire traits together at the outer adapter edge.
* Existing permissive DSP crates (`rtfft-rs`, `TimeLessFFT`, `rtconv-simd`, `fearless_simd`) can be plugged into Layer 2 without duplicating FFT or partitioned-convolution kernels.
