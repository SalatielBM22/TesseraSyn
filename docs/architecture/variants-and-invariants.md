<!-- SPDX-License-Identifier: Apache-2.0 -->

# Variants and Invariants (`TesseraSyn`)

Mirroring the formal architecture methodology of `OpenStrata`, this document separates **intentional system variability (Variants V1–V8)** from **non-negotiable engineering laws (Invariants I1–I7)**.

## 1. System Variants (Pluggable Axes)

| ID | Axis of Variability | Phase P0 Baseline | Supported P1 / P2 Expansion | Isolation Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **V1** | **Host Compute Tier** | `ESP32-P4 rev 1.3` (ESP-IDF) & `Motorola Moto G8 rav` (Snapdragon 665, ARM64 NEON) + `host-sim` | `STM32` (RTIC/Embassy), `Linux SBC` (Orange Pi RV2 / CIX / RK3588), `ADI SHARC+` (`ADSP-214xx`/`215xx`), Desktop CLAP/LV2/VST3 | `targets/<platform>/` + `TargetCapabilityProfile` |
| **V2** | **Synthesis Paradigms & Engines** | Native Rust PCM/ASRC, VA (PolyBLEP/BLAMP + SVF/ZDF/ADAA), FM/PM, Wavetable/Cycle Morph; optional 64-bit `Gearmulator` bridge (`moto-g8-rav`) | Physical Modeling (Modal/Banded Waveguides), Granular, `Dexed`/`sst-*`/Mutable Instruments ports, `Zynthian`/LV2 plugin hosting, MAME `SWP30` | `crates/synth-engine-*`, `crates/bridge-*` + `spec/engine-manifest.schema.json` |
| **V3** | **FPGA Silicon & Board** | **AMD/Xilinx Artix-7 `XC7A50T-FGG484`** (`Colorlight i9+ v6.1`, 120 `DSP48E1`, 2.7 Mb BRAM) | **Lattice ECP5** (`iCESugar-Pro v1.3 + Dock` `LFE5U-25F/45F`), **Gowin** (`Tang Primer 25K` `GW5A-25`), generic Xilinx 7-Series, Intel/Altera Cyclone | `rtl/targets/<board>/` (`GPL-3.0-or-later`) |
| **V4** | **FPGA Operating Mode** | Optional **Mode A** (Math Offload) or **Mode B** (Classic Hardware Emulation Slot: `jotego/jt*`, `fx68k`, clean-room shells) | Multi-board TDM backplane mixing Mode A + N× Mode B FPGA slots + optional physical SHARC+ daughterboard | `spec/synth-fabric-csr.rdl` + `rtl/bridges/` |
| **V5** | **Host $\leftrightarrow$ FPGA Transport** | SPI/QSPI (CSR control) + Multi-Slot TDM/I2S (audio) | AXI4-Lite + AXI4-Stream (SoC/Zynq), Gigabit Ethernet RGMII UDP (`XC7A50T` dual PHY) | `rtl/bridges/` + `driver-fpga-*` |
| **V6** | **Audio DAC / ADC Codec** | External `PCM5102A` (DAC) & `PCM1808` (ADC) via Philips I2S; Android AAudio/Oboe or Linux ALSA on `rav` | Multi-channel TDM codecs (`CS42448` / `AK4619`), SHARC SPORT audio | `targets/*/audio_io` + `hardware/` |
| **V7** | **FX & Spatial Output** | Stereo + Unilossless FDN + `4×` True-Peak Limiter + BS.1770-5 meter | NUPOLS partitioned convolution (`rtconv-simd`), HOA Ambisonics AllRAD, Binaural MagLS | `crates/synth-fx-spatial/` |
| **V8** | **Control Plane & Neural Policy** | MIDI 1.0/2.0, MPE, Hardware/Web UI macros (`zyncoder` GPIO encoder pattern) | Optional decoupled 100–500 Hz neural controller (`crates/synth-neural-ctrl`) on `rav`/SBC/Host | `spec/control-packet.proto` + SPSC ring |

---

## 2. Non-Negotiable Engineering Invariants

### I1. Modularity, Portability & Licensing Invariants
* **I1.1 Zero OS/HAL in Layer 2:** `crates/synth-*` MUST compile with `#![no_std]` and `#![forbid(unsafe_code)]`, with zero direct OS, allocator, or hardware-register dependencies. C/C++ emulator/plugin bridges (`Gearmulator`, `LV2`, `MAME`) reside strictly in Layer 3 (`crates/bridge-*` / `targets/*`).
* **I1.2 Zero Vendor Primitives in `rtl/core/`:** Files under `rtl/core/` (both Amaranth-generated Mode A datapaths and hand-authored SystemVerilog Mode B cores) MUST NOT instantiate `DSP48E1`, `RAMB36E1`, `MMCME2_ADV`, `MULT18X18D`, `ALU54B`, `EHXPLLL`, `MULT18X18`, `ALU54D`, `rPLL`, or `ALTPLL`.
* **I1.3 Single Source of Truth:** Register maps live exclusively in `spec/synth-fabric-csr.rdl`; control/rig schemas live exclusively in `spec/`.
* **I1.4 File-Size Budget:** Authored source files target **150–400 LOC**; exceeding **600–800 LOC** (excluding generated code, static LUTs, or unmodified upstream submodules) blocks merge until decomposed.
* **I1.5 Strong-Copyleft License Purity (`LICENSING.md` / `REUSE.toml` / `ADR-0009`):** Every file MUST carry an explicit SPDX header matching its tier: **`Apache-2.0`** (`spec/`, `docs/`, governance), **`GPL-3.0-or-later`** (`crates/`, `targets/`, `sim/`, `rtl/` — isolating `GPL-3.0-only` upstream modules with original headers intact), and **`CERN-OHL-S-2.0`** (`hardware/`). Non-commercial/source-available (`PolyForm Noncommercial 1.0.0`) and `GPL-2.0-only` code are strictly prohibited.

