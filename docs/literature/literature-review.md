<!-- SPDX-License-Identifier: Apache-2.0 -->

# TesseraSyn Scoping Literature Review `[WIP]`

* **Generated:** 2026-12-15
* **Review Type:** Scoping Review (with reproducible search log, structured evidence extraction, and confidence-graded synthesis)
* **Search Window:** Foundational DSP/synthesis classics (1972–2018) + Recent state of the art (2019–2026)
* **Shared Provenance:** Multirate/Farrow, FPGA VLSI/CDC, WCET, numerical precision, and BMOA baselines are carried over with attribution from `SalatielBM22/OpenStrata`.

---

## 1. Research Question

**Technical Scoping Framing (System / Method / Baseline / Evaluation Metrics):**

* **System / Domain:** Hardware-agnostic, multi-paradigm real-time polyphonic synthesizer workstation spanning embedded MCUs (`ESP32-P4 rev 1.3`, `STM32`), mobile/SBC ARM64/RISC-V SIMD hosts (`Moto G8 rav`, `Orange Pi`), Super Harvard DSPs (`SHARC+`), and dual-mode multi-vendor FPGAs (`Artix-7 XC7A50T`, `Lattice ECP5`, `Gowin GW5A`).
* **Method / Intervention:** Five-layer Contract-First Ports & Adapters `#![no_std]`/`#![forbid(unsafe_code)]` Rust DSP core (`fearless_simd` SoA, PolyBLEP/BLAMP, TPT/Cytomic SVF, ZDF/MNA WDF, branchless ADAA, Polyphase + Modified/Transposed Farrow ASRC, practical NUPOLS `rtconv-simd`, unilossless FDN, AllRAD/MagLS, `4×` true-peak limiting, BS.1770-5) coupled with optional **Amaranth Mode A** DSP offload, **SystemVerilog Mode B** classic emulation slots (`YSS236`, `jt*`, `fx68k`), and decoupled offline DDSP / `100–500 Hz` neural control.
* **Comparison Baseline:** Monolithic OS-coupled synth workstations, naive Lagrange/linear sample interpolation, Direct Form II modulated filters, unguarded ADAA/subnormal loops, end-to-end raw neural audio generators on RT threads, and vendor-locked FPGA audio cores.
* **Evaluation Metrics:** Worst-case ASRC imaging (`< -140 dB`), oscillator/waveshaper alias suppression (SNR/THD+N per AES17-2020), energy passivity ($E_{n+1} \le E_n$), `0 LSB` RTL vs. fixed-point parity audited against `>128-bit` quantized-input oracles with BMOA (`<B, M, O>`), ITU-R BS.1770-5 compliance (`<= 0.05 LU`, `<= 0.1 dBTP`), core-pinned Fisher-Yates A/A speedups, per-call tail latency (`p50..max`), and FPGA `DSP48E1`/BRAM/$F_{\max}$ utilization.

---

## 2. Inclusion & Exclusion Criteria

* **Included:** Peer-reviewed journal and conference papers (IEEE, ACM, JASA, JAES, EURASIP, DAFx, ICASSP, ICLR, ISMIR, SIAM, Springer), verified **arXiv** preprints (explicitly labeled `[Preprint]`), **SciSpace**-indexed primary DSP manuscripts, **Lacuna Research Search** records, normative international/Brazilian engineering standards (IEEE, AES, ITU-R, EBU, Accellera, ARM, ABNT, JCGM), verified open-hardware FPGA board repositories, and GPL-3.0-compatible open-source synthesis/emulation/RTL projects (`docs/references/reusable-ecosystem.md`).
* **Excluded:** Unverified blog claims without mathematical or datasheet backing, proprietary closed-source synthesizer/emulator internals, `GPL-2.0-only` code, and non-commercial / source-available repositories (such as `PolyForm Noncommercial 1.0.0`) incompatible with TesseraSyn's `GPL-3.0-or-later` / `CERN-OHL-S-2.0` / `Apache-2.0` policy (`ADR-0009`).

---

## 3. Structured Evidence Extraction Table

