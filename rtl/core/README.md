<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/core/` — Vendor-Neutral Dual-Mode Gateware Core `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Architectural Invariants:** Governed by [`ADR-0003`](../../docs/adr/0003-dual-mode-fpga-fabric-optional-math-offload-and-classic-synth-slots.md), [`ADR-0010`](../../docs/adr/0010-yss236-vop3-mode-b-fpga-architecture.md), and [`ADR-0011`](../../docs/adr/0011-hybrid-amaranth-systemverilog-gateware.md).

Zero vendor primitives (`DSP48E1`, `RAMB36E1`, `MMCME2_ADV`, `MULT18X18D`, `ALU54B`, `EHXPLLL`, `MULT18X18`, `ALU54D`, `rPLL`, `ALTPLL`) are permitted anywhere under `rtl/core/`. All internal streaming boundaries follow **ARM AMBA AXI4-Stream** (`IHI 0051B`) and connect to the `PeakRDL`-generated CSR interface (`spec/synth-fabric-csr.rdl`).

## Subdirectories

* **[`accel/`](accel/README.md)** — **Mode A (Amaranth HDL, `amaranth.lib.wiring`):** Math-driven parameterized audio DSP accelerators consuming SHA-256-verified pre-quantized manifests (`spec/dsp-coeff-manifest.schema.json`).
* **[`classic_shell/`](classic_shell/README.md)** — **Mode B (SystemVerilog IEEE 1800-2017):** Expandable classic hardware emulation slot shell, atomic CSR/ROM bridges, and clean-room cores (including [`yss236/`](classic_shell/yss236/README.md)).
