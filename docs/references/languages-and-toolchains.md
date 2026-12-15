<!-- SPDX-License-Identifier: Apache-2.0 -->

# Languages, Specifications, Toolchains, and Crate Ecosystem Reference

> **Status:** `[WIP, Work In Progress]` — Authoritative Engineering Stack

This document specifies every language standard, compiler/EDA toolchain, Rust crate, C/C++ bridge boundary, and verification framework used across TesseraSyn so there are zero undocumented tool dependencies or version ambiguities. For detailed third-party synthesizer, emulator, and RTL core provenance, see [`reusable-ecosystem.md`](reusable-ecosystem.md).

---

## 1. Programming, Specification & Hardware Description Languages

| Language | Standard / Profile | Role in TesseraSyn | Mandatory Rules & Official Reference |
| :--- | :--- | :--- | :--- |
| **Rust** | Edition 2024 (MSRV $\ge$ 1.93; `core::error::Error` in `no_std`) | Layers 2–3: `synth-contract`, `synth-core`, `synth-resampler`, `synth-engine-*`, `synth-fx-spatial`, `synth-neural-ctrl`, `driver-fpga-*`, and `targets/*` | `#![no_std]`, `#![forbid(unsafe_code)]`, and `no_alloc` audio paths across all Layer 2 crates; `unsafe` confined strictly to audited Layer 3 DMA/MMIO/FFI adapters verified under Miri/ASan/UBSan. Ref: *The Rust Reference* & *Rust API Guidelines* (`https://rust-lang.github.io/api-guidelines/`). |
| **SystemVerilog** | **IEEE Std 1800-2017 / 1800-2023** (strict vendor-neutral synthesizable subset) | Layer 4 fixed shells (`rtl/targets/`), bus/CDC/TDM bridges (`rtl/bridges/`), Mode B classic cores (`rtl/core/classic_shell/` including `YSS236` per `ADR-0010`), PeakRDL CSR wiring, `sim/formal/` SVA | `logic`, `always_ff @(posedge clk)` (`<=`), `always_comb` (`=` with top-of-block defaults), `localparam`. Zero vendor primitives in `rtl/core/`. Optional `sv2v` lowering when targeting Verilog-only tools. |
| **Amaranth HDL** | **Amaranth (Python 3.11+, `BSD-2-Clause`)** (`amaranth.lib.wiring`) | Layer 4 Mode A math-driven parameterized DSP datapaths (`rtl/core/accel/`: Farrow ASRC, C-slowed Cytomic SVF, CORDIC/FM, FDN, convergent rounding + saturation) (`ADR-0011`) | Zero vendor primitives; consume pre-quantized integer manifests (`spec/dsp-coeff-manifest.schema.json`) from `sim/oracles/` with zero silent re-quantization; emit native Yosys RTLIL and portable Verilog; audit post-synthesis `DSP48E1`/`MULT18X18D`/BRAM packing. Ref: `https://amaranth-lang.org/`. |
| **SystemRDL** | **Accellera SystemRDL 2.0** | `spec/synth-fabric-csr.rdl` (Single Source of Truth for Mode A, Mode B, and `YSS236_VOP3` FPGA CSR banks) | Compiled via `PeakRDL-regblock` to SystemVerilog (`hwif_in`/`hwif_out`) and exported to Rust register types (`driver-fpga-*`). Ref: `https://www.accellera.org/downloads/standards/systemrdl`. |
| **JSON Schema & Protobuf** | **JSON Schema Draft 2020-12** & **Protocol Buffers v3** | `spec/target-capability.schema.json`, `spec/engine-manifest.schema.json`, `spec/performance-rig.schema.json`, `spec/dsp-coeff-manifest.schema.json`, `spec/control-packet.proto` | Machine-checked in CI before code changes; additive evolution only (One-Version Rule); internal `$ref` resolution only. |
| **C / C++20 & SHARC ASM** | ISO C11 / C++20; ADI CCES SHARC+ (`ADSP-214xx`/`215xx`) | Strictly isolated to Layer 3 optional 64-bit emulator/plugin bridges (`Gearmulator`, `FSVR`, `VOP3`, `LV2`, `MAME` on `moto-g8-rav`/`linux-sbc`/`host-sim`) and `targets/sharc-cces/` | Never imported into Layer 2 `#![no_std]` crates or 32-bit MCU builds (`ESP32-P4`, `STM32`). SHARC assembly enforces distinct `DM`/`PM` SRAM banks, 64-bit SIMD alignment, 1-cycle `PEYEN` slot, and `Lx = 0` ABI exit. |
| **Python 3.11+** | Offline Synthesis, Verification, Co-Simulation & Amaranth RTL Generation | `sim/cocotb/` scoreboards, `sim/oracles/` (`mpmath` `mp.dps = 50`, 169-bit), Farrow/FIR/FDN offline fitting (`NumPy`/`SciPy`/`CVXPY`), offline DDSP patch extraction, `rtl/core/accel/` Amaranth generators | Never part of hard-RT embedded/audio execution. Deterministic seeded suites, hashed `Q_{m.n}` manifests, and `0 LSB` RTL scoreboards. |
| **Julia 1.10+ (Optional)** | High-Precision Offline Oracle & Filter/ASRC Compiler (`SalatielBM22/ScientificFIRCompiler`, `MPL-2.0`/`Apache-2.0`) | `sim/oracles/` (`BigFloat >= 256-bit`), minimax Vesma–Saramäki Modified/Transposed Farrow ASRC (`< -140 dB`), Filip Remez, Clarabel convex autocorrelation + Olivier–Barnard/Orchard–Willson spectral factorization, HiGHS sparse/FWL MILP, ABNT NBR 5891 reporting | Exports pre-quantized `Q_{m.n}` integer manifests conforming to `spec/dsp-coeff-manifest.schema.json` (v0.1.0) with Julia/Python byte-identical `tapsBinarySha256` and `payloadSha256` verified by Amaranth Mode A generators. Ref: `https://github.com/SalatielBM22/ScientificFIRCompiler`. |

