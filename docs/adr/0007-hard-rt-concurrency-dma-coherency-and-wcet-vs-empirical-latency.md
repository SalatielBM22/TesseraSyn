<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0007: Hard Real-Time Concurrency, DMA Coherency, and WCET vs. Empirical Latency

* **Status:** Accepted
* **Date:** 2026-12-15

## Context

Workstation audio dropouts (xruns), silent DMA corruption on write-back D-Cache cores, and subtle memory-reordering races on weakly ordered ARM64/RISC-V CPUs are the primary failure modes of cross-platform embedded audio engines.

## Decision

1. **Zero-Allocation, Zero-Lock Audio Callbacks:** Audio ISRs and callbacks (`ESP32-P4`, `Moto G8 rav`, `STM32`, `SHARC`) execute strictly with `no_alloc`, zero mutexes, zero syscalls, and fixed-iteration nonlinear solvers (`2–4` Newton–Raphson/Halley iterations max). All voice arenas, FDLs, and lookahead rings are pre-allocated in `prepare()`.
2. **Lock-Free Control-to-Audio Synchronization:** Cross-thread / ISR-to-task communication uses power-of-two **SPSC ring buffers** or double-buffered **seqlocks** with explicit `Acquire`/`Release` atomic ordering. `volatile` is strictly restricted to typed MMIO register access paired with hardware barriers (`DSB`/`DMB`/`fence`) and is never used for inter-thread synchronization.
3. **Non-Coherent DMA & Cache Coherency:**
   * Place DMA ping-pong buffers in TCM / L1 SRAM or MPU-marked non-cacheable regions whenever silicon permits.
   * Otherwise align every DMA buffer start and length to full cache-line boundaries (`32 B` Cortex-M7; `64 B` ARM64 `CTR_EL0.DminLine` / RISC-V `ESP32-P4` / SHARC+) to prevent false-sharing clobbering, executing `Clean + DSB` before TX DMA and **pre- + post-DMA `Invalidate + DSB`** for RX DMA.
4. **RTOS & SHARC Target Rules:**
   * On `STM32`, prefer **RTIC** (Stack Resource Policy priority ceiling — Baker, 1991) or a dedicated high-priority interrupt executor (never running DSP inside Embassy's cooperative executor alongside USB/network tasks); account for Cortex-M FPU lazy stacking (`FPCCR.LSPEN`).
   * On `SHARC/SHARC+`, isolate delay state (`DM`) and filter coefficients (`PM`) in distinct physical L1 SRAM banks (`0` bank stalls), enforce 64-bit alignment for `PEx/PEy` SIMD, honor `MODE1.PEYEN` 1-cycle latency, and restore `Lx = 0` before returning to C ABI.
5. **Honest WCET Accounting (Wilhelm et al., 2008):** Empirical cycle histograms (`p50`, `p95`, `p99`, `p99.9`, `max` via `DWT->CYCCNT`, `mcycle`, `CNTVCT_EL0`, `RDTSCP`, `EMUCLK`) are tracked as statistical runtime telemetry (`EMPIRICAL_PERCENTILES_ONLY`) and are **never** claimed as formal static Worst-Case Execution Time (`STATIC_WCET_PROVEN`) proofs without deterministic memory placement, bounded call-graph stack analysis, and static path verification.
