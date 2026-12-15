<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn Architecture Overview `[WIP]`

TesseraSyn is a **five-layer, hardware-agnostic, multi-paradigm modular synthesizer architecture** engineered to scale smoothly from embedded microcontrollers (`ESP32-P4`) to high-RAM ARM64 workstations (`Motorola Moto G8 rav`), dedicated Super Harvard DSPs (`SHARC+`), and multi-FPGA backplanes (`Artix-7 XC7A50T`, `ECP5`, `GW5A`, `Cyclone`).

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
                                                | Mode A: Math Offload Accel  |
                                                | Mode B: Classic Synth Slots |
                                                +-----------------------------+
```

## 2. Two Complementary Execution Topologies

1. **Standalone Native Workstation (Zero-FPGA Mode):**
   * Example P0 target: **Motorola Moto G8 (`rav`, Snapdragon 665, AArch64 NEON, ~3.56 GiB RAM)**.
   * `TargetCapabilityProfile.nativeCompute.canRunNativeFullSuite == true`.
   * All synthesis engines, multisample PCM banks, spatial reverb, and optional decoupled neural control run natively on CPU cores with zero FPGA requirement.
2. **Heterogeneous MCU + Expandable FPGA Fabric:**
   * Example P0 target: **ESP32-P4 rev 1.3** + **1..N × Artix-7 `XC7A50T`** boards over a synchronized TDM + SystemRDL CSR backplane.
   * **Mode A (Math Offload):** Offloads high-cost DSP blocks (polyphase/Modified Farrow ASRC, C-slowed TDM SVF banks, CORDIC/FM operators, FDN delay tanks) transparently behind the same `synth-contract` traits.
   * **Mode B (Classic Hardware Emulation Slots):** Each additional FPGA board plugs into the TDM backplane as a hardware-timed classic synthesizer voice module running user-supplied firmware/ROMs loaded via the clean-room CSR ROM window, summing directly into TesseraSyn's shared mixer and spatial FX bus.

## 3. Core Design Rules

* **Write Core Once, Adapt Everywhere:** Zero platform `#![cfg]` logic inside DSP math loops; all hardware specifics reside in `targets/` and `rtl/targets/`.
* **Hybrid Gateware Partitioning (`ADR-0011`):** Author parameterized Mode A DSP datapaths (`rtl/core/accel/`) in **Amaranth HDL (Python, `amaranth.lib.wiring`)** consuming deterministic `Q_{m.n}` manifests from `sim/oracles/` (Python `mpmath` / Julia `BigFloat`), while keeping silicon shells (`rtl/targets/`), CDC/RDC (`rtl/bridges/`), Mode B classic cores (`rtl/core/classic_shell/`), and SVA formal proofs in pure **SystemVerilog**.
* **Layered Ecosystem Reuse:** Reuse `rtfft-rs` / `TimeLessFFT` (`zconvolve_accumulate`) and `rtconv-simd` (`TimeLessNupcConvolver`) rather than duplicating FFT or partitioned convolution kernels.
* **Honest Determinism:** Audio callbacks strictly forbid allocations, locks, syscalls, and blocking neural calls.