---

## 2. Rust Crate Ecosystem & Layer 3 Integration (`GPL-3.0-or-later` / Option A)

All Layer 2 crates enforce `#![no_std]`, `#![forbid(unsafe_code)]`, and zero allocation in audio callbacks. Third-party licenses must remain compatible with **Option A (`GPL-3.0-or-later`)** (`ADR-0009`; `PolyForm Noncommercial` and `GPL-2.0-only` are strictly prohibited).

### 2.1 Safe SIMD, DSP Primitives & Layered Ecosystem Reuse (`crates/synth-*`)
* **`fearless_simd`** (`Apache-2.0 OR MIT`) — Portable safe SIMD (`AArch64 NEON`, `x86-64 AVX2/AVX-512`, `WASM128`) under `#![forbid(unsafe_code)]`, driving cross-voice SoA loops (`KB = 1`, shallow `.zip()` chains, `simd.vectorize` wrappers).
* **`SM-Acoustics/rtfft-rs`** & **`TimeLessFFT`** — Allocation-free real-time FFT / RFFT / unordered spectral convolution (`zconvolve_accumulate`, exact `2.0 / N` scaling) reused directly by `synth-fx-spatial`.
* **`SM-Acoustics/rtconv-simd`** — Partitioned convolution (`TimeLessNupcConvolver`, Wefers practical NUPOLS `clearance(i) > 0`, `Q1.15`/`Q1.31` fixed-point variants) for cabinets, acoustic bodies, and room IRs.
* **`bytemuck`**, **`fixed`**, **`libm`** — Safe slice casts and `no_std` init/control math helpers (scalar `libm` calls are strictly forbidden inside hot sample loops; use SLEEF-style branchless Estrin FMA polynomials).
* **`sinshu/rustysynth`** (reference/parser) — Pure-Rust `.sf2` zone/generator parsing paired with `synth-resampler` (Polyphase + Modified/Transposed Farrow ASRC).

