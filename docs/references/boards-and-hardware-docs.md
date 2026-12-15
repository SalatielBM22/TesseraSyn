<!-- SPDX-License-Identifier: Apache-2.0 -->

# Boards, Silicon, and Hardware Reference Dossier

> **Status:** `[WIP, Work In Progress]` — Datasheet-Verified Hardware Registry
>
> **Golden Rule:** Never guess pinouts, bank voltages (`VCCO`/`VCCIO`), PLL/MMCM VCO limits, or IC rails. Every pin assignment committed to `.xdc`/`.lpf`/`.cst`/`.qsf` or firmware must cite the exact physical board revision, schematic, or vendor CSV verified below.

---

## 1. Phase P0 Primary FPGA Target — Muse Lab Colorlight i9+ v6.1 + Ext-Board (`AMD/Xilinx Artix-7 XC7A50T`)

Verified against `wuxx/Colorlight-FPGA-Projects` (`https://github.com/wuxx/Colorlight-FPGA-Projects`), `litex-hub/litex-boards` (`colorlight_i9plus.py`), and AMD 7-Series manuals (`DS180`, `DS181`, `UG479`).

### 1.1 Verified Module & Carrier Specifications (`Colorlight i9+ v6.1` + `i9plus-extboard`)
* **FPGA Silicon:** **AMD/Xilinx Artix-7 `XC7A50T-1FGG484`** (28 nm CMOS, FGG484 package, speed grade `-1`, 1.0 V `VCCINT`, High-Range `HR` I/O banks up to 3.3 V).
  * **Logic:** **52,160 Logic Cells** (~32,600 LUT6 / 65,200 Flip-Flops).
  * **DSP Resources:** **`120 × DSP48E1`** slices — native signed **`25 × 18`** multiplier + **25-bit pre-adder (`D ± A`)** + **48-bit accumulator** with dedicated `PCOUT`/`PCIN` cascade. Fits 24-bit audio (`Q1.23`) × 18-bit coefficients (and `YSS236` `Q8.16` × `Q2.15` per `ADR-0010`) in a **single DSP slice** without multi-slice splitting.
  * **Embedded Memory:** **`75 × RAMB36E1`** (`150 × RAMB18E1` = **2,700 Kbits** / **337.5 KB**) — fits `PLG150-AN` (`14.5 RAMB36E1`), `AN1x` (`34.0 RAMB36E1`), `FS1R VOP3-1` (`2.0 RAMB36E1`), wavetables, Farrow coefficients, and Mode B scratchpads 100% on-chip.
  * **Clock Management:** **`5 × MMCME2_ADV`** + **`5 × PLLE2_ADV`** ($f_{\text{VCO}} \in [600, 1200]\text{ MHz}$ for `-1` speed grade per `DS181`), plus `BUFG`/`BUFIO`/`BUFR` and `MRCC`/`SRCC` clock-capable pins.
* **On-Module SDRAM:** **8 MB 32-bit SDR SDRAM** (`EM638325BK` class) — required for off-chip delay rings such as `FS1R VOP3-2` ($2^{18}$ words) or large Mode B ROMs.
  * **Critical Hardware Caveat:** Per `wuxx/Colorlight-FPGA-Projects`, `CKE` is strapped high and `CS` + `DQM[3:0]` are strapped low — **byte masking is unavailable**; controllers MUST issue whole 32-bit word writes only.
* **On-Module SPI NOR Flash:** **16 MB SPI Flash** (default `BITSTREAM.CONFIG.SPI_BUSWIDTH 1` unless QSPI wiring is verified on the exact board revision).
* **On-Module Network PHYs:** **2× Broadcom `B50612D`** Gigabit RGMII Ethernet PHYs (`eth0`/`eth1`) — optional high-bandwidth streaming/control path.
* **Carrier & Debugger (`i9plus-extboard`):** 200-pin DDR2-style SODIMM carrier featuring onboard **CH347 USB-C JTAG + UART** programmer (`openFPGALoader -c ch347_jtag`), PMODs, and expansion headers.

