<!-- SPDX-License-Identifier: MPL-2.0 -->

# `targets/` — Layer 3 Platform & Firmware Execution Adapters `[WIP]`

* **License:** `MPL-2.0` (`SPDX-License-Identifier: MPL-2.0`).

Each target directory is a thin composition root wiring `crates/synth-core` and selected synthesis engines to OS/RTOS audio I/O, DMA/cache coherency, MIDI/MPE, UI, and optional FPGA CSR/TDM drivers. Zero DSP math lives here.

## Target Matrix

| Priority | Target Directory | Platform | Primary Role |
| :---: | :--- | :--- | :--- |
| **P0** | [`esp32p4-idf/`](esp32p4-idf/README.md) | ESP32-P4 rev 1.3 (ESP-IDF) | Embedded master controller + native DSP + SPI/QSPI/TDM FPGA host |
| **P0** | [`moto-g8-rav/`](moto-g8-rav/README.md) | Motorola Moto G8 (`rav`, Snapdragon 665, ARM64) | High-RAM native multi-engine workstation + optional FPGA host |
| **P0** | [`host-sim/`](host-sim/README.md) | Linux / Windows WSL2 Host | Deterministic offline renderer, oracle harness & Fisher-Yates A/A bench |
| **P1** | [`stm32-embassy/`](stm32-embassy/README.md) | ARM Cortex-M7/M33 (RTIC / Embassy) | Hard-RT bare-metal MCU target |
| **P1** | [`sharc-cces/`](sharc-cces/README.md) | ADI SHARC / SHARC+ (`ADSP-214xx`/`215xx`) | Dedicated Super Harvard SIMD DSP target |
| **P1** | [`linux-sbc/`](linux-sbc/README.md) | Orange Pi RV2 / CIX / RK3588 (Linux RT) | Embedded Linux appliance workstation |
| **P2** | `desktop-plugin/` | Desktop CLAP / VST3 | Studio plugin adapter over identical `synth-core` |