### 2.2 Lock-Free Transport, Parsing & Hardware Abstraction
* **`heapless::spsc`** (`no_std` MCUs) & **`rtrb`** / **`ringbuf`** (`std` ARM64/SBC/desktop) — Power-of-two lock-free SPSC ring buffers using explicit `Acquire`/`Release` atomic ordering for `ControlPacket` and audio streaming.
* **`embedded-hal` (1.0.x)**, **`embedded-hal-bus`**, **`embedded-hal-mock`** — Platform-agnostic `SpiDevice` / `I2c` traits for `driver-fpga-accel` and `driver-fpga-classic-shell`, 100% host-testable without hardware.
* **`linux-embedded-hal` (0.4.x)** — `SpidevDevice` / `I2cdev` / `gpiod` bridge for Linux RT SBCs (`Orange Pi RV2`, `Orange Pi 6 Plus`, `Rockchip RK3588`).
* **`midly`** / **`wmidi`** — Zero-allocation `no_std` MIDI 1.0/2.0 boundary parsers.

### 2.3 Target-Specific SDKs & Optional 64-Bit Bridges (`targets/*` & `crates/bridge-*`)
* **ESP32-P4 Rev 1.3 (`targets/esp32p4-idf` Only):** `esp-rs/esp-idf` monorepo (`esp-idf-svc`, `esp-idf-hal`, `esp-idf-sys`) targeting `riscv32imafc-esp-espidf` on **ESP-IDF v5.5.x / v6.x** with `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` (`ADR-0004`, aligned with `OpenStrata` ADR-0002).
* **Mobile / Desktop / SBC Audio & Plugins:** `oboe-rs` (Android AAudio/Oboe on `Moto G8 rav`), `cpal` (ALSA/WASAPI/CoreAudio), `nih-plug` (CLAP/VST3), and LV2/Zynthian plugin interoperability.
* **Optional 64-Bit Emulation & UI/Catalog Bridges (`crates/bridge-*`, excluded from 32-bit MCUs):** `dsp56300/gearmulator` (`GPL-3.0-only`), `musicastudio/FSVR` (`GPL-3.0`), `musicastudio/VOP3` (`BSD-3-Clause`), selected `mamedev/mame` submodules (`GPL-2.0-or-later`), `musicastudio/Hollow` (`GPL-3.0`), and `WouterVanNifterick/synp` (`MIT`). See [`reusable-ecosystem.md`](reusable-ecosystem.md).

---

## 3. FPGA, Amaranth, Simulation, Formal & Verification Toolchains

