<!-- SPDX-License-Identifier: Apache-2.0 -->

# `spec/` — Authoritative Machine-Checkable Contracts `[WIP]`

* **License:** `Apache-2.0` (`SPDX-License-Identifier: Apache-2.0`).

`spec/` is the **single source of truth** across all TesseraSyn boundaries (Rust core, host UI, embedded firmwares, neural control thread, and FPGA gateware). Handwritten duplicate register tables, mismatched JSON mocks, or undocumented wire layouts are forbidden.

## Canonical Artifacts

| Artifact | Format | Boundary Governed |
| :--- | :--- | :--- |
| [`target-capability.schema.json`](target-capability.schema.json) | JSON Schema 2020-12 | Native CPU/SIMD/RAM profile vs. optional FPGA math accelerator and classic emulation slots |
| [`engine-manifest.schema.json`](engine-manifest.schema.json) | JSON Schema 2020-12 | Plug-and-play synthesis engine registration, polyphony budget, parameter metadata, and offload hooks |
| [`performance-rig.schema.json`](performance-rig.schema.json) | JSON Schema 2020-12 | Multi-part workstation scene (1–16 parts, splits, layers, Super Knob/XY macros, shared FX/spatial buses) |
| [`control-packet.proto`](control-packet.proto) | Protocol Buffers v3 | Lock-free control-plane packets (MIDI 2.0/MPE, UI macros, 100–500 Hz neural control -> audio SPSC) |
| [`synth-fabric-csr.rdl`](synth-fabric-csr.rdl) | SystemRDL 2.0 | FPGA Control & Status Registers (slot discovery, math offload descriptors, classic-slot ROM window, TDM map) |

## Evolution Rules

1. **Contract Before Implementation:** Modify `spec/` first, review the diff, regenerate Rust/C/SystemVerilog headers, then update providers and consumers.
2. **Additive Evolution (One-Version Rule):** Add optional fields or new enum values; never silently change field types, units, or CSR offsets.
3. **Validate at Boundaries Only:** Untrusted external inputs (presets, MIDI, host RPC, SPI/UART frames) are parsed into validated strongly typed structs at system edges (*parse, don't validate*).
