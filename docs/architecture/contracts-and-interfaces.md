<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contracts and Interfaces (`spec/`)

> **Status:** `[WIP, Work In Progress]` — Contract-First Boundary Registry

TesseraSyn enforces **Contract-First** collaboration and disciplined **API Design** (Hyrum's Law, the One-Version Rule, Parse-Don't-Validate, and consistent `no_std` error semantics) across every boundary where Rust, C/C++, Python/Julia oracles, Amaranth DSP generators, host UIs, or SystemVerilog gateware communicate.

---

## 1. Authoritative Boundary Matrix

Every boundary has **exactly one** machine-checkable source of truth. Duplicate handwritten schemas, register offset tables, or ad-hoc mock payloads are prohibited.

| ID | Boundary | Authoritative Artifact | Producer(s) | Consumer(s) | Verification Rule |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **B1** | **Target Capabilities** | `spec/target-capability.schema.json` | Board/Target adapters (`targets/*`) | `synth-core` planner | Validated at startup (`prepare()`) to select native CPU vs. FPGA math offload and enumerate Mode B slots. |
| **B2** | **Plug-and-Play Engines** | `spec/engine-manifest.schema.json` | Synthesis engine crates, Layer 3 bridges & FPGA shells | `synth-core` registry & UI | Declares paradigm, arithmetic/phase formats, anti-aliasing tier, latency, WCET status, and parameter smoothing bounds. |
| **B3** | **Multi-Part Performance Rig** | `spec/performance-rig.schema.json` | Preset loader / UI / offline DDSP tools | `synth-core` scene graph | Parsed once at boundary into validated structs; deployed via idempotent atomic Mute-Swap. |
| **B4** | **DSP Coefficient & VLSI Manifest** | `spec/dsp-coeff-manifest.schema.json` | `sim/oracles/` (`Python/mpmath` & `Julia/BigFloat` `>128-bit`) | `rtl/core/accel/` Amaranth Mode A generators (`ADR-0011`) & `sim/cocotb/` `0 LSB` scoreboards | Fail-loud consumer audit: dual SHA-256 (`payloadSha256`, `tapsBinarySha256`), exact $Q_{m.n}$ bounds, recalculated $L_1$-norm bit-growth, Parhi folding ($D_F \ge 0$) / C-slowing proofs, and zero silent re-quantization (shared with `OpenStrata`). |
| **B5** | **Real-Time Control Plane** | `spec/control-packet.proto` | MIDI 2.0/MPE, panel macros, `100–500 Hz` neural controller | Audio callback via SPSC | Fixed-size binary frames; `Acquire`/`Release` ordering; slew clamping (`max_slew_per_sec`); deterministic `neural_overrun_fallback`. |
| **B6** | **FPGA Control & Status (CSR)** | `spec/synth-fabric-csr.rdl` | Host CSR drivers (`driver-fpga-*`) | FPGA shell (`rtl/bridges/`, `rtl/core/`) | `PeakRDL-regblock` generates SystemVerilog CSR decoders and Rust register definitions + Cocotb register tests. |
| **B7** | **Intra-FPGA DSP & Multi-Slot Audio** | `ADR-0003` / `ADR-0010` (`AXI4-Stream` + star-locked TDM/I2S) | Mode A Amaranth & Mode B SystemVerilog stages | Downstream stages / multi-board TDM backplane | `amaranth.lib.wiring` signature checks + Verilator `--lint-only -Wall` + SVA AXI4-S / Gray CDC FIFO assertions. |

---

## 2. Core Interface Design Rules

### 2.1 Hyrum's Law & Information Hiding
* Treat every observable behavior (register reset values, sample endianness, error variants, voice-stealing order, atomic swap latency, TDM slot offset) as a public commitment.
* Never leak internal storage details (raw ESP-IDF `esp_err_t` codes, raw C++ emulator pointers, or raw FPGA fixed-point shift offsets) across Layer 2 crate boundaries. Map them at Layer 3 adapter edges into canonical domain types.

### 2.2 One-Version Rule & Additive Evolution
* Evolve contracts additively: add optional fields, new `#[non_exhaustive]` enum variants, or new CSR bank offsets (as done for `YSS236_VOP3 @ 0x0300` in `ADR-0010`) while preserving existing offsets, units, and semantics.
* Never silently rename a field, repurpose an existing CSR bitfield, or alter physical units (`_hz`, `_cents`, `_db`, `_samples`). Breaking changes require bumping `schemaVersion` / `CONTRACT_VER`.

### 2.3 Parse, Don't Validate (Boundary-Only Validation)
* **Validate strictly at edges:** JSON rigs/manifests, DSP coefficient manifests (`dsp-coeff-manifest.schema.json`), MIDI 2.0/MPE streams, SPI/QSPI CSR reads (`FABRIC_ID == 0x5453594E`), and user-supplied external ROM descriptors.
* **Trust validated newtypes internally:** Once constructed as `Hz`, `Cents`, `GainDb`, `PartIndex`, `SlotId`, or verified manifest objects, inner Layer 2 audio callbacks execute with zero defensive panics and zero allocations, while Amaranth generators fail loudly prior to elaboration on any invariant mismatch.