### I2. Synthesis Precision, Stability & Anti-Aliasing Invariants
* **I2.1 Drift-Free Phase Accumulation:** Oscillators MUST use `u32` modular or `f64` phase accumulators (never raw `f32` accumulation) to preserve sub-cent pitch accuracy at low frequencies.
* **I2.2 Passivity Under Modulation:** Audio-rate modulated filters MUST use **Cytomic/TPT SVF**, **ZDF** with fixed iteration cap (`2–4`), or **MNA WDF** — never Direct Form II. Time-varying states MUST satisfy energy passivity ($E_{n+1} \le E_n$ under zero excitation) with bounded slew rates.
* **I2.3 Branchless ADAA Cancellation Guard:** Every ADAA waveshaper MUST enforce $F_1(0) = 0$ and branchless midpoint fallback $f((x_n + x_{n-1})/2)$ when $|x_n - x_{n-1}| < \epsilon$.
* **I2.4 Bandlimited Resampling:** PCM and granular pitch transposition MUST use Polyphase + Minimax Modified/Transposed Farrow (half-sample midpoint $\tilde{\mu} = \mu - 0.5$) or Unser IIR-prefiltered B-splines — never unprotected direct Lagrange interpolation.

### I3. Fixed-Point & FPGA VLSI Invariants
* **I3.1 Exact Bit-Growth & Zero Silent Bias:** Accumulators MUST allocate full $W_x + W_h + \lceil\log_2 N\rceil$ (or $L_1$-norm bound) headroom, reduce width via convergent *round-half-to-even* (or TPDF dither), and apply explicit symmetric saturation.
* **I3.2 Parhi Iteration Bound ($T_\infty$):** Pipelined recursive audio blocks (SVF/IIR/FDN) MUST respect $T_\infty$ via explicit *C-slowing* (TDM voice interleaving) or scattered look-ahead.
* **I3.3 Hybrid Gateware & Packing Discipline (`ADR-0011`):** Amaranth-generated Mode A datapaths (`rtl/core/accel/`) MUST use `amaranth.lib.wiring`, consume pre-quantized integer manifests from `sim/oracles/` (zero silent re-quantization), follow synchronous-reset discipline on DSP/BRAM paths, and pass post-synthesis Vivado/Yosys packing audits verifying `DSP48E1`/`MULT18X18D`/BRAM inference.
* **I3.4 Zero Unsynchronized CDC/RDC:** Single-bit CDC requires 2-FF/3-FF `ASYNC_REG` or toggle sync; multi-bit CDC requires hand-authored SystemVerilog Cummings Gray-code Async FIFOs. Zero combinational clock gating (`clk & en`); zero global `set_false_path`.

### I4. Real-Time Execution & Memory Coherency Invariants
* **I4.1 Zero-Alloc, Lock-Free Audio Callbacks:** Zero heap allocation, zero mutexes, zero syscalls, and zero scalar `libm` calls inside hot sample loops.
* **I4.2 Cache-Coherent DMA:** Write-back D-Cache targets (`ESP32-P4`, Cortex-M7, ARM64, SHARC+) MUST use TCM/MPU non-cacheable buffers or cache-line-aligned (`32 B`/`64 B`) buffers with `Clean+DSB` (TX) and pre+post `Invalidate+DSB` (RX).
* **I4.3 Honest WCET Separation:** Empirical cycle percentiles (`p50..max`) MUST never be reported as formal static WCET proofs.

### I5. Neural & DDSP Paradigm Boundary Invariants
* **I5.1 Strict Paradigm Separation:** Strict DDSP runs offline for patch/cycle/modal/FDN extraction; optional real-time neural control runs strictly off the audio thread (100–500 Hz) via SPSC with deterministic overrun fallback; direct neural waveform generation is excluded from hard-RT paths.

### I6. Metrology, Oracles & BMOA Invariants
* **I6.1 Strict Oracle Hierarchy:** `f64` kernels MUST be verified against `>128-bit` oracles evaluated over exact quantized inputs $x_q$; RTL MUST achieve `0 LSB` parity against fixed-point golden models.
* **I6.2 BMOA vs. A/A Separation:** Numerical attribution uses BMOA (`<B, M, O>`) over 5 stress families; speedup claims require single-process Fisher-Yates A/A rounds with BCa 95% CIs on pinned cores.

### I7. Clean-Room & Safety Invariants
* **I7.1 Zero Proprietary ROMs/Firmware:** No vendor firmware or commercial sample banks in Git (`LEGAL.md`).
* **I7.2 Master Protection Chain:** Live audio paths terminate through DC protection, ADAA soft clipping, and a `4×` zero-overshoot true-peak lookahead limiter (`<= -1.0 dBTP` default).