| Category | Tool | Purpose & Target Coverage | Official Reference |
| :--- | :--- | :--- | :--- |
| **Mode A DSP RTL Generation** | **Amaranth HDL** (`amaranth` + `amaranth.lib.wiring`) | Generates parameterized Mode A DSP datapaths (`rtl/core/accel/`), validates `spec/dsp-coeff-manifest.schema.json`, emits Yosys RTLIL & portable Verilog, and runs fast Python unit simulation (`ADR-0011`) | `https://amaranth-lang.org/` |
| **Build Orchestration** | **FuseSoC + Edalize** | Single `.core` manifest driving Verilator, Cocotb, SymbiYosys, Vivado, `openXC7`, `nextpnr-ecp5`, Gowin EDA, and Quartus | `https://fusesoc.readthedocs.io/` |
| **Contract & CSR Tooling** | **PeakRDL (`PeakRDL-regblock`)**, **`protoc`**, **`check-jsonschema`** | Compiles `spec/synth-fabric-csr.rdl` $\to$ SystemVerilog CSR + Rust register maps; compiles `spec/control-packet.proto`; validates all JSON Schemas (`spec/*.schema.json`) | `https://peakrdl.readthedocs.io/` |
| **RTL Lint & Cycle Sim** | **Verilator** (`--lint-only -Wall --trace-fst`) | Static SystemVerilog lint + cycle-accurate C++/Python co-simulation (`0` warnings policy) | `https://verilator.org/` |
| **Bit-Exact Co-Simulation** | **Cocotb** | Python async scoreboards verifying `0 LSB` parity between `rtl/core/` (Mode A Amaranth + Mode B SystemVerilog, including `YSS236` vs. `VOP3`) and fixed-point golden models | `https://docs.cocotb.org/` |
| **Formal Verification** | **SymbiYosys (`sby`) + Z3 / Bitwuzla** | SVA Bounded Model Checking (BMC), $k$-induction, and `equiv_*` proofs for Cummings Gray Async FIFOs, atomic `VOP3` CSR commit window, AXI4-S handshakes, and saturation bounds | `https://symbiyosys.readthedocs.io/` |
| **Primary Artix-7 Flow (P0)** | **AMD Vivado ML Standard** (`vivado -mode batch` via Edalize) | Production STA closure (setup, hold, recovery, removal), `98.304 MHz` `MMCME2_ADV` validation, and `DSP48E1`/`RAMB36E1` packing reports for **`Colorlight i9+ XC7A50T`** | AMD Vivado Design Suite Docs (`UG903`, `UG906`) |
| **Open-Source Artix-7 Flow (P0)** | **`openXC7`**: `Yosys` (`synth_xilinx -family xc7`) + `nextpnr-xilinx` + `prjxray` + `fpga-assembler` + `openFPGALoader` | 100% open-source synthesis and bitstream flow for **`XC7A50T-1FGG484`** (CH347 JTAG). Always pass `-family xc7` (never `-family artix7`) | `https://github.com/openXC7` |
| **Open-Source ECP5 Flow (P1)** | **OSS CAD Suite**: `Yosys` (`synth_ecp5`) + `nextpnr-ecp5` + `Project Trellis` (`ecppack`) + `openFPGALoader` / `icesprog` | Full FOSS synthesis, P&R, and flashing for **iCESugar-Pro v1.3 (`LFE5U-25F`/`45F`)** | `https://github.com/YosysHQ/oss-cad-suite-build` |
| **Gowin & Altera Flows (P1/P2)** | **Gowin EDA** (`Yosys`/`Apicula`/`nextpnr-himbaechel` where mature) & **Intel Quartus Prime** | Synthesis & STA for **Sipeed Tang Primer 25K (`GW5A-25`)** and **Cyclone IV/V** templates | Vendor portals / `YosysHQ/apicula` |
| **Software Verification & Codegen** | `cargo clippy`, `cargo +nightly miri test`, ASan/UBSan/TSan, `cargo-call-stack`, `llvm-objdump -d --demangle` | Static lint, Stacked/Tree Borrows soundness, UB/race detection, static call-graph stack ceilings (`<= 1024 B` AArch64 / `<= 2048 B` x86-64), and hot-loop assembly audits (`0` panic edges, `0` vector spills, `0` scalar `libm`, `0` NEON `fneg`) | Rust & LLVM Sanitizers docs |
| **Empirical Benchmarking** | Core-pinned (`taskset`) single-process **Fisher-Yates A/A** harness, Linux `perf`, `DWT->CYCCNT` / `mcycle` / `CNTVCT_EL0` / `EMUCLK` | Non-parametric median/IQR, BCa 95% CIs (`WITHIN_AA_NOISE`), per-call tail latency (`>= 2,000` calls), strictly separated from formal static WCET proofs and BMOA numerical audits (`ADR-0008`) | Wilhelm et al. (2008); Kalibera & Jones (2013) |
| **License & Governance Hygiene** | **FSFE `reuse lint`**, file-size/layering guard | Verifies `REUSE.toml` Option A compliance (`Apache-2.0`, `GPL-3.0-or-later`, `CERN-OHL-S-2.0`), blocks prohibited licenses/ROM extensions, and enforces the 150–400 LOC target budget | `https://reuse.software/` |

---

## 4. Mandatory Gate Audit Command Baseline (Planned CI Reference)

When Phase 1 implementation code lands, local verification and `.github/` workflows execute the following baseline gates:

* **License & Contract Lint:** `reuse lint`, JSON Schema validation across `spec/*.schema.json`, `protoc` check on `spec/control-packet.proto`, and `peakrdl` syntax check on `spec/synth-fabric-csr.rdl`.
* **Rust Layer 2/3 Verification:** MSRV check (**Rust 1.93**) + stable toolchain (`cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`), `cargo +nightly miri test` (on audited `unsafe` adapters), and loop-scoped `llvm-objdump -d --demangle`.
* **RTL, Amaranth & Formal Gates:** Deterministic Amaranth manifest check & Verilog/RTLIL emission, `verilator --lint-only -Wall`, `pytest` / `cocotb` `0 LSB` scoreboards against `sim/oracles/` (`>128-bit`), `sby -f` formal proofs (`sim/formal/`), and post-synthesis DSP/BRAM resource budget verification (`targetResourceBudgets`).