| Study / Source | Type | Domain | Method / Architecture | Key Quantitative / Architectural Finding | Limitations / Caveats |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Välimäki, Pekonen & Nam (2012)**, *JASA*; **Esqueda et al. (2016)**, *IEEE/ACM TASLP* | Primary (Peer-Reviewed) | Alias-Free VA Oscillators | 3rd-order integrated B-spline PolyBLEP ($C^0$) & PolyBLAMP ($C^1$) | Perceptually alias-free classic waveforms up to `7.8 kHz` @ `44.1 kHz` and `~80 dB` triangle SNR without oversampling. | Requires exact fractional reset scaling for hard sync and high-frequency pitch modulation. |
| **Zavalishin (2018)**; **Simper (2011–2013)**; **D'Angelo & Välimäki (2014)**; **Werner et al. (2015)** | Primary / Monograph | Modulated VA Filters & WDF | Cytomic/TPT SVF, ZDF Moog/Diode ladders, MNA R-type & Vector WDF | Orthogonal cutoff/Q stability under audio-rate FM (SVF coeffs in `[0, 2]`) and energetic passivity in nonlinear multiport circuits. | Nonlinear ZDF requires fixed iteration cap (`2–4` NR/Halley steps) for bounded WCET. |
| **Parker et al. (2016)**; **Bilbao et al. (2017)**; **Holters (2019)**; `arXiv:2512.20211v3` | Peer-Reviewed + `[Preprint]` | Nonlinear Anti-Aliasing | ADAA1/ADAA2, Stateful ADAA, singularity-free ADAA | Suppresses waveshaper aliasing significantly without heavy oversampling; `F1(0)=0` and midpoint fallback guard catastrophic cancellation when `|dx| < eps`. | Introduces `0.5`/`1.0`-sample group delay and slight HF droop near Nyquist. |
| **Farrow (1988)**; **Vesma et al. (2002)**; **Vesma & Saramäki (2007)**; **Unser (1999)** | Primary (Peer-Reviewed, shared `OpenStrata`) | PCM & Granular ASRC | Hybrid Polyphase + Modified/Transposed Farrow ($\tilde{\mu} = \mu - 0.5$) & IIR-prefiltered B-splines | Achieves `< -140 dB` worst-case imaging with halved subfilter multipliers via Type-II/IV symmetry; Transposed Farrow prevents aliasing during upward pitch transposition. | Direct Farrow aliases when decimating; B-splines ($n \ge 2$) require causal/anti-causal prefiltering. |
| **Engel et al. (2020)**; **Shan et al. (2022)**; **Caspe et al. (2022)**; **DMSP (`2407.05516`)**; **DiffGFDN (`2508.06686`)**; `arXiv:2510.00238` | Peer-Reviewed + `[Preprint]` | Offline DDSP & Sound Matching | Differentiable wavetables, DDX7 FM, DiffMoog, modal banks & differentiable FDNs | Gradient fitting excels offline to extract compact, interpretable deterministic patches (~149 FLOPs/sample in `2510.00238` FDN rendering). | Finite statistical error floors (`10^-2..10^-5`) and OOD jumps preclude direct RT neural waveform generation in Layer 2. |
| **Wefers (2015)**; **Schlecht & Habets (2016/2019)**; **Välimäki et al. (2017)**; **Zotter & Frank (2019)**; **Giannoulis et al. (2012)**; **Hämäläinen (2002)** | Primary (Peer-Reviewed / Ph.D.) | Shared FX, Spatial & Protection | Practical NUPOLS (`clearance > 0` + 3-bin crossfade), unilossless FDN, FVN, AllRAD/MagLS, log-domain comp, $O(1)$ `4×` TP limiter | Guarantees click-free dynamic IR morphing, lossless orthogonal reverb prototypes, binaural ITD/ILD fidelity, and zero inter-sample overshoots. | Zero-clearance canonical NUPOLS schedules fail hard-RT deadlines; BS.1770 K-weighting must be recomputed in `f64` for $f_s \neq 48\text{ kHz}$. |
| **Parhi (1999)**; **Cummings (2002/2008)**; `arXiv:2502.00231v1`; `arXiv:2608.10116v1`; `arXiv:2609.16488v1` | Canonical + `[Preprint]` | FPGA Audio Synthesis & VLSI | Iteration bound $T_\infty$, TDM *C-slowing*, TDM CORDIC/polyphase, error-bounded fixed-point IIR, Gray Async FIFOs | Enables multi-voice TDM pipelining on registered `DSP48E1` slices (`25×18` native on `XC7A50T`) with metastability-safe multi-clock CDC. | Unpipelined recurrent chains fail STA; generated HDL requires post-synthesis packing audits. |
| **Wilhelm et al. (2008)**; **Buttazzo (2011)**; **Shibata & Petrogalli (2020)**; **Jiang et al. (`2607.27270v1`)** | Peer-Reviewed + `[Preprint]` | Hard-RT WCET, SIMD & Metrology | Static WCET vs. empirical profiling, SLEEF Estrin FMA transcendentals, BMOA (`<B, M, O>`) | Separates empirical cycle telemetry from formal WCET proofs, eliminates scalar `libm` calls in SIMD hot loops, and attributes numerical deviation separately from speedups. | Empirical histograms cannot certify hard-RT bounds on cached/OS-scheduled mobile CPUs. |

