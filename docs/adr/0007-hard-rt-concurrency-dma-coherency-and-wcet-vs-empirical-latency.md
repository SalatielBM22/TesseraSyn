<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0007: Hard Real-Time Concurrency, DMA Cache Coherency, and WCET vs. Empirical Latency

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** Buttazzo (*Hard Real-Time Computing Systems*, 2011); Baker (*Real-Time Systems*, 1991 — SRP); Wilhelm et al. (*ACM TECS*, 2008 — Static WCET); ARMv8-A / Cortex-M7 TRMs; Analog Devices SHARC+ Programming Reference.

## Context

Audio synthesis dropouts (*xruns*), silent DMA buffer corruption, and stack overflows arise when embedded firmware mixes cooperative async executors with audio ISRs, treats `volatile` as inter-thread synchronization, ignores write-back D-Cache coherency, or mistakes empirical CPU percentiles for formal Worst-Case Execution Time (WCET) proofs.

## Decision

Mandate four hard real-time contracts across all targets (`targets/`):

1. **Zero-Allocation, Lock-Free Audio Callbacks:** Audio callbacks and DMA ISRs prohibit heap allocation, blocking mutexes, syscalls, and unbounded loops (every nonlinear VA solver uses a fixed iteration cap `2–4`). Inter-thread communication uses strictly power-of-two **SPSC ring buffers** or double-buffers with explicit `Acquire`/`Release` atomic ordering (never `volatile` alone).
2. **Interrupt & Executor Isolation:** On MCUs (`STM32`, `ESP32-P4`), audio DSP executes inside dedicated high-priority interrupt executors or RTIC Stack Resource Policy (SRP) tasks — never inside low-priority cooperative executors starved by Wi-Fi, USB, or UI rendering.
3. **Explicit DMA & D-Cache Coherency:** On targets with write-back D-Cache (`ESP32-P4`, Cortex-M7, ARM64, SHARC+), place DMA ping-pong buffers in TCM/L1 SRAM or MPU non-cacheable regions, **or** align buffers strictly to full cache-line boundaries (`32 B` / `64 B`) and execute `Clean + DSB` before TX DMA and **pre- + post-DMA `Invalidate + DSB`** around RX DMA. On SHARC+, enforce distinct physical `DM`/`PM` L1 SRAM banks, restore `Lx = 0` at C ABI exits, and respect the 1-cycle `PEYEN` effect latency slot.
4. **Honest WCET Accounting:** Hardware cycle histograms (`DWT->CYCCNT`, `mcycle`, `CNTVCT_EL0`, `EMUCLK`, `RDTSCP` reporting `p50/p95/p99/p99.9/max`) are documented strictly as **empirical latency distributions**, never as formal static WCET proofs. Static stack depth (`cargo-call-stack` / `-fstack-usage`) is audited separately against target SRAM ceilings.

## Consequences

* Eliminates silent cache-coherency bugs that pass in QEMU/host simulation and fail on physical silicon.
* Guarantees bounded recovery behavior across all P0/P1 embedded and mobile targets.