### 1.2 Reference Signals & Mandatory Bring-Up Verification
| Signal | Site (FGG484) | I/O Standard | Verification Status | Notes |
| :--- | :---: | :---: | :--- | :--- |
| `clk25_i` (25 MHz XTAL) | **`K4`** | `LVCMOS33` | Cross-referenced in `colorlight_i9plus_v6.1.md` / `litex-boards`; verify silkscreen | Control clock / standalone bench fallback; production multi-slot audio locks to backplane `MCLK = 24.576` / `12.288 MHz` via `MMCME2_ADV` (`98.304 MHz` for `YSS236`, `ADR-0010`). |
| `led_d2_o` | **`A18`** *(verify)* | `LVCMOS33` | Community `colorlight_i9plus` pinout | On-module status LED `D2`. |
| **Backplane `MCLK`/`BCLK`/`LRCLK`, TDM, SPI/QSPI, Ext-Board PMODs** | *Pending Physical Audit* | `LVCMOS33` (3.3 V) | `colorlight_i9plus_v6.1.md` + `schematic/i9plus-extboard.pdf` | **DO NOT GUESS.** Route external audio `MCLK` strictly to an `MRCC`/`SRCC` ball (`UG472`); set `CFGBVS VCCO` and `CONFIG_VOLTAGE 3.3`; never apply 5 V to HR banks (`DS181` recommended max `VCCO + 0.20 V`). |

### 1.3 Official Documentation Links (Artix-7 & Colorlight i9+)
* **Muse Lab Repo & Schematics:** `https://github.com/wuxx/Colorlight-FPGA-Projects` (`colorlight_i9plus_v6.1.md`, `schematic/i9plus-extboard.pdf`, `doc/i9plus-v6.1-pinout.png`, `doc/i9plus-v6.1-extboard-pinout.png`, `doc/B50612D-datasheet.pdf`, `doc/E_ETRON_EM_EM638325BK.PDF`).
* **AMD/Xilinx 7-Series Manuals:** `DS180` (*Overview*), `DS181` (*Artix-7 DC/AC*), `UG479` (*DSP48E1*), `UG473` (*Memory*), `UG472` (*Clocking*), `UG471` (*SelectIO*), `UG903` (*Using Constraints*), `UG906` (*Design Analysis & Closure*).

---

## 2. Phase P0 Embedded Master Target — Waveshare ESP32-P4 Revision 1.3 (ESP-IDF)

* **Board / Silicon:** **Waveshare ESP32-P4 WiFi6 PoE ETH (Silicon Revision 1.3)** — Dual-core 32-bit RISC-V (`RV32IMAFC` + 128-bit PIE SIMD extensions + hardware FPU), **360 MHz** max CPU clock on Rev 1.3 (vs. 400 MHz on v3.x), 768 KB HP L2MEM + L1 cache, 32 MB PSRAM, GDMA, I2S/TDM, SPI/QSPI, I2C, Ethernet RMII, Wi-Fi 6 companion.
* **Critical Rev 1.3 SDK Boundary (Aligned with `OpenStrata` ADR-0002):**
  * Bare-metal `esp-hal` dropped support for ESP32-P4 revisions earlier than v3.0.
  * Target Rust triple: **`riscv32imafc-esp-espidf`** via `esp-rs/esp-idf` on **ESP-IDF v5.5.x / v6.x**.
  * Mandatory `sdkconfig.defaults` flags:
    * `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`
    * `CONFIG_ESP32P4_REV_MIN_1=y`
    * `CONFIG_ESP32P4_REV_MIN_FULL=1`
* **Hard-RT & Cache Coherency Contract (`ADR-0007`):** Place RT audio ping-pong DMA buffers in internal SRAM/TCM aligned and padded to **64-byte** cache lines (`Clean + barrier` before TX DMA; pre- + post-DMA `Invalidate + barrier` for RX DMA). Never run heavy audio callbacks off PSRAM cache misses or block on Wi-Fi/Ethernet tasks.
* **Official Documentation:** Espressif *ESP32-P4 Technical Reference Manual (TRM)*, *ESP32-P4 Datasheet*, and *ESP-IDF I2S/SPI/GDMA API Reference* (`https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/`).