---

## 4. Thematic Synthesis (Confidence-Graded)

1. **Bandlimited Oscillators, Modulated VA Filters & ADAA (`High Confidence`):** Peer-reviewed VA literature converges on 3rd-order integrated B-spline PolyBLEP ($C^0$) and PolyBLAMP ($C^1$), Cytomic/TPT SVF and fixed-iteration ZDF ladders, MNA/Vector WDFs, and midpoint-guarded ADAA1/ADAA2 (`arXiv:2512.20211v3`, `arXiv:2604.09246v1`).
2. **High-Dynamic-Range PCM & Granular Resampling (`High Confidence`):** Hybrid Polyphase + Modified/Transposed Farrow ASRC (Vesma & Saramäki, 2007; Vesma et al., 2002) delivers `< -140 dB` imaging with halved multipliers via $\tilde{\mu} = \mu - 0.5$ symmetry and maps natively onto Artix-7 `DSP48E1` pre-adders.
3. **Offline Differentiable Analysis vs. Real-Time Deterministic Rendering (`High Confidence`):** DDSP, Differentiable Wavetable Synthesis, DDX7, DiffMoog, DMSP, and DiffGFDN validate `ADR-0006`: run differentiable optimization offline to extract interpretable deterministic patches, while confining any live neural policy to a decoupled `100–500 Hz` control thread with passivity and slew bounds.
4. **Hybrid Amaranth + SystemVerilog FPGA Gateware & Mode B Classic Cores (`High Confidence`):** Pairing Amaranth Mode A math generators driven by SHA-256-verified `Q_{m.n}` manifests (`spec/dsp-coeff-manifest.schema.json`, `ADR-0011`) with pure SystemVerilog silicon shells, Cummings Gray CDC FIFOs, and clean-room/GPLv3 Mode B cores (`YSS236` per `ADR-0010`, `jotego/jt*`, `ijor/fx68k`) bridges mathematical rigor and multi-vendor portability.
5. **Spatialization, Mastering Protection & Metrology (`High Confidence`):** Practical NUPOLS (`clearance > 0`), unilossless FDNs + FVN, AllRAD/MagLS, Giannoulis log-domain compression, Hämäläinen $O(1)$ `4×` true-peak limiting, and AES17-2020 / ITU-R BS.1770-5 audited via `>128-bit` quantized-input oracles and BMOA form a verifiable mastering chain.

---

## 5. Identified Engineering Gaps (TesseraSyn's Contribution Space)

1. **Unified `#![no_std]` Multi-Paradigm Core + Optional Dual-Mode FPGA Fabric:** Existing open-source synths either target desktop/Linux-only runtimes or single-paradigm MCU/FPGA firmwares without a shared contract-first capability router bridging native ARM64 SIMD (`Moto G8 rav`), MCUs (`ESP32-P4`), SHARC+, and expandable Mode A/B FPGAs (`XC7A50T`).
2. **Contract-Verified Oracle-to-HDL Pipeline:** Sharing `spec/dsp-coeff-manifest.schema.json` with `OpenStrata` closes the gap between `>128-bit` Python/Julia mathematical synthesis and Amaranth/SystemVerilog gateware via exact $L_1$-norm bit-growth, Parhi scheduling proofs, and dual SHA-256 hashing.
3. **Clean-Room & Strong-Copyleft Classic Hardware Convergence:** Option A (`ADR-0009`) plus `musicastudio/VOP3` (`ADR-0010`), `Gearmulator`, `FSVR`, and `jotego/jt*` unify software LLE, FPGA Mode B hardware slots, and modern native synthesis under one multi-part spatial rig without proprietary ROM distribution.

