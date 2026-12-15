<!-- SPDX-License-Identifier: Apache-2.0 -->

# Reusable Open-Source Ecosystem, Classic Emulation & Hardware Feasibility Catalog `[WIP]`

This catalog maps verified Rust crates, C/C++ synthesis libraries, low-level emulators, Zynthian interoperability paths, and FPGA RTL cores that TesseraSyn can legally reuse under **Option A (`GPL-3.0-or-later` software/RTL + `CERN-OHL-S-2.0` hardware + `Apache-2.0` contracts)** without reinventing foundational DSP or hardware building blocks (`ADR-0009`).

---

## 1. Rust Crates (`#![no_std]` / Real-Time / SIMD / I/O)

| Crate / Repository | TesseraSyn Role | License *(verify on pin)* | Layer & Notes |
| :--- | :--- | :---: | :--- |
| **`fearless_simd`** | Portable safe SIMD (`NEON`, `AVX2`, `AVX-512`, `WASM128`) under `#![forbid(unsafe_code)]` | `Apache-2.0 OR MIT` | Layer 2 (`synth-engine-*`, `synth-fx-spatial`). Drives cross-voice SoA loops on `Moto G8 rav` and desktops. |
| **`SM-Acoustics/rtfft-rs`** & **`TimeLessFFT`** | Real-time FFT / RFFT / unordered spectral convolution (`zconvolve_accumulate`) | `Apache-2.0` / compatible | Layer 2 (`synth-fx-spatial`). Reused directly instead of duplicating FFT kernels. |
| **`SM-Acoustics/rtconv-simd`** | Partitioned convolution (`TimeLessNupcConvolver`, NUPOLS/UPOLS + `Q1.15`/`Q1.31`) | `Apache-2.0` / compatible | Layer 2 (`synth-fx-spatial`). Covers cabinets, acoustic bodies, and room IRs across ARM64 and MCUs. |
| **`heapless::spsc`** / **`rtrb`** / **`ringbuf`** | Lock-free SPSC ring buffers (`Acquire`/`Release`) for `ControlPacket` transport | `MIT OR Apache-2.0` | Layer 2/3. `heapless` targets `#![no_std]` MCUs (`ESP32-P4`, `STM32`); `rtrb` targets host/ARM64. |
| **`midly`** / **`wmidi`** | Zero-allocation MIDI 1.0 / SMF parsers (`no_std`) | `MIT` / `Apache-2.0` | Layer 3 boundary parsers feeding validated `ControlPacket` frames. |
| **`sinshu/rustysynth`** *(or `oxisynth`)* | Pure-Rust SoundFont `.sf2` parser & PCM architecture reference | `MIT` | Layer 2 (`synth-engine-pcm`). Reuse `.sf2` zone/generator parsing while replacing linear interpolation with `synth-resampler` (Farrow/Polyphase ASRC). |
| **`bytemuck`** / **`fixed`** / **`libm`** | Safe slice casts (`try_cast_slice`), fixed-point `Qm.n`, `no_std` math helpers | `MIT OR Apache-2.0` | Layer 2. Never call scalar `libm` inside SIMD hot sample loops (use SLEEF-style Estrin FMA polynomials). |
| **`nih-plug`** (`robbert-vdh/nih-plug`) | Thin CLAP / VST3 plugin wrapper | `ISC` | Layer 3 (`targets/desktop-plugin`). |
| **`cpal`** / **`oboe-rs`** | Host OS audio I/O (ALSA, WASAPI, CoreAudio, Android AAudio/Oboe) | `Apache-2.0` | Layer 3 (`targets/moto-g8-rav`, `targets/host-sim`, `targets/linux-sbc`). |

---

## 2. C/C++ Synthesis & DSP Libraries (Direct Reuse or Reference)

