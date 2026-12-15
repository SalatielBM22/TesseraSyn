<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `targets/stm32-embassy/` — Phase P1 ARM Cortex-M Hard-RT Target `[WIP]`

* **Hardware:** ARM Cortex-M7 / M33 MCUs (RTIC Stack Resource Policy or Embassy with dedicated high-priority interrupt executor).
* **License:** `GPL-3.0-or-later`.
* **Hard-RT Invariants:**
  * Audio DSP runs strictly in an interrupt executor / RTIC SRP task — never in a low-priority cooperative executor.
  * Place DMA buffers in DTCM or MPU non-cacheable regions (or 32 B cache-line-aligned SRAM with `Clean+DSB` TX and pre+post `Invalidate+DSB` RX).
  * Account for Cortex-M FPU lazy-stacking (`FPCCR.LSPEN`) and verify `0` soft-float library calls (`__aeabi_fmul`) in disassembly.