---

## 6. Reproducible Search Audit Log

| Source / Index | Date | Query / Scope | Filter | Key Retrieved / Verified Works |
| :--- | :---: | :--- | :--- | :--- |
| **Lacuna Research Search** | 2026-12-15 | `DDSP differentiable digital signal processing synthesis audio`, `differentiable feedback delay network reverberation FDN audio` | ML/Audio corpus (OpenReview, DBLP, IEEE, arXiv) | Engel et al. (ICLR 2020 — DDSP), MIDI-DDSP (ICLR 2022), Ramirez et al. (ICASSP 2021), Perceptual–Neural–Physical Sound Matching (ICASSP 2023 & IEEE/ACM TASLP 2024), `arXiv:2105.13940v3`, `arXiv:2510.00238`, `arXiv:2510.06204` |
| **arXiv (via Web)** | 2026-12-15 | `"differentiable" "wavetable" OR "modal" synthesis`, `"DDX7"`, `"PolyBLEP" OR "antiderivative antialiasing"`, `"FPGA" "synthesizer" OR "IIR" OR "polyphase"`, `"tiny colorless" FDN` | All years, English | `arXiv:2111.10003v4`, `arXiv:2208.06169`, `arXiv:2401.12570v1`, `arXiv:2407.05516v1`, `arXiv:2502.00231v1`, `arXiv:2505.11375v1`, `arXiv:2506.07199v1`, `arXiv:2508.06686v1`, `arXiv:2512.16318`, `arXiv:2512.20211v3`, `arXiv:2604.09246v1`, `arXiv:2608.10116v1`, `arXiv:2609.16488v1`, `arXiv:2612.10835` |
| **SciSpace (`scispace.com`)** | 2026-12-15 | `"Farrow"`, `"Wave Digital Filter"`, `"Antiderivative Antialiasing"`, `"Filtered Velvet Noise"`, `"Virtual Analog Modeling"`, `"Directional Feedback Delay Network"` | Indexed PDFs & citation graphs | Farrow (1988), Bernardini, Maffezzoni & Sarti (Vector WDF, IEEE TCAS-I), Bilbao et al. (2017, ADAA IEEE SPL), Välimäki et al. (2017, FVN Appl. Sci.), Alary et al. (2018, Directional FDN), Välimäki (2013) |
| **GitHub Ecosystem Audit** | 2026-12-15 | `dsp56300/gearmulator`, `musicastudio/FSVR`, `musicastudio/VOP3`, `musicastudio/Hollow`, `WouterVanNifterick/synp`, `zynthian/*`, `amaranth-lang/amaranth`, Verilog audio cores | Verified repos & licenses | `gearmulator` (`GPL-3.0-only`), `FSVR` (`GPL-3.0`), `VOP3` (`BSD-3-Clause`), `Hollow` (`GPL-3.0`), `synp` (`MIT`), `zynthian` (`GPL-3.0+`/`LGPL-3.0`), `amaranth` (`BSD-2-Clause`), `pichenettes/eurorack` (`MIT`), `chowdsp_wdf` (`BSD-3`), `sst-*`/`dexed` (`GPL-3.0+`), `mame` (`GPL-2.0+`), `jotego/jt*` (`GPL-3.0`), `ijor/fx68k` (`LGPL-2.1`) |
| **`SalatielBM22/OpenStrata` Carry-Over** | 2026-12-15 | Shared architecture, Farrow/ASRC, FPGA VLSI/CDC, board pinouts, WCET, IEEE 754, GUM/ABNT, BMOA | Verified `OpenStrata` bibliography, dossiers & ADRs | Parnas (1972), Cockburn (2005), Vesma & Saramäki (2007), Vesma et al. (2002), Parhi (1999), Cummings (2002/2008), Wilhelm et al. (2008), IEEE 754-2019, ABNT NBR 5891:2014, JCGM 100:2008, `arXiv:2607.27270v1` (BMOA), `wuxx/Colorlight-FPGA-Projects`, `wuxx/icesugar-pro` |