| Project | TesseraSyn Role | License *(verify on pin)* | Integration Strategy |
| :--- | :--- | :---: | :--- |
| **`pichenettes/eurorack`** *(Mutable Instruments: Plaits, Braids, Rings, Clouds, Elements)* | Physical modal resonators, granular clouds, macro-oscillators, embedded STM32 DSP patterns | `MIT` | High-value reference/port into Layer 2 (`synth-engine-physical`, `synth-engine-granular`, `synth-engine-wavetable`); compact enough for MCUs. |
| **`Chowdhury-DSP/chowdsp_wdf`** | Wave Digital Filters (WDF) with MNA R-type adaptors and SIMD | `BSD-3-Clause` | Reference/port for passive nonlinear tone stacks, diode clippers, and Sallen-Key stages in `synth-engine-va`. |
| **`surge-synthesizer/sst-filters`**, **`sst-waveshapers`**, **`sst-basic-blocks`** | Modular VA filters, waveshapers, and SIMD building blocks from Surge XT | `GPL-3.0-or-later` | Directly compatible under Option A for Layer 2/3 reference or C++ bridge modules. |
| **`asb2m10/dexed`** *(core `msfa`)* | 6-operator Yamaha DX7 FM engine + `.syx` cartridge loader | `GPL-3.0-or-later` | Immediate high-fidelity HLE path for DX7 / `PLG150-DX` compatibility in `synth-engine-fm`. |
| **`FluidSynth/fluidsynth`** | Complete SoundFont `.sf2`/`.sf3` engine | `LGPL-2.1-or-later` | Optional Layer 3 PCM reference backend on `moto-g8-rav` / `linux-sbc`. |
| **`shibatch/sleef`** | Branchless Estrin/Cody-Waite SIMD transcendentals (`sin/cos/tan/tanh/exp/log`) | `BSL-1.0` | Mathematical reference for zero-`libm` hot-loop SIMD transcendentals. |

---

## 3. Low-Level Emulators & Zynthian Ecosystem Integration

| Project | Scope & Hardware Coverage | License | Architectural Placement in TesseraSyn |
| :--- | :--- | :---: | :--- |
| **`dsp56300/gearmulator`** | 64-bit (`x86_64` / `AArch64`, Android build supported) LLE JIT emulator covering `dsp56300`, `mc68k`, `coldfire`, `h8300h`, `h8500`, `m6801`, `mcs96`, `sh`/`sh2`/`sh3`, `v55`. Runs original user ROMs for **Access Virus A/B/C/TI**, **Waldorf microQ / MW II / XT**, **Clavia Nord Lead / Rack 2X (`Nodal Red 2x`)**, **Roland JP-8000 (`JE-8086`)**, **MT-32 / SC-88 / JD-990**, and classic FX. | `GPL-3.0-only` | **Layer 3 (`crates/bridge-gearmulator` on 64-bit targets: `moto-g8-rav`, `linux-sbc`, `host-sim`).** Does **not** run on 32-bit MCUs (`ESP32-P4`). Exposed through `EngineManifest` so its audio enters `synth-fx-spatial`. Combined distribution follows GPLv3. |
| **`zynthian/*`** (`zynthian-ui`, `zynthian-sys`, `zynthian-plugins`, `zyncoder`) | Modular Linux synth appliance UI, ARM64 LV2 build recipes, and C GPIO rotary encoder driver (`zyncoder`). | `GPL-3.0-or-later` / `LGPL-3.0` *(some ctrldev scripts `AGPL-3.0-or-later`)* | **Bidirectional Layer 3 interoperability:** (1) export TesseraSyn engines as LV2/CLAP plugins usable inside Zynthian; (2) host Zynthian-compatible LV2 plugins on `linux-sbc`/`moto-g8-rav`; (3) reuse `zyncoder` patterns for hardware encoders. Do **not** couple Layer 2 `synth-core` to Python/JACK. |
| **`mamedev/mame`** *(selected audio/CPU submodules)* | Active LLE work on Yamaha **`SWP30` / `SWP00` / `SWX00`** (AWM2 / MU / XG), `ADSP-21062` (1st-gen SHARC), `H8/300H`, `YM2612`/`YMF262`, and vintage ROMplers. | `GPL-2.0-or-later` | **Layer 3 / offline oracle & selective 64-bit bridge.** Compatible with `GPL-3.0-or-later` via the *"or later"* upgrade clause. |
| **`nukeykt/Nuked-OPN2`** / **`Nuked-OPL3`** / **`Nuked-OPM`** | Cycle-accurate FM chip models derived from die analysis. | `LGPL-2.1` / `GPL-2.0+` *(verify per repo)* | Golden verification reference for Mode B classic FM RTL cores. |

---

## 4. Open-Source FPGA RTL Cores (Mode B Classic Slots — `XC7A50T` / `ECP5`)

