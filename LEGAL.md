<!-- SPDX-License-Identifier: Apache-2.0 -->

# Legal Boundaries, Clean-Room Policy & Safety Notice

## 1. Hardware Emulation, Third-Party Cores & Zero Proprietary Assets

TesseraSyn includes architectural interfaces (`rtl/core/classic_shell/`, `crates/driver-fpga-classic-shell/`, `spec/synth-fabric-csr.rdl`) and optional 64-bit emulator bridges (`Gearmulator`, selected `MAME` audio cores) enabling execution of classic digital and hybrid synthesizer hardware models.

* **Zero Firmware or ROM Distribution:** This repository contains **zero** copyrighted synthesizer firmware images, OS binaries, mask ROM dumps, preset banks, or commercial PCM sample libraries.
* **License Compatibility & Prohibited Source-Available Code:** Under TesseraSyn's strong-copyleft software/RTL license (`GPL-3.0-or-later`, see [LICENSING.md](LICENSING.md)), contributors may integrate compatible open-source projects (`GPL-3.0`, `GPL-2.0-or-later`, `LGPL`, `MIT`, `Apache-2.0`, `BSD`) with full provenance attribution. Contributors **must never** copy or link code from **non-commercial or source-available repositories** (such as `PolyForm Noncommercial 1.0.0`, e.g., `nd-matrix-1`), `GPL-2.0-only` code, or leaked proprietary schematics/RTL.
* **User Responsibility for External Images:** Runtime loaders accept user-supplied firmware or waveform images solely from hardware legally owned by the user in compliance with applicable copyright and interoperability laws.
* **Trademarks:** Product names mentioned in architectural comparisons or literature context (e.g., Yamaha, Montage, DX7, PLG150, Clavia, Nord, Roland, Korg, Moog, Access, Waldorf, Zynthian, Xilinx/AMD, Lattice, Gowin, Espressif, Motorola, Analog Devices, SHARC) are trademarks of their respective owners and are used strictly for descriptive, comparative, or academic reference without implying endorsement or affiliation.

## 2. Acoustic & Electrical Hardware Safety

Digital synthesis research—especially involving high-Q resonant filters, nonlinear waveshaping, feedback delay networks (FDNs), and experimental FPGA bitstreams—can generate full-scale (`0 dBFS`) impulses, ultrasonic aliasing, or DC offsets capable of damaging hearing, headphones, studio monitors, or amplifiers.

* Always engage hardware volume attenuation and TesseraSyn's output protection chain (DC blocker + soft clipper + `4×` true-peak limiter) before monitoring live audio.
* Verify DAC/ADC rail voltages (`3.3 V` vs. `1.8 V` FPGA I/O banks, `VCCIO`/`VCCO`) and board silkscreen revisions before powering or flashing any FPGA/MCU assembly.

## 3. Disclaimer of Warranty, Limitation of Liability & Non-Endorsement

In addition to the warranty disclaimers and limitation-of-liability clauses of **GNU General Public License v3.0 or later (`GPL-3.0-or-later`)**, **CERN Open Hardware Licence v2 — Strongly Reciprocal (`CERN-OHL-S-2.0`)**, and **Apache License, Version 2.0 (`Apache-2.0`)** (see [LICENSING.md](LICENSING.md)):

* **English Notice:** *TesseraSyn (including all specifications, contracts, schematics, RTL gateware, firmware, and software) is provided strictly **"AS IS"**, without warranty of any kind, express or implied, for lawful educational, scientific, musical, and experimental DSP/hardware research only. The maintainers (`SalatielBM22` and contributors) do not authorize, endorse, or support copyright infringement, unauthorized distribution of proprietary firmware or sample ROMs, or unsafe electrical/acoustic operation. To the maximum extent permitted by applicable law, the maintainers assume zero responsibility or liability for hearing injury, equipment damage, physical hardware built from these specifications, downstream modifications, or third-party actions.*
* **Aviso Legal em Português (Brasil):** *O projeto **TesseraSyn** (incluindo todas as especificações, contratos, esquemáticos, gateware RTL, firmware e software) é disponibilizado estritamente **"NO ESTADO EM QUE SE ENCONTRA" ("AS IS")**, sem garantias de qualquer natureza, exclusivamente para fins lícitos de pesquisa científica, estudo acadêmico, criação musical e experimentação em DSP e hardware aberto. Os mantenedores (`SalatielBM22` e colaboradores) não autorizam, endossam nem prestam suporte à violação de direitos autorais, distribuição não autorizada de firmwares ou ROMs proprietárias, ou operação elétrica/acústica insegura. Na extensão máxima permitida pela legislação aplicável, os mantenedores isentam-se integralmente de qualquer responsabilidade civil, administrativa ou penal decorrente de danos auditivos, avarias em equipamentos, montagens físicas, modificações derivadas ou atos praticados por terceiros.*