---

## 3. Phase P0 High-RAM Native Workstation Target — Motorola Moto G8 (`rav`)

* **SoC / ISA:** **Qualcomm Snapdragon 665 (`SM6125`)** — Octa-core ARM64 (`AArch64` NEON with **32 × 128-bit** vector registers `v0..v31`, 64-byte D-Cache lines `CTR_EL0.DminLine`).
* **Memory & Audio I/O:** ~3.56 GiB total RAM (shared with Android/Linux OS — PCM multisample pools capped via `TargetCapabilityProfile.nativeCompute.ramBytes` to prevent OOM); low-latency audio via **Android AAudio / Oboe** or **Linux ALSA**.
* **Architectural Role:** Proves **zero-FPGA native full-suite execution** (`NATIVE_FULL`), running cross-voice SoA SIMD (`fearless_simd`), shared NUPOLS/FDN/MagLS FX, optional 64-bit LLE bridges (`Gearmulator`, `FSVR`, `VOP3`, `LV2` — verifying AArch64 NEON or interpreter fallbacks), and optional decoupled `100–500 Hz` neural control via SPSC.
* **Benchmarking Discipline:** Pin audio threads to performance cores (`taskset`), control thermal DVFS cooldowns, audit `llvm-objdump` (`0` NEON `fneg`, `0` vector spills, `peak_stack <= 1024 B`), and measure per-call tail latency (`p50..p99.9..max`) alongside Fisher-Yates A/A rounds.

---

## 4. Audio Codecs, Analog I/O & Multi-FPGA TDM Backplane (`hardware/`)

### 4.1 Phase P0 Low-BOM External Audio Codecs
* **DAC — TI `PCM5102A`:** 24-bit / up to 384 kHz stereo I2S DAC (internal charge-pump line driver, `FMT = LOW` for **Philips I2S**). Verify `3.3 V` logic/analog rails and output coupling/attenuation before monitoring (`LEGAL.md`).
* **ADC — TI `PCM1808`:** 24-bit / up to 96 kHz stereo I2S ADC (`FMT = LOW` for **Philips I2S**, requires `5 V` analog `VCC` + `3.3 V` digital `VDD` — verify level compatibility on `DOUT`/`BCK`/`LRCK`/`SCKI` before wiring to `3.3 V` FPGA or ESP32-P4 pins!).
* **Critical Framing Invariant:** Philips I2S delays the MSB by **1 `BCLK`** after each `LRCLK` edge, whereas Left-Justified starts immediately; a 1-cycle framing mismatch corrupts the sign bit with full-scale distortion.

### 4.2 Expandable Multi-FPGA & SHARC TDM + CSR Backplane
* **Single Master Wordclock Domain:** Star-routed low-jitter master audio clock (`MCLK = 24.576 MHz` or `12.288 MHz`, `BCLK`, `LRCLK`) owned by one designated node (host codec or FPGA master with `TDM_MASTER_EN = 1`) so 1..16 Mode A / Mode B FPGA slots and optional SHARC+ daughterboards stay **0 ppm phase-locked** without audio slip.
* **Control Plane:** Addressed SPI/QSPI CSR bus crossing into the audio clock domain exclusively through Cummings Gray Async FIFOs (`spec/synth-fabric-csr.rdl`).
* **Bench Metrology:** Loopback characterization follows **AES17-2020** (`997 Hz` prime tone, `-60 dBFS` notched dynamic range, 4-term Blackman–Harris window) with **JCGM GUM** uncertainty propagation.

---

## 5. Phase P1 / P2 Portable FPGA Targets (Mirrors `OpenStrata`)