| Repository | Emulated Hardware / Chip | License | Fit & Role on `XC7A50T` (`52k` LCs, `120 DSP48E1`) |
| :--- | :--- | :---: | :--- |
| **`jotego/jt12`**, **`jotego/jt51`**, **`jotego/jtopl`** | Synchronous Verilog clones of Yamaha **OPN/OPN2 (`YM2612`/`YM3438`)**, **OPM (`YM2151`)**, and **OPL (`YM3526`/`Y8950`)** | `GPL-3.0` | Instantiate inside `rtl/third_party/` connected to TesseraSyn's `classic_shell` CSR + TDM bridge; directly compatible with `rtl/` under Option A (`GPL-3.0-or-later`). |
| **`ijor/fx68k`** | Cycle-accurate SystemVerilog **Motorola 68000** (~5.1k LEs) | `LGPL-2.1` | Fits comfortably inside `XC7A50T` alongside sound chips to host 68k-based classic synths. |
| **`J-Core` (`J2`)** | Clean-room **Hitachi SH-2**-compatible RTL core | `BSD-2-Clause` | Open pathway for SH-2-based classic synthesizer control/DSP architectures on FPGA. |

---

## 5. Feasibility Matrix: Yamaha PLG Expansion Boards & Clavia Nord (SHARC vs. DSP56300)

Adding additional FPGA boards scales **polyphony and concurrent verified cores**, but **cannot** execute original firmware targeting undocumented proprietary ASICs without prior silicon reverse engineering.

### A. Yamaha PLG Boards (`PLG150-AN`, `PLG150-DX`, `PLG150-VL`, `PLG150-PF/DR/PC`)

| Board | Host MCU | Audio / Synthesis ASIC(s) | Realistic TesseraSyn Path |
| :--- | :--- | :--- | :--- |
| **PLG150-AN** *(AN1x/AN200)* | Hitachi `H8/3002` (`H8/300H`) | **`YSS236-F` (VOP3)** VA ASIC + **`YSS233-F` (MDSP)** FX ASIC | `H8/300H` emulation exists (`Gearmulator`/`MAME`), but `VOP3` and `MDSP` microcode/ISAs are undocumented. **Path:** High-fidelity HLE via `synth-engine-va` until ASIC RE yields clean-room RTL for Mode B. |
| **PLG150-DX** *(DX200)* | Hitachi `H8/3002` | FM ASIC + **`YSS233-F` (MDSP)** | **Path:** Immediate `.syx`-compatible HLE via `asb2m10/dexed` (`msfa`) inside `synth-engine-fm` + TesseraSyn FX bus. |
| **PLG150-VL** *(VL70-m)* | Hitachi `H8/3003` | **`YSS217B-F` / `XM662A00` (DSP-V)** | Undocumented `DSP-V` ASIC. **Path:** Physical-modeling HLE via `synth-engine-physical` (waveguides + breath/reed exciters). |
| **PLG150-PF / DR / PC / XG** | H8 / SH family | **Yamaha `SWP30` / `SWP00` / `SWX00`** (AWM2) | **Best current LLE path:** Track and integrate **`MAME` `swp30`** emulation at Layer 3 on 64-bit targets, or pair with `synth-engine-pcm` HLE. |

### B. Clavia Nord Firmwares (`DSP56300` vs. Analog Devices `SHARC` / `SHARC+`)

| Nord Generation | DSP Silicon | Real-Time Execution Reality | Recommended TesseraSyn Path |
| :--- | :--- | :--- | :--- |
| **Nord Lead 1 / 2 / 2X, Rack 2X, Modular G1** | **Motorola `DSP563xx`** | **Real-time LLE works today** on 64-bit ARM64/x86-64 via **`Gearmulator` (`Nodal Red 2x`)** with user-supplied ROM. | Integrate via `crates/bridge-gearmulator` on `Moto G8 rav` and `linux-sbc`. |
| **Nord Lead 3 / Electro / Stage 1–4** | **ADI `SHARC` / `SHARC+`** (`ADSP-21065L` through dual-core `ADSP-2148x`/`2157x`) | 1st-gen SHARC (`ADSP-21062`) exists in `MAME`, but modern **SHARC+** (48-bit VLIW, 32/40-bit float, PEx/PEy SIMD, dual-port PM/DM, DAGs) typically runs far slower than real time in software JIT (offline oracle only) and has no complete open-source Verilog core fitting a single `XC7A50T`. | **Two viable paths:** (1) Clean native Rust + `fearless_simd` HLE engines in `crates/synth-engine-*` for real-time playback; (2) A **physical `ADSP-21489` / `ADSP-21569` daughterboard** attached to TesseraSyn's TDM backplane (`targets/sharc-cces/`). |

> **Critical License Boundary Warning:** Projects distributed under non-commercial / source-available licenses such as **`PolyForm Noncommercial 1.0.0`** (for example, `ymatrix1/nd-matrix-1`) are **legally incompatible** with `GPL-3.0-or-later`, `AGPL-3.0`, and `MPL-2.0`. Never copy or link code from non-commercial repositories into TesseraSyn.
