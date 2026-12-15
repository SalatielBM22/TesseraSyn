<!-- SPDX-License-Identifier: Apache-2.0 -->

# `spec/` — Authoritative Machine-Checkable Contracts `[WIP]`

* **License:** `Apache-2.0` (`SPDX-License-Identifier: Apache-2.0`).
* **Governance:** Single Source of Truth per boundary (see [`ADR-0002`](../docs/adr/0002-contract-first-plug-and-play-engine-abi-and-capability-routing.md), [`ADR-0011`](../docs/adr/0011-hybrid-amaranth-systemverilog-gateware.md), and [`docs/architecture/contracts-and-interfaces.md`](../docs/architecture/contracts-and-interfaces.md)).

## Contract Artifacts

| File | Format | Boundary Governed |
| :--- | :--- | :--- |
| [`target-capability.schema.json`](target-capability.schema.json) | JSON Schema (2020-12) | Host compute profile, native SIMD ISA, optional FPGA math offload capabilities, and enumerated multi-FPGA classic slots |
| [`engine-manifest.schema.json`](engine-manifest.schema.json) | JSON Schema (2020-12) | Plug-and-play synthesis engine registration, arithmetic precision, anti-aliasing tier, and WCET metadata |
| [`performance-rig.schema.json`](performance-rig.schema.json) | JSON Schema (2020-12) | Multi-part workstation scene (zones, layers, Super-Knob/XY macros, shared FX/spatial bus, atomic swap contract) |
| [`dsp-coeff-manifest.schema.json`](dsp-coeff-manifest.schema.json) | JSON Schema (2020-12) | Pre-quantized `Q_{m.n}` DSP coefficient & VLSI schedule manifests exported by `sim/oracles/` (Python `mpmath` / Julia `BigFloat`) and consumed verbatim by Amaranth Mode A generators in `rtl/core/accel/` (shared with `OpenStrata`) |
| [`control-packet.proto`](control-packet.proto) | Protocol Buffers v3 | Lock-free control-plane (`100–500 Hz` / MIDI 2.0 / MPE / neural policy) to hard-RT audio SPSC packet wire format |
| [`synth-fabric-csr.rdl`](synth-fabric-csr.rdl) | Accellera SystemRDL 2.0 | FPGA Control & Status Registers for optional math offload and expandable multi-slot TDM classic synth shells |

## Change Protocol

1. Never edit Rust structs, C headers, Amaranth generators, or RTL register offsets first and retrofit `spec/` afterward.
2. Prefer additive optional fields (One-Version Rule); document semantic invariants and nullability explicitly.
3. All untrusted external payloads (JSON presets, pre-quantized DSP manifests, MIDI/MPE streams, SPI/QSPI CSR reads, user-supplied ROM descriptors) are validated strictly at system edges ("parse, don't validate").