| Target Board | Silicon | Key Resources & Audio DSP Notes | Verified Core Pins / Caveats | Official Docs & Toolchain |
| :--- | :--- | :--- | :--- | :--- |
| **Muse Lab iCESugar-Pro v1.3 + Dock** | Lattice ECP5 **`LFE5U-25F-6BG256C`** (or `45F`) | 24,288 LUT4, 56 EBR (`DP16KD`, 1,008 Kb), 28 sysDSP (`MULT18X18D`+`ALU54B`), 32 MB SDRAM (`IS42S16160B`), 32 MB QSPI Flash, iCELink CMSIS-DAP | `clk25_i = P6` (`P3` on Colorlight i5/i9 — never mix revs!), UART `B9`/`A9`, LED `A11`/`B11`/`A12`. **`LFE5U` has 0 hard SERDES**; 24-bit audio splits across `18×18` multipliers. | `wuxx/icesugar-pro`; Lattice `FPGA-DS-02012`, `FPGA-TN-02205`; **OSS CAD Suite** (`nextpnr-ecp5`) |
| **Sipeed Tang Primer 25K (Dock)** | Gowin **`GW5A-LV25MG121`** | 23,040 LUT4, 56 B-SRAM (1,008 Kb), `MULT18X18`/`ALU54D`, `rPLL`/`CLKDIV`, 3× PMOD + 40-pin header | Verify exact `.cst` pins and `IO_TYPE` voltages against official Sipeed schematic before synthesis. | Gowin `DS1103`, `UG287`, `UG289`; **Gowin EDA** (verify `Apicula` GW5A maturity for FOSS) |
| **Generic AMD/Xilinx 7-Series / Zynq** | Artix-7 (`XC7A35T`/`100T`), Zynq-7000 (`XC7Z010`/`020`) | `DSP48E1` (25×18 + pre-adder + 48-bit acc), `RAMB36E1`, AXI4-Lite/AXI-DMA PS-PL bridge | `.xdc` constraints via FuseSoC/Edalize. | AMD `UG479`, `UG472`, `UG473`, `UG903`; **Vivado** / `openXC7` |
| **Intel/Altera Cyclone IV / V** | `5CEBA4` / `5CSEMA5` / `10CL025` | ALMs/LEs, variable-precision DSP, M9K/M10K RAM, `ALTPLL` | `.qsf` + `.sdc` constraints via Edalize. | Intel Cyclone Device Handbooks; **Quartus Prime** |

---

## 6. Phase P1 / P2 Portable MCU, SBC & Super Harvard DSP Targets

| Platform | Silicon / ISA | Audio & Control Path | Key Hardware / Real-Time Invariants | Official References |
| :--- | :--- | :--- | :--- | :--- |
| **STM32H7 / G4 / U5** (`targets/stm32-embassy`) | ARM Cortex-M7 / M4 / M33 | SAI/I2S DMA + SPI CSR (`embedded-hal` 1.0) | **RTIC** (SRP) or dedicated high-priority interrupt executor (never cooperative executor); DTCM/MPU non-cacheable or **32 B** cache-line-aligned DMA; account for `FPCCR.LSPEN` lazy stacking; `0` soft-float calls. | ST `RM0433`; ARMv7-M / ARMv8-M ARM |
| **ADI SHARC / SHARC+** (`targets/sharc-cces`) | **`ADSP-214xx` / `ADSP-215xx`** (Super Harvard SIMD) | SPORT/DAI/SRU zero-copy TCB ping-pong DMA + physical TDM daughterboard | Distinct physical `DM` (state) and `PM` (coeffs) L1 SRAM banks (`0` bank stalls); 64-bit even-word alignment for `PEx`/`PEy` SIMD; 1-cycle `PEYEN` latency slot; restore `Lx = 0` on C ABI return; FIRA/IIRA/FFTA offload only above $N \ge 32\text{–}64$. | ADI *SHARC+ Programming Reference* & *ADSP-214xx/2156x Hardware Reference* |
| **Linux RT SBCs** (`targets/linux-sbc`) | **Orange Pi RV2** (`RV64GCB + RVV 1.0`), **Orange Pi 6 Plus** (CIX Sky1 ARMv9), **Rockchip RK3588** | ALSA/JACK + `linux-embedded-hal` (`spidev`/`i2cdev`) + Zynthian/LV2 & `Gearmulator` interop | `PREEMPT_RT` / `SCHED_FIFO` + isolated CPUs for low-jitter audio; 64 B cache-line awareness. | RISC-V Privileged Spec; ARMv9/ARMv8 ARM; RK3588 TRM |
