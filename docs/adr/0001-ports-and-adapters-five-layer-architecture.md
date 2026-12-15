<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0001: Ports and Adapters Five-Layer Architecture

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** Parnas (*Commun. ACM*, 1972); Cockburn (*Hexagonal / Ports & Adapters*, 2005); Ousterhout (*A Philosophy of Software Design*, 2018); Evans (*Domain-Driven Design*, 2003); `OpenStrata` ADR-0001.

## Context

Multi-paradigm synthesizer projects frequently degenerate into monolithic host applications tightly coupled to a single OS audio daemon, a single microcontroller SDK, or vendor-specific FPGA IP blocks. TesseraSyn must span embedded MCUs (`ESP32-P4`), mobile ARM64 workstations (`Moto G8 rav`), desktop/SBC hosts, dedicated DSPs (`SHARC+`), and multi-vendor FPGAs (`XC7A50T`, `ECP5`, `GW5A`, `Cyclone`) without duplicating DSP algorithms or scattering `#ifdef`/`#[cfg]` branches through inner loops.

## Decision

Adopt the exact five-layer Ports and Adapters stratification proven in `OpenStrata`:

1. **Layer 1 (`spec/`):** Machine-checkable boundary contracts (JSON Schema, Protobuf, SystemRDL 2.0) — the single source of truth.
2. **Layer 2 (`crates/synth-*`):** Pure `#![no_std]`, `#![forbid(unsafe_code)]`, `no_alloc` Rust core and plug-and-play synthesis/FX engines. Zero OS, HAL, or FPGA-vendor dependencies.
3. **Layer 3 (`crates/driver-*`, `targets/`):** Thin adapters mapping abstract capability traits onto ESP-IDF, Android/Linux ARM64, RTIC/Embassy, SHARC CCES, or FPGA bus drivers.
4. **Layer 4 (`rtl/core/`, `rtl/bridges/`, `rtl/targets/`):** Vendor-neutral IEEE 1800 SystemVerilog DSP and classic-slot shells isolated from thin silicon-specific wrappers (`DSP48E1`, `MULT18X18D`, `MMCME2_ADV`, `EHXPLLL`, pin constraints).
5. **Layer 5 (`sim/`, `hardware/`):** Automated verification (Verilator, Cocotb, SymbiYosys, `>128-bit` oracles, BMOA, A/A benchmarking) and open-hardware schematics/BOM.

## Consequences

* **Enforced Modularity:** Files target 150–400 LOC (split review >600–800 LOC); catch-all utility files are prohibited.
* **Single Ubiquitous Vocabulary:** Units (`_hz`, `_cents`, `_db`, `_samples`), error variants (`#[non_exhaustive]`), and state names are shared identically across Rust, SystemVerilog, C, and documentation.
* **License Boundary Alignment:** Layer boundaries align directly with `Apache-2.0` / `MPL-2.0` / `CERN-OHL-W-2.0` stratification (`REUSE.toml`).
