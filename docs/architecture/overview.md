<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn Architecture Overview `[WIP]`

TesseraSyn is a **five-layer, hardware-agnostic, multi-paradigm modular synthesizer architecture** engineered to scale smoothly from embedded microcontrollers (`ESP32-P4`) to high-RAM ARM64 workstations (`Motorola Moto G8 rav`), dedicated Super Harvard DSPs (`SHARC+`), and multi-FPGA backplanes (`Artix-7 XC7A50T`, `ECP5`, `GW5A`, `Cyclone`).

---

## 1. System Topology

```text
+------------------------------------------------------------------------------+
| Control Plane (Non-RT / Low-Rate 100-500 Hz)                                 |
|  MIDI 2.0 / MPE  |  Host / Web UI  |  Preset Loader  |  Neural Policy (Opt.) |
+--------------------------------------+---------------------------------------+
                                       | Lock-Free SPSC (ControlPacket .proto)
                                       | Acquire/Release Atomics + Slew Clamps
                                       v
+------------------------------------------------------------------------------+
| Layer 2: Deterministic Audio Core (#![no_std], #![forbid(unsafe_code)])      |
|  synth-core (16-Part Rig, Voice Allocator, Super-Knob/XY, Atomic Mute-Swap)  |
|                                                                              |
|  Plug-and-Play Synthesis Engines (SoA SIMD via fearless_simd):               |
|   [PCM/ASRC] [VA/ZDF/WDF] [FM/PM] [Wavetable/Cycle] [Physical] [Granular]    |
|                                                                              |
|  Shared FX, Spatial & Leveling Bus (synth-fx-spatial):                       |
|   [NUPOLS/UPOLS] -> [Unilossless FDN / FVN] -> [AllRAD/MagLS]                |
|   -> [Giannoulis Comp] -> [ADAA Clipper] -> [4x True-Peak Limiter + BS.1770] |
+--------------------+---------------------------------------+-----------------+
                     |                                       |
      Native Audio Out (I2S / AAudio / ALSA)      Optional FPGA Fabric (SPI/QSPI CSR + TDM)
                     |                                       |
                     v                                       v
         Local DAC / Host Audio                 +-----------------------------+
         (PCM5102A / Codec)                     | Fixed FPGA Shell (rtl/)     |
                                                | Mode A: Amaranth Math Accel |
                                                | Mode B: SV Classic Slots    |
                                                +-----------------------------+
```

---

## 2. Five-Layer Ports & Adapters Dependency Matrix

Following Cockburn (2005), Parnas (1972), Ousterhout (2018), and `OpenStrata` ADR-0001, all architectural dependencies point **strictly inward**. Inner layers never import OS audio daemons, vendor MCU SDKs, or FPGA silicon primitives.

| Layer | Crate / Directory | License (`REUSE.toml`) | Safety / Portability Contract | Responsibility | Forbidden Dependencies |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | `spec/` | `Apache-2.0` | Machine-checkable contracts (JSON Schema 2020-12, Protobuf v3, SystemRDL 2.0) | Single source of truth for capabilities, engine manifests, rigs, DSP coeff manifests, SPSC packets, and FPGA CSRs | Any runtime code or target-specific constants |
| **2** | `crates/synth-contract`, `synth-core`, `synth-resampler`, `synth-engine-*`, `synth-fx-spatial` | `GPL-3.0-or-later` | `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` audio paths | Validated domain newtypes, 16-part rig & atomic mute-swap, SoA SIMD synthesis engines, Farrow ASRC, NUPOLS/FDN/MagLS/BS.1770-5 FX bus | OS APIs, `std`, heap allocators, `esp-idf-*`, `libc`, C/C++ FFI, FPGA primitives |
| **3** | `crates/driver-fpga-*`, `crates/synth-neural-ctrl`, `crates/bridge-*`, `targets/*` | `GPL-3.0-or-later` *(upstream `GPL-3.0-only` isolated)* | Audited `unsafe` confined strictly to DMA/MMIO/FFI boundary adapters | Platform audio/MIDI/DMA/RTOS/SIMD glue (`esp32p4-idf`, `moto-g8-rav`, `host-sim`, `linux-sbc`, `stm32-embassy`, `sharc-cces`, `desktop-plugin`), FPGA bus drivers, optional 64-bit emulator/LV2 bridges (`Gearmulator`, `FSVR`, `VOP3`, `Zynthian`) | Must never duplicate Layer 2 DSP algorithms or leak `std`/FFI into MCU builds |
| **4** | `rtl/core/`, `rtl/bridges/`, `rtl/targets/*` | `GPL-3.0-or-later` | Zero vendor primitives in `rtl/core/`; Amaranth `amaranth.lib.wiring` + IEEE 1800 SystemVerilog | Mode A Amaranth DSP accelerators (`rtl/core/accel/`), Mode B SystemVerilog classic shells (`rtl/core/classic_shell/`), CSR/CDC/TDM bridges (`rtl/bridges/`), thin board wrappers (`rtl/targets/`) | Vendor hard macros inside `rtl/core/`; unsynchronized CDC/RDC |
| **5** | `sim/`, `hardware/` | `GPL-3.0-or-later` (`sim/`), `CERN-OHL-S-2.0` (`hardware/`) | Offline `>128-bit` oracles, `0 LSB` scoreboards, formal proofs, verified schematics | Python `mpmath` / Julia `BigFloat` oracles & quantized manifests, Amaranth/Cocotb/Verilator sims, SymbiYosys SVA proofs, codec & TDM backplane schematics/BOM | Never linked into runtime firmware; zero proprietary ROMs/firmware dumps |

