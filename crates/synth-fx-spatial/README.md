<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `crates/synth-fx-spatial/` — Layer 2 Shared FX, Spatialization, Dynamics & Leveling Bus `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc`, SoA SIMD (`fearless_simd`).
* **Research Specification:** [`docs/dsp/fx-spatial-dynamics-leveling-research.md`](../../docs/dsp/fx-spatial-dynamics-leveling-research.md) and [`ADR-0005`](../../docs/adr/0005-multi-paradigm-synthesis-engines-and-shared-fx-spatial-bus.md).

## Planned Responsibilities

* **Partitioned Convolution (Layered Reuse):** Reuses `SM-Acoustics/rtfft-rs` / `TimeLessFFT` (`zconvolve_accumulate`) and `SM-Acoustics/rtconv-simd` (`TimeLessNupcConvolver`, Wefers practical NUPOLS `clearance(i) > 0` + 3-bin $\sin^2/\cos^2$ spectral IR crossfade) for cabinets, acoustic bodies, and room IRs.
* **Algorithmic & Hybrid Reverb:** Unilossless orthogonal **FDN** ($M \in \{4, 8, 16\}$, $U^H U = I$, decoupled $T_{60}(\omega)$ absorption, `+64 B` SoA padding, tape-like delay modulation) and multiplication-free **Filtered Velvet Noise (FVN)** for low-CPU MCU tails.
* **Spatial Rendering:** HOA Ambisonics **AllRAD + max-$r_E$** with Wigner-D rotation, plus **MagLS / Masked MagLS** binaural headphone decoding.
* **Mandatory Protection & Metering Chain:** DC blocker $\to$ Giannoulis log-domain feed-forward compressor $\to$ piecewise-polynomial ADAA soft clipper (Werner et al., DAFx-23) $\to$ **$O(1)$ zero-overshoot `4×` true-peak lookahead limiter** (`<= -1.0 dBTP` default) $\to$ **ITU-R BS.1770-5 / EBU R128** loudness meter (`f64` bilinear K-weighting for $f_s \neq 48\text{ kHz}$) + 2 LSB peak-to-peak **TPDF dither** at final PCM reduction.
