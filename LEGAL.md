<!-- SPDX-License-Identifier: Apache-2.0 -->

# Legal, Clean-Room Emulation & Safety Disclaimers

## 1. Clean-Room Hardware Emulation Policy (Zero Proprietary Assets)

TesseraSyn supports expandable FPGA slots designed to host clean-room hardware recreations of classic digital synthesizers and DSP/CPU architectures (`rtl/core/classic_shell/`, `crates/driver-fpga-classic-shell/`).

* **Zero Proprietary Firmware or ROM Distribution:** This repository does **not** contain, host, link to, or distribute copyrighted operating systems, factory patch banks, sample wave-ROMs, microcode dumps, or proprietary decryption keys belonging to any commercial instrument manufacturer.
* **User-Supplied Legal Dumps Only:** Any classic hardware slot that loads external firmware or wave-ROM images expects the end user to supply legally obtained binary images dumped from hardware they lawfully own, strictly within applicable local interoperability and archival statutes.
* **Clean-Room RTL Provenance:** All RTL modules committed to `rtl/` must be authored strictly from publicly available semiconductor datasheets, instruction-set architecture manuals, published academic papers, and lawful black-box behavioral measurements. Submitting decompiled proprietary firmware or copyrighted schematics is forbidden and will be rejected.

## 2. Trademarks & Product Names

All third-party product names, synthesizer models, silicon families, and trademarks mentioned in architectural comparisons or hardware compatibility notes (including but not limited to Yamaha, Montage, Nord, Korg, Roland, Access, AMD/Xilinx Artix-7, Lattice ECP5, Gowin, Espressif ESP32-P4, Qualcomm Snapdragon, Motorola, Analog Devices SHARC, and Zynthian) belong to their respective owners. Their mention is strictly descriptive and implies no affiliation, sponsorship, or endorsement.

## 3. Acoustic & Electrical Safety Disclaimer

* **Hearing & Transducer Protection:** Experimental DSP synthesis, self-oscillating resonant filters (TPT/ZDF ladders, FDN tanks), fixed-point overflow bugs, or invalid external firmware images can produce full-scale (`0 dBFS`) DC offsets, ultrasonic oscillations, or sudden broadband bursts capable of damaging headphones, studio monitors, amplifiers, or human hearing. Always test new engines and bitstreams with hardware volume attenuated, a verified true-peak limiter engaged, and DC-blocking protection on analog outputs.
* **Hardware & Power-Rail Responsibility:** Custom FPGA backplanes, I2S/TDM interconnections, and DAC/ADC carrier boards (`hardware/`) are provided "AS IS" without warranty. Verify bank voltages (`VCCO`/`VCCIO`: `1.8 V` vs. `3.3 V`) and pinout revisions against physical board silkscreen before powering or flashing any target.