### 2.4 Consistent `no_std` Error Semantics (`SynthError`)
* Every fallible public API returns `core::result::Result<T, SynthError>` where `SynthError` is `#[non_exhaustive]` and implements `core::error::Error` (stable in `no_std` since Rust 1.81).
* Distinguish cleanly between:
  * **Caller / Schema Error:** `InvalidParameter`, `SchemaValidationFailed`, `IdempotencyConflict`, `IncompatiblePlan` (non-retryable without fixing input).
  * **Transient Real-Time / Bus Fault:** `QueueFull`, `BufferOverrun`, `BufferUnderflow`, `BusFault` (recoverable via deterministic fallback or resync).
  * **Hardware / Contract Mismatch:** `ContractMismatch`, `SlotUnavailable`, `PllUnlockTimeout`, `RomChecksumFailed`.

### 2.5 Idempotency, Atomic Mute-Swap & Plan Type-Tagging
* Performance scene loads (`spec/performance-rig.schema.json`) carry a client-derived `idempotencyKey`. Re-applying an identical `(idempotencyKey, payload_hash)` is a safe no-op; reusing an `idempotencyKey` with a different payload fails loudly with `SynthError::IdempotencyConflict`.
* Live topology/rig switches execute via pre-allocated double buffers (**Mute-Swap**) or Wefers **3-bin frequency-domain $\sin^2/\cos^2$ crossfades** (`synth-fx-spatial`), while FPGA parameter banks flip atomically on frame boundaries (`FABRIC_CTRL.ATOMIC_COMMIT`).
* Spectrum (`UnorderedSpectrum<F>`), wavetable, and voice-pool handles are type-tagged by sample rate, block size, and backend plan so mismatched buffers fail at compile time or `prepare()`.

---

## 3. Authoritative FPGA CSR Bank Overview (`spec/synth-fabric-csr.rdl`)

| Offset Range | Bank / Register | Access | Semantic Contract |
| :--- | :--- | :---: | :--- |
| `0x0000` | `FABRIC_ID` | RO | Constant ASCII magic `0x5453594E` (`"TSYN"`) probed at driver init |
| `0x0004` | `SLOT_CAPS` | RO | `SLOT_ID`, `SLOT_MODE`, `CAP_BITMAP` (`Farrow`, `SVF_CSlow`, `FM_CORDIC`, `FDN`, `ClassicCPU`, `YSS236_VOP3`), `TDM_CH_COUNT`, `CONTRACT_VER` |
| `0x0008`–`0x0010` | `FABRIC_CTRL`, `FABRIC_STATUS`, `TDM_ROUTING` | RW / RO | Global enable, output mute, `ATOMIC_COMMIT`, `TDM_MASTER_EN`, PLL/TDM/CDC/saturation/overrun telemetry, multi-FPGA TDM slot mapping |
| `0x0100`–`0x0108` | `MATH_ACCEL` (`Mode A`) | RW | `VOICE_MASK`, `PARAM_INDEX`, `PARAM_DATA` (`Q1.31`) for Amaranth Mode A accelerators |
| `0x0200`–`0x020C` | `CLASSIC_SLOT` (`Mode B`) | RW | `CLASSIC_CTRL` (`HOLD_IN_RESET`, `ROM_LOAD_MODE`, `IMAGE_CRC32_VALID`), `ROM_WINDOW_ADDR`, `ROM_WINDOW_DATA`, `MIDI_TX_FIFO` |
| `0x0300`–`0x031C` | `YSS236_VOP3` (`Mode B` ext., `ADR-0010`) | RW / RO | `VOP3_PROFILE_CTRL`, `VOP3_STATUS`, atomic `{SELECT_WORD, TARGET_REG, DATA_WORD}` Gray CDC FIFO pair (`VOP3_ATOMIC_SELECT` / `VOP3_ATOMIC_DATA`), `VOP3_EG_STATUS_RD`, external table loader (`VOP3_EXT_MEM_*`), `VOP3_SERIAL_MAP` |

---

## 4. Mandatory 7-Step Contract Change Protocol

Never modify Rust, C/C++, Amaranth, or SystemVerilog first and retrofit `spec/` afterward:

1. **Propose** the consumer requirement, backward-compatibility impact (One-Version Rule), and ADR update if architectural.
2. **Edit** the canonical artifact under `spec/`.
3. **Review** the contract diff across both provider and consumer views (host, DSP engine, oracle, FPGA shell).
4. **Regenerate** derived CSR decoders (`PeakRDL`), Protobuf bindings, and Amaranth datapaths using pinned offline generators.
5. **Update** provider and consumer implementations against the regenerated contract.
6. **Verify** both sides against the *same* contract artifact (schema lint, `0 LSB` Amaranth/Cocotb tests, `embedded-hal-mock` tests, and `>128-bit` oracle checks).
7. **Merge** only when generated diffs are audited and all five engineering gates (`G1–G5`) pass.