---

## 3. Two Complementary Execution Topologies

1. **Standalone Native Workstation (Zero-FPGA Mode):**
   * Example P0 target: **Motorola Moto G8 (`rav`, Snapdragon 665, AArch64 NEON, ~3.56 GiB RAM)**.
   * `TargetCapabilityProfile.nativeCompute.executionTier == "NATIVE_FULL"` and `fpgaFabric.present == false`.
   * All synthesis engines, multisample PCM banks, spatial reverb, optional 64-bit LLE bridges (`Gearmulator`/`FSVR`/`VOP3`/`LV2`), and optional decoupled `100–500 Hz` neural control run natively on CPU cores with zero FPGA requirement.
2. **Heterogeneous MCU + Expandable FPGA Fabric:**
   * Example P0 target: **ESP32-P4 rev 1.3** + **1..N × Artix-7 `XC7A50T`** boards over a synchronized TDM + SystemRDL CSR backplane.
   * **Mode A (Optional Math Offload):** Offloads high-cost DSP blocks (polyphase/Modified Farrow ASRC, C-slowed TDM SVF banks, CORDIC/FM operators, FDN delay tanks) transparently behind the same `synth-contract` traits.
   * **Mode B (Expandable Classic Hardware Emulation Slots):** Each additional FPGA board plugs into the TDM backplane as a hardware-timed classic synthesizer voice module (`jotego/jt*`, `ijor/fx68k`, planned `YSS236` per `ADR-0010`) running user-supplied firmware/ROMs loaded via the clean-room CSR window, summing directly into TesseraSyn's shared mixer and spatial FX bus.

---

## 4. Real-Time Execution, DMA & Cache-Coherency Model (`ADR-0007`)

Across `ESP32-P4` (RISC-V with L1/L2 cache + GDMA), `Moto G8 rav` (ARM64 NEON), `STM32H7` (Cortex-M7 write-back D-Cache), and `ADI SHARC+`:

* **Zero-Allocation, Lock-Free Audio Callbacks:** Audio ISRs and callbacks perform zero `malloc`/`free`, zero mutexes, zero syscalls, and zero unbounded iterations (nonlinear VA ladders capped at `2–4` NR/Halley steps).
* **Lock-Free Control Transport:** The non-RT control plane (`MIDI 2.0/MPE`, panel macros, optional `100–500 Hz` neural thread) feeds the audio callback exclusively through power-of-two **SPSC ring buffers** (`heapless::spsc` / `rtrb`) with explicit `Acquire`/`Release` atomic ordering (never `volatile` alone) and deterministic `neural_overrun_fallback`.
* **Explicit Cache Coherency:** Non-coherent DMA ping-pong buffers reside in TCM/L1 SRAM or MPU non-cacheable regions, or are aligned/padded to full cache-line boundaries (**64 bytes** on `ESP32-P4`/ARM64/SHARC+; **32 bytes** on Cortex-M7) with `Clean + barrier` before TX DMA and **pre- + post-DMA `Invalidate + barrier`** around RX DMA.
* **RTOS & SHARC Discipline:** On `STM32`, audio DSP runs in **RTIC** (SRP) or a dedicated high-priority interrupt executor (never cooperatively alongside USB/network tasks). On `SHARC+`, `DM` state and `PM` coefficients reside in distinct physical L1 SRAM banks (`0` stalls) with `Lx = 0` restored on C ABI exit.
* **Honest WCET Reporting:** Empirical cycle percentiles (`p50..p99.9..max`) are strictly labeled `EMPIRICAL_PERCENTILES_ONLY` and never conflated with formal static WCET proofs.

---

## 5. Multi-Vendor FPGA Gateware Architecture (Hybrid Amaranth + SystemVerilog, `ADR-0011`)

1. **Vendor-Neutral Mode A Accelerators (`rtl/core/accel/`):** Authored in **Amaranth HDL (Python, `amaranth.lib.wiring`)** consuming deterministic, SHA-256-verified pre-quantized integer manifests (`spec/dsp-coeff-manifest.schema.json`) exported by `sim/oracles/` (`>128-bit` Python `mpmath` / Julia `BigFloat`), emitting native Yosys RTLIL and portable Verilog.
2. **Vendor-Neutral Mode B Classic Cores & Fixed Shell (`rtl/core/classic_shell/`, `rtl/bridges/`):** Authored in pure **SystemVerilog (IEEE 1800-2017)**, enforcing AXI4-Stream (`IHI 0051B`) datapaths, PeakRDL-generated CSR decoders (`spec/synth-fabric-csr.rdl`), Cummings Gray-code Async FIFOs (including the atomic `VOP3` command FIFO per `ADR-0010`), and star-locked Multi-Slot TDM/I2S bridges.
3. **Thin Silicon Target Shells (`rtl/targets/<board>/`):** Pure SystemVerilog wrappers isolating `MMCME2_ADV`/`EHXPLLL`/`rPLL` clock generation, explicit DSP/BRAM primitive wrappers when required, reset synchronizers, and datasheet-verified pin/STA constraints (`.xdc`, `.lpf`, `.cst`/`.sdc`, `.qsf`).
4. **Orchestration & Verification:** Managed via **FuseSoC + Edalize** across Amaranth's Python simulator, `Verilator`/`Cocotb` (`0 LSB`), `SymbiYosys` formal proofs, **AMD Vivado**, **`openXC7`**, **OSS CAD Suite (`nextpnr-ecp5`)**, **Gowin EDA**, and **Quartus Prime** — gated by automated post-synthesis DSP/BRAM packing audits.
