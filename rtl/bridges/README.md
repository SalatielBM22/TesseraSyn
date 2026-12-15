<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `rtl/bridges/` — Control-Bus, CDC, TDM & Audio Codec Bridges `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Language:** Pure vendor-neutral **SystemVerilog (IEEE 1800-2017)** (`ADR-0011`). All multi-bit CDC bridges and handshakes MUST carry SVA formal proofs under `sim/formal/`.

## Planned Modules (150–400 LOC Target Each)

* `spi_to_csr.sv` — SPI slave bridge translating host transactions (`ESP32-P4`, `STM32`, `Linux SBC`) into the `PeakRDL-regblock` CSR bus (`spec/synth-fabric-csr.rdl`).
* `qspi_to_csr.sv` — High-throughput QSPI host CSR & bulk ROM-window loader bridge for Mode B classic slots.
* `axil_to_csr.sv` — AXI4-Lite pass-through adapter for Zynq-7000 / soft-SoC / LiteX integrations.
* `cdc_gray_async_fifo.sv` — Cummings SNUG 2002 Gray-code asynchronous FIFO bridging `clk_csr` $\leftrightarrow$ `clk_audio` (verified via SymbiYosys BMC/$k$-induction for zero overflow/underflow and single-bit Gray pointer transitions).
* `cdc_sync_2ff.sv` — Parameterizable 2-FF / 3-FF `ASYNC_REG` single-bit control & reset synchronizer (async-assert, sync-deassert per clock domain).
* `tdm_multi_slot_router.sv` — Star-locked multi-FPGA TDM audio router honoring `TDM_ROUTING` (`TX/RX_SLOT_OFFSET`, `CH_COUNT`, `TDM_MASTER_EN`) with 0 ppm wordclock lock.
* `i2s_philips_bridge.sv` — Synchronous full-duplex **Philips I2S** bridge (1-`BCLK` MSB delay after `LRCLK` edge) interfacing external `PCM5102A` (DAC) and `PCM1808` (ADC) codecs.
