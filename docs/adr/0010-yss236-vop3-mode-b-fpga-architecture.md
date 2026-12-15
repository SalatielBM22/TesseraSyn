<!-- SPDX-License-Identifier: Apache-2.0 -->

# ADR-0010: Yamaha YSS236 (`VOP3`) Mode B FPGA Microarchitecture on Artix-7 `XC7A50T`

* **Status:** Accepted
* **Date:** 2026-12-15
* **References:** `musicastudio/VOP3` (`docs/vop3_isa.md`, `docs/vop3_an_ram.md`, `docs/vop3_pinout.md`, `docs/vop3_outputs.md`, `src/yss236_core.h`, `src/vop3.cpp`, `BSD-3-Clause`); AMD `DS180`, `DS181`, `UG479` (`DSP48E1`), `UG473` (`RAMB36E1`), `UG472` (`MMCME2_ADV`); Parhi (*VLSI Digital Signal Processing Systems*, 1999); Cummings (*SNUG 2002 / 2008*); `spec/synth-fabric-csr.rdl`; `ADR-0003`; `ADR-0004`; `ADR-0009`.

## Context

The Yamaha **YSS236-F (`XT013A00`, "VOP3")** is a single programmable VLIW audio DSP deployed across four landmark synthesizer boards: the **FS1R** per-voice filter (`VOP3-1`, no external DRAM) and effects processor (`VOP3-2`, $2^{18}$-word DRAM), the **PLG150-AN** virtual-analog synthesis card (`0x6121`-word boot-loaded LUT RAM), and the **AN1x** synthesizer (`64 Ki`-word 1 Mbit mask ROM).

With the publication of `musicastudio/VOP3` (`BSD-3-Clause`) documenting the 512-step VLIW instruction word, host register file (`0x00..0x2D`), pipeline latencies (`LAT = 3`, `DLAT = 3`, `XFER_FROM = 3`, `CAPMIN = 5..11`), 16 LFOs, 16 EGs, and AN table memory maps, TesseraSyn can implement a clean-room, vendor-neutral SystemVerilog `YSS236` core (`rtl/core/classic_shell/yss236/`) inside Mode B of its Phase P0 FPGA target — the **AMD/Xilinx Artix-7 `XC7A50T-1FGG484`** (`120 × DSP48E1`, `75 × RAMB36E1`, `5 × MMCME2_ADV`).

Before authoring RTL (Gates G1–G4), the clock architecture, fixed-point datapath, silicon resource budget, external memory boundaries, CDC protocol, and upstream open specifications must be locked.

---

## Decision

### 1. Four-Cycle Pipelined Microarchitecture at `98.304 MHz` ($2048 f_s$)

The physical YSS236 executes **512 VLIW steps per sample** ($512 \times 48\text{ kHz} = 24.576\text{ MHz}$ step rate). While `r[128]`, `m[64]`, `t[16]`, and `idx` carry a **3-step write latency (`LAT = 3`, `DLAT = 3`)**, the running accumulator **`p` (`acc`)** can be read on the immediately following step (`asel == A_P`).

To keep the `DSP48E1` fully registered (`AREG/BREG -> MREG -> PREG`) without forcing a single-cycle `BRAM + MUL + ADD + SHIFT + CLAMP` critical path at `24.576 MHz`, the RTL core executes at **`98.304 MHz` ($4 \times 24.576\text{ MHz}$, `10.17 ns` period = 4 clock cycles per VOP3 step)**:

| Cycle | Pipeline Stage | Operations Performed |
| :---: | :--- | :--- |
| **T0** | **Fetch & Control** | Read `prog[st]`/`coef[st]` (`104`-bit word from BRAM) and `r[sr]`/`m[sm]`/`t[t]` (LUTRAM); commit queued writes maturing at step `n` (`LAT = 3`); evaluate `gate` (`w3[3:0] == 8`) and `cskip` (`w3[3:0] == 0xD`). |
| **T1** | **`DSP48E1` Stage 1 (`MREG`)** | Registered multiply `g * m2` (`25 × 18` signed); compute delay/table address `addr` (`ptr + offset[slot] + older + idx`, or `offset[slot] + idx` when `tbl == 1`) and issue BRAM/SDRAM read (`st >= 3`). |
| **T2** | **`DSP48E1` Stage 2 (`PREG`)** | Registered 48-bit ALU accumulation `(g * m2 ± a)` controlled by `sub` (`ALUMODE`) and `asel` (`A_P`, `A_R`, `A_M`, `A_NONE`). |
| **T3** | **Post-ALU & Commit** | Apply `shift` (`×1, ×2, ×4, ×16`), convergent *round-half-to-even*, and `clamp` (`0` wrap, `1` sat, `2` max(0, y), `3` abs); update `p` and `m_flag` prior to `T0` of `st + 1`; enqueue `r[]`/`m[]`/`t[]`/`idx` writes for `n + 3`; latch `wdata` / `sout`. |

