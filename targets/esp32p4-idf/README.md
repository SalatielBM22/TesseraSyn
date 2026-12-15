<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `targets/esp32p4-idf/` — Phase P0 Embedded Master Target `[WIP]`

* **Hardware:** Waveshare ESP32-P4 WiFi6 PoE ETH (Silicon Revision **1.3**), RV32IMAFC + 128-bit PIE SIMD + FPU.
* **License:** `GPL-3.0-or-later`.
* **SDK Boundary:** Strictly **ESP-IDF** (aligned with `OpenStrata` ADR-0002) to retain rev 1.3 errata, GDMA, I2S/TDM, SPI/QSPI, and Ethernet/Wi-Fi 6 companion support.
* **Hard-RT & Cache Coherency Rules:**
  * Place RT audio ping-pong DMA buffers in internal SRAM/TCM aligned to full `64 B` cache lines; execute explicit cache `Clean` + memory barrier before TX DMA and pre- + post-DMA `Invalidate` around RX DMA.
  * Pin audio callbacks to dedicated high-priority ISR/task context; never block on Wi-Fi, Ethernet, or PSRAM flash caches inside audio callbacks.
  * Acts as CSR/TDM bus master for 1..N attached `XC7A50T` (Mode A math offload and/or Mode B classic emulation slots). Note: 64-bit `Gearmulator` JIT does not target 32-bit RV32; classic synths on `ESP32-P4` run via Mode B FPGA slots or native HLE engines.
