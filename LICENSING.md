<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn Stratified Licensing Policy

TesseraSyn adopts the same three-tier stratified open-source licensing model used in `OpenStrata`, enforced machine-readably via [`REUSE.toml`](REUSE.toml).

## 1. Stratified License Matrix

| License (SPDX Identifier) | Scope / Directories | Engineering Rationale | Canonical Text URL |
| :--- | :--- | :--- | :--- |
| **`Apache-2.0`** | `spec/`, `docs/`, `README.md`, `LEGAL.md`, `LICENSING.md`, `CONTRIBUTING.md`, `REUSE.toml`, `NOTICE`, `.github/`, `crates/synth-contract/`, `crates/synth-core/`, `crates/driver-fpga-accel/`, `crates/driver-fpga-classic-shell/` | Permissive adoption of machine-checkable contracts, core orchestration traits, and hardware-agnostic bus drivers across open and commercial ecosystems, with explicit patent grant. | https://spdx.org/licenses/Apache-2.0.html |
| **`MPL-2.0`** | `crates/synth-dsp/`, `crates/synth-resampler/`, `crates/synth-fx-spatial/`, `crates/synth-neural-ctrl/`, `targets/`, `sim/cocotb/`, `sim/oracles/` | File-level weak copyleft: improvements to DSP engines, resamplers, spatial/dynamics kernels, and board firmware remain open while allowing clean linking into larger applications without viral propagation. | https://spdx.org/licenses/MPL-2.0.html |
| **`CERN-OHL-W-2.0`** | `rtl/`, `hardware/`, `sim/formal/` | Weakly reciprocal open-hardware license specifically drafted for synthesizable RTL gateware, FPGA shells, PCB schematics, and formal hardware assertions. | https://spdx.org/licenses/CERN-OHL-W-2.0.html |

## 2. Dependency Direction & License Hygiene Rules

1. **No Reverse Copyleft Contamination:** `Apache-2.0` crates (`synth-contract`, `synth-core`, `driver-*`) MUST NOT depend directly on `MPL-2.0` crates (`synth-dsp`, `synth-resampler`, `synth-fx-spatial`, `synth-neural-ctrl`). Composition happens strictly in `targets/` (or higher-level integration crates) via trait injection.
2. **Clean-Room Provenance (No GPL/AGPL Code Copying):** Studying mathematical equations from peer-reviewed papers (IEEE, DAFx, JAES, JASA, arXiv) is encouraged, but copying source code from GPL/AGPL synthesizers or proprietary reverse-engineered dumps is strictly prohibited.
3. **Permissive Reference Libraries Allowed for Study/Reuse:** Clean-room adaptation or dependency on compatible permissive crates/libraries (e.g., `Apache-2.0`, `MIT`, `BSD-3-Clause`, `BSL-1.0` such as `rtfft-rs`, `TimeLessFFT`, `rtconv-simd`, `fearless_simd`, `chowdsp_wdf` equations, SLEEF papers) must be recorded in [`NOTICE`](NOTICE).

## 3. SPDX File Header Convention

Every newly created file MUST carry a matching header in its first comment line:

* Rust / SystemVerilog / C / Proto / RDL: `// SPDX-License-Identifier: <LICENSE>`
* Python / Shell / YAML / TOML: `# SPDX-License-Identifier: <LICENSE>`
* Markdown / HTML: `<!-- SPDX-License-Identifier: <LICENSE> -->`
* JSON Schema (no comments): tracked authoritatively by `REUSE.toml`.