* **Timing Margin (`[ANALYTICAL HYPOTHESIS]`):** At `98.304 MHz` (`10.17 ns`), fully registered `DSP48E1` stages leave ample STA margin on Artix-7 `-1` under both Vivado and `openXC7`.
* **External SDRAM Window (`VOP3-2`):** Because `CAPMIN = 5` steps corresponds to **20 cycles at `98.304 MHz` (~203 ns)**, an external SDRAM controller can absorb activate + CAS read latency and return data strictly inside the `5..11`-step capture window without stalling the VLIW pipeline.

---

### 2. Fixed-Point Datapath & `DSP48E1` Mapping (Gates G1 & G2)

The core maps directly onto Artix-7 `DSP48E1` native signed `25 × 18` + `48`-bit accumulation without multi-slice splitting:

* **`r[128]` and `m[64]` (`[-128, 128)`):** Signed **`Q8.16` (24-bit)**, fitting into `DSP48E1` port `A[24:0]` with 1 bit of headroom and preserving 4 fractional bits below the 18-bit DAC LSB (`yss236_core::dac`, `floor(v / 4)` clipped to `±8`).
* **Gain `g` (`coef` or `t[t]`):** Signed **`Q2.15` (17-bit)**, fitting into `DSP48E1` port `B[17:0]`, representing both normal signed `Q1.15` (`Class 2`) and exact unity `+1.0` (`17'sd32768`, `Class 3`) cleanly.
* **Product & Running Accumulator `p`:** `g * m2` produces signed **`Q10.31` (41-bit)**; `p` (`[-256, 256)`) is stored in signed **`Q9.16` (25-bit)**, aligned `<< 15` into `C[47:0]` with 7 guard bits.
* **Rounding & Saturation:** Every width reduction uses convergent **round-half-to-even** (`guard`/`round`/`sticky`), followed by explicit YSS236 `clamp` mode semantics (mode `0` two's-complement wrap at `±128` for `r[]` and `±256` for `p`; modes `1..3` saturating at `[-128, 128 - 2^{-16}]`; delay RAM saturating at `±32`; DAC clipping at `±8`).

---

### 3. `XC7A50T-1FGG484` Resource Budget

Available silicon resources on `XC7A50T-1FGG484`: **`120 × DSP48E1`**, **`75 × RAMB36E1`** (`150 × RAMB18E1` = `2,700 Kbits`), **`32,600` LUT6** (`52,160` LCs), **`5 × MMCME2_ADV`**.

#### A. `DSP48E1` Budget per YSS236 Instance

| Subblock | `DSP48E1` | Multiplexing Notes |
| :--- | :---: | :--- |
| Main 512-step VLIW ALU / MAC | **1** | 1 step every 4 cycles @ `98.304 MHz` |
| 16 LFOs (`wave * LFO_DEPTH`) | **1** | Time-multiplexed across 16 cycles/sample (~3% duty); optionally folded with EG |
| 16 EGs (`level + (aim - level) * k`) | **1** | Time-multiplexed across 16 cycles/sample with 256-entry `k(rate)` LUT |
| **Total per YSS236 core** | **3** *(2 if LFO+EG folded)* | **~2.5% of 120 `DSP48E1`** |

#### B. BRAM (`RAMB36E1`) & Logic Budget by Target Profile

| Storage / Profile | Size | Mapping on `XC7A50T` | Total `RAMB36E1` (% of 75) | Fits 100% On-Chip? |
| :--- | :--- | :--- | :---: | :---: |
| **Internal Microcode + Coefs + Tag** | `512 × 104` bits | `1 × RAMB36E1` (`512×72`) + `1 × RAMB18E1` (`512×36`) SDP | `1.5` | — |
| **Internal LFO Sine + EG `k[256]` LUTs** | `256×18` + `512×16` | `1 × RAMB18E1` | `0.5` | — |
| **Internal `r[128]`, `m[64]`, `slot[128]`** | `128×24`, `64×24`, `128×18` | Distributed LUTRAM (`SLICEM`, ~220–280 LUT6) | `0` | — |
| **Internal `t[16]`, `LAT=3` queues, 12-slot `CAPMIN` shift-reg** | `16×18` + 3-deep + `12×25` | Flip-Flops (~450–600 FFs; replaces 512-entry C++ history array) | `0` | — |
| **Profile 1: FS1R `VOP3-1` (Filter)** | 0 ext. words | Internal only | **`2.0` (~2.7%)** | **Yes** |
| **Profile 2: `PLG150-AN` (VA Synth)** | `0x6121` (24,865 × 16-bit LUT) | `12 × RAMB36E1` + `1 × RAMB18E1` + `2.0` internal | **`14.5` (~19.3%)** | **Yes** (multi-instance possible) |
| **Profile 3: `AN1x` (VA Synth)** | `64 Ki × 16-bit` full Mask ROM (`0x0000..0x5020` = 20,513 words) | `32 × RAMB36E1` + `2.0` internal (`~13` if base `0x0000..0x5020` only) | **`34.0` (~45.3%)** | **Yes** |
| **Profile 4: FS1R `VOP3-2` (Effects)** | `$2^{18}$ × 16–20-bit` ring (`4.19–5.24 Mbits`) | Exceeds 75 `RAMB36E1` (`130–145` needed) | **Off-chip SDRAM** | **No** (requires onboard SDRAM) |

* **Estimated Fabric Logic (`[ANALYTICAL HYPOTHESIS]`):** Typically `2,000–3,500` LUT6 (~6%–11% of `XC7A50T`) per instance including decoder, LFO/EG control, and CSR/CDC bridge, subject to post-P&R confirmation in Vivado / `openXC7`.

---

### 4. Clocking (`MMCME2_ADV`) & Multi-Slot Synchronization

Artix-7 `-1` `MMCME2_ADV` requires $f_{\text{VCO}} \in [600, 1200]\text{ MHz}$ (AMD `DS181`):

1. **Production Mode B (Recommended — 0 ppm TDM Lock):** Derive `98.304 MHz` via integer multiplication (`×4` or `×8`) from the TesseraSyn backplane master audio clock (`MCLK = 24.576 MHz` or `12.288 MHz`) using `1 × MMCME2_ADV`. Eliminates inter-slot wordclock slip across multiple FPGA cards and codecs.
2. **Standalone `25 MHz` (`K4`) Bench Fallback:**
   * Cascaded `2 × MMCME2_ADV` (2 of 5 CMTs) achieves `< 50 ppm` (`< 0.1 cent`) error from `25 MHz`.
   * Single `MMCME2_ADV` ($D = 2, M = 62.875, f_{\text{VCO}} = 785.9375\text{ MHz}, O = 8 \implies 98.2422\text{ MHz}$, $f_s \approx 47,969.8\text{ Hz}$, `-1.09 cents`) is restricted strictly to isolated bench bring-up.

---

### 5. Atomic Host Register Window & CDC (`spec/synth-fabric-csr.rdl`)

On the physical FS1R, host writes use a shared `SELECT` latch (`0x00`) that can suffer race interleaving with periodic `192 Hz` coefficient ticks if two writers share the bus.

To prevent latch corruption across clock domains, `spec/synth-fabric-csr.rdl` is extended **additively** at offset **`0x0300`** (`YSS236_VOP3` bank, plus capability bit `CAP_BITMAP[5] = YSS236_VOP3`) with an **atomic pair window**:
* The host writes `VOP3_ATOMIC_SELECT` (`SELECT_WORD[15:0]`, `TARGET_REG[23:16]`, `BIND_SELECT[24]`) followed by `VOP3_ATOMIC_DATA` (`DATA_WORD[15:0]`).
* Writing `VOP3_ATOMIC_DATA` enqueues one indivisible command frame `{BIND_SELECT, SELECT_WORD, TARGET_REG, DATA_WORD}` into a **Cummings Gray-code Asynchronous FIFO** crossing from `clk_csr` (SPI/QSPI/AXI-Lite) into the `98.304 MHz` audio domain.
* External table loading (`PLG150-AN` / `AN1x` user-supplied LUTs) uses `VOP3_EXT_MEM_ADDR` (18-bit `WA00..WA17` with auto-increment) and `VOP3_EXT_MEM_DATA` (20-bit `WD00..WD19`) gated on `RUN_ENABLE == 0`.
* `VOP3_EG_STATUS_RD` exposes a synchronized snapshot of register `0x21` (`EG_STATUS`) and the 16-bit EG completion mask.

---

## Upstream Open Items & Verification Gates

The following upstream unknowns (`musicastudio/VOP3` `docs/vop3_isa.md` §9) remain explicitly parameterized or tracked prior to claiming hardware parity:

1. Inferred 16-way per-channel `r[]` register banking on `FS1R VOP3-1` (exposed via `VOP3_PROFILE_CTRL.VOP3_1_BANK_EN`).
2. Undecoded bits in configuration registers `0x05`, `0x1B`, `0x16[1..14]`, `0x28..0x2A`, and `LFO_SPEED[11:10]`.
3. Exact chip-side EG step rate, arming rule, and `FEG_FLAT_S` (`0.78 s`) mechanism.
4. Exact `idxw` scaling and ring-buffer read-at-writer-offset edge cases (`wr5`/`same`, unused by AN `tbl = 1` programs).
5. Fixed-point `Q8.16` vs. `yss236_core.h` (`double`) differential error auditing: RTL must achieve **`0 LSB`** against the bit-exact fixed-point golden model in Cocotb/Verilator (`sim/cocotb/`) and documented LSB bounds against `musicastudio/VOP3` (`vop3_jit_check` test vectors), plus SymbiYosys formal proofs on the Gray Async FIFO (`sim/formal/`).

## Consequences

* `PLG150-AN`, `AN1x`, and `FS1R VOP3-1` profiles fit comfortably **100% on-chip** inside a single `XC7A50T` slot with >90% of `DSP48E1` slices free.
* `FS1R VOP3-2` requires pairing the core with external onboard SDRAM (board pinout verification required prior to `.xdc` closure).
* Adding `YSS236_VOP3` at `0x0300` preserves full backward compatibility with all existing `synth-fabric-csr.rdl` offsets (`0x0000`–`0x020C`).
