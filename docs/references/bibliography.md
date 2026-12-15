<!-- SPDX-License-Identifier: Apache-2.0 -->

# Complete Verified Bibliography (`TesseraSyn`)

References are grouped into Peer-Reviewed Primary Literature, Verified arXiv Preprints (explicitly tagged `[Preprint]`), Normative Engineering Standards & Hardware Manuals, and Verified Open-Source Ecosystem & Tooling Repositories. Foundational multirate, VLSI/CDC, WCET, and numerical metrology references are shared with `SalatielBM22/OpenStrata`.

---

## 1. Peer-Reviewed Journals & Conferences (Synthesis, Audio DSP & Systems)

### Oscillators, Virtual Analog, WDF & ADAA
1. **Välimäki, V., Pekonen, J., & Nam, J.** (2012). *Perceptually Informed Synthesis of Bandlimited Classical Waveforms Using Integrated Polynomial Interpolation*. J. Acoust. Soc. Am. (JASA), 132(3), 1661–1673. DOI: `10.1121/1.4739440`.
2. **Esqueda, F., Välimäki, V., & Bilbao, S.** (2016). *Rounding Corners with BLAMP*. IEEE/ACM Trans. Audio, Speech, Lang. Process. (TASLP), 24(12).
3. **Zavalishin, V.** (2018). *The Art of VA Filter Design* (rev. 2.1.2). Native Instruments Technical Monograph.
4. **Simper, A.** (2011–2013). *Linear Trapezoidal Integrated State Variable Filter (SVF)*. Cytomic Technical Papers.
5. **D'Angelo, S., & Välimäki, V.** (2014). *Generalized Moog Ladder Filter: Part II—Explicit Nonlinear Model through a Novel Delay-Free Loop Implementation Method*. IEEE/ACM TASLP, 22(12), 1825–1832. DOI: `10.1109/TASLP.2014.2352556`.
6. **Fettweis, A.** (1986). *Wave Digital Filters: Theory and Practice*. Proc. IEEE, 74(2), 270–327.
7. **Werner, K. J., Smith, J. O., & Abel, J. S.** (2015). *Wave Digital Filter Adaptors for Arbitrary Topologies and Multiport Linear Elements*. Proc. DAFx-15.
8. **Bernardini, A., Maffezzoni, P., & Sarti, A.** *Vector Wave Digital Filters and Their Application to Circuits With Two-Port Elements*. IEEE Trans. Circuits Syst. I (TCAS-I) *(SciSpace indexed: `scispace.com/pdf/vector-wave-digital-filters-and-their-application-to-10qyhr35ml.pdf`)*.
9. **Parker, J. D., Zavalishin, V., & Le Bivic, E.** (2016). *Reducing the Aliasing of Nonlinear Waveshaping Using Continuous-Time Convolution*. Proc. DAFx-16.
10. **Bilbao, S., Esqueda, F., Parker, J. D., & Välimäki, V.** (2017). *Antiderivative Antialiasing for Memoryless Nonlinearities*. IEEE Signal Process. Lett., 24(7) *(SciSpace indexed: `scispace.com/pdf/antiderivative-antialiasing-for-memoryless-nonlinearities-goirk718ob.pdf`)*.
11. **Holters, M.** (2019). *Antiderivative Antialiasing for Stateful Systems*. Applied Sciences, 9(22):4997.
12. **Werner, K. J., et al.** (2023). *Piecewise-Polynomial Antiderivative Antialiasing Soft Clippers*. Proc. DAFx-23.
13. **Shibata, N., & Petrogalli, F.** (2020). *SLEEF: A Portable Vectorized Library of C Standard Mathematical Functions*. IEEE Trans. Parallel Distrib. Syst. (TPDS), 31(6), 1316–1327. DOI: `10.1109/TPDS.2019.2960333`.

### Resampling, Interpolation & Multirate DSP *(Shared with `OpenStrata`)*
14. **Farrow, C. W.** (1988). *A Continuously Variable Digital Delay Element*. Proc. IEEE ISCAS, pp. 2641–2645 *(SciSpace indexed: `scispace.com/papers/a-continuously-variable-digital-delay-element-xru5hauaom`)*.
15. **Vesma, J., Saramäki, T., & Renfors, M.** (2002). *Transposed Farrow Structure for Arbitrary Decimation*. Proc. IEEE ISCAS.
16. **Vesma, J., & Saramäki, T.** (2007). *Polynomial-Based Interpolation Filters—Part I: Filter Synthesis*. Circuits, Systems, and Signal Processing (CSSP), 26(2), 115–146.
17. **Unser, M.** (1999). *Splines: A Perfect Fit for Signal and Image Processing*. IEEE Signal Process. Mag., 16(6), 22–38.
18. **Blu, T., Thévenaz, P., & Unser, M.** (2001). *MOMS: Maximal-Order Interpolation of Minimal Support*. IEEE Trans. Image Process., 10(7), 1069–1080.

### Partitioned Convolution, Reverb, Spatialization & Dynamics
19. **Wefers, F.** (2015). *Partitioned Convolution Algorithms for Real-Time Auralization*. Ph.D. Thesis, RWTH Aachen University, ISBN `978-3-8325-3943-6`.
20. **Jot, J.-M., & Chaigne, A.** (1991). *Digital Delay Networks for Designing Artificial Reverberators*. Proc. 90th AES Convention.
21. **Schlecht, S. J., & Habets, E. A. P.** (2016/2019). *On Lossless Feedback Delay Networks* & *Dense Reverberation with Delay Feedback Matrices*. IEEE/ACM TASLP.
22. **Dal Santo, G., Prawda, K., Schlecht, S. J., & Välimäki, V.** (2025). *Optimizing Tiny Colorless Feedback Delay Networks*. EURASIP J. Audio, Speech, Music Process. (JASMP).
23. **Välimäki, V., Holm-Rasmussen, B., Alary, B., & Lehtonen, H.-M.** (2017). *Late Reverberation Synthesis Using Filtered Velvet Noise*. Applied Sciences, 7(5):483 *(SciSpace indexed: `scispace.com/pdf/late-reverberation-synthesis-using-filtered-velvet-noise-3vg5jc4odn.pdf`)*.
24. **Alary, B., Politis, A., Schlecht, S. J., & Välimäki, V.** (2018/2019). *Directional Feedback Delay Network*. JAES *(SciSpace indexed: `scispace.com/papers/directional-feedback-delay-network-2836xtxucr`)*.
25. **Zavalishin, V., & Parker, J. D.** (2018). *Tape-Like Delay Modulation*. Proc. DAFx-18.
26. **Zotter, F., & Frank, M.** (2019). *Ambisonics: A Practical 3D Audio Theory for Recording, Studio Production, Sound Reinforcement, and Virtual Reality*. Springer. DOI: `10.1007/978-3-030-26207-5`.
27. **Schörkhuber, C., Zaunschirm, M., & Höldrich, R.** (2018). *Binaural Rendering of Ambisonic Signals via Magnitude Least Squares*. Proc. DAGA 2018.
28. **Engel, I., Henry, C., Amengual Garí, S. V., Robinson, P. W., & Picinali, L.** (2021). *Perceptual Implications of Different Ambisonics-Based Methods for Binaural Reverberation* (Masked MagLS). J. Acoust. Soc. Am. (JASA).
29. **Giannoulis, D., Massberg, M., & Reiss, J. D.** (2012). *Digital Dynamic Range Compressor Design—A Tutorial and Analysis*. J. Audio Eng. Soc. (JAES), 60(6), 399–408.
30. **Hämäläinen, P.** (2002). *Smoothing of the Control Signal Without Clipped Output in Digital Peak Limiters*. Proc. DAFx-02.
31. **Lipshitz, S. P., Wannamaker, R. A., & Vanderkooy, J.** (1992). *Quantization and Dither: A Theoretical Survey*. JAES, 40(5), 355–375.

### Differentiable DSP (DDSP) & Sound Matching *(Lacuna & Peer-Reviewed)*
32. **Engel, J., Hantrakul, L., Gu, C., & Roberts, A.** (2020). *DDSP: Differentiable Digital Signal Processing*. Proc. ICLR 2020 (`OpenReview: B1x1ma4tDr`).
33. **Wu, Y., Manilow, E., Deng, Y., Swavely, R., Kastner, K., Cooijmans, T., Courville, A., Huang, C.-Z. A., & Engel, J.** (2022). *MIDI-DDSP: Detailed Control of Musical Performance via Hierarchical Modeling*. Proc. ICLR 2022 (`OpenReview: UseMOjWENv`).
34. **Shan, S., Hantrakul, L., Chen, J., Avent, M., & Trevelyan, D.** (2022). *Differentiable Wavetable Synthesis*. Proc. IEEE ICASSP 2022 (`arXiv:2111.10003v4`, DOI `10.48550/arXiv.2111.10003`).
35. **Caspe, F., McPherson, A., & Sandler, M.** (2022). *DDX7: Differentiable FM Synthesis of Musical Instrument Sounds*. Proc. ISMIR 2022 (`arXiv:2208.06169`).
36. **Ramirez, M. A. M., Wang, O., Smaragdis, P., & Bryan, N. J.** (2021). *Differentiable Signal Processing With Black-Box Audio Effects*. Proc. IEEE ICASSP 2021. DOI: `10.1109/ICASSP39728.2021.9415103`.
37. **Han, H., Lostanlen, V., & Lagrange, M.** (2023). *Perceptual–Neural–Physical Sound Matching*. Proc. IEEE ICASSP 2023. DOI: `10.1109/icassp49357.2023.10095391`.
38. **Han, H., Lostanlen, V., & Lagrange, M.** (2024). *Learning to Solve Inverse Problems for Perceptual Sound Matching*. IEEE/ACM TASLP. DOI: `10.1109/taslp.2024.3393738`.

### VLSI FPGA, Systems Architecture, Real-Time WCET, Benchmarking & Numerics *(Shared with `OpenStrata`)*
39. **Parhi, K. K.** (1999). *VLSI Digital Signal Processing Systems: Design and Implementation*. Wiley.
40. **Cummings, C. E.** (2002 / 2008). *Simulation and Synthesis Techniques for Asynchronous FIFO Design* (SNUG 2002) & *Clock Domain Crossing (CDC) Design & Verification Techniques* (SNUG 2008).
41. **Hogenauer, E. B.** (1981). *An Economical Class of Digital Filters for Decimation and Interpolation*. IEEE TASSP, 29(2), 155–162. DOI: `10.1109/TASSP.1981.1163535`.
42. **Meher, P. K., Valls, J., Juang, T.-B., Sridharan, K., & Maharatna, K.** (2009). *50 Years of CORDIC: Algorithms, Architectures, and Applications*. IEEE TCAS-I, 56(9), 1893–1907. DOI: `10.1109/TCSI.2009.2025803`.
43. **Parnas, D. L.** (1972). *On the Criteria to Be Used in Decomposing Systems into Modules*. Commun. ACM, 15(12), 1053–1058. DOI: `10.1145/361598.361623`.
44. **Cockburn, A.** (2005). *Hexagonal Architecture (Ports and Adapters)*.
45. **Ousterhout, J.** (2018). *A Philosophy of Software Design*. Yaknyam Press.
46. **Evans, E.** (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley.
47. **King, A.** (2019). *Parse, Don't Validate*.
48. **Buttazzo, G. C.** (2011). *Hard Real-Time Computing Systems* (3rd ed.). Springer.
49. **Baker, T. P.** (1991). *Stack-Based Scheduling of Realtime Processes* (SRP). Real-Time Systems, 3(1), 67–99.
50. **Wilhelm, R., et al.** (2008). *The Worst-Case Execution-Time Problem—Overview of Methods and Survey of Tools*. ACM TECS, 7(3), Art. 36. DOI: `10.1145/1347375.1347389`.
51. **Kalibera, T., & Jones, R.** (2013). *Rigorous Benchmarking in Reasonable Time*. Proc. ACM SIGPLAN ISMM '13, pp. 63–74. DOI: `10.1145/2464157.2464160`.
52. **Jung, R., Dang, H.-H., Kang, J., & Dreyer, D.** (2020). *Stacked Borrows: An Aliasing Model for Rust*. POPL 2020. DOI: `10.1145/3371109`.
53. **Serebryany, K., Bruening, D., Potapenko, A., & Vyukov, D.** (2012). *AddressSanitizer: A Fast Address Sanity Checker*. USENIX ATC '12.
54. **Muller, J.-M., et al.** (2018). *Handbook of Floating-Point Arithmetic* (2nd ed.). Birkhäuser.
55. **Joldes, M., Muller, J.-M., & Popescu, V.** (2017). *Tight and Rigorous Error Bounds for Basic Building Blocks of Double-Word Arithmetic*. ACM TOMS, 44(2). DOI: `10.1145/3121432`.

---

## 2. arXiv Preprints (Explicitly Labeled `[Preprint]`)

56. **Lee, S., et al.** (2021) `[Preprint]`. *Differentiable Artificial Reverberation*. arXiv: `2105.13940v3`.
57. **Wideband Parallel-Serial FPGA Sample-Rate Conversion** (2023) `[Preprint]`. arXiv: `2312.14392v1` *(carried over from `OpenStrata`)*.
58. **Uzrad, N., et al.** (2024) `[Preprint]`. *DiffMoog: a Differentiable Modular Synthesizer for Sound Matching*. arXiv: `2401.12570v1`.
59. **DMSP Authors** (2024) `[Preprint]`. *Differentiable Modal Synthesis for Physical Modeling of Planar Strings*. arXiv: `2407.05516v1`.
60. **OC-PSB Authors** (2025) `[Preprint]`. *Polyphase Synthesis Filter Bank on FPGA (TDM CORDIC + Polyphase Synthesis)*. arXiv: `2502.00231v1`.
61. **Neural Distortion Anti-Aliasing Authors** (2025) `[Preprint]`. *Anti-Aliasing of Neural Distortion Effects via Model Fine Tuning*. arXiv: `2505.11375v1`.
62. **Synthesizer Inversion Authors** (2025) `[Preprint]`. *Audio Synthesizer Inversion in Symmetric Parameter Spaces*. arXiv: `2506.07199v1`.
63. **DiffGFDN Authors** (2025) `[Preprint]`. *Differentiable Grouped Feedback Delay Networks for Learning Spatial Room Acoustics*. arXiv: `2508.06686v1`.
64. **Differentiable FDN Spatial RIR Authors** (2025) `[Preprint]`. *Room Impulse Response Synthesis via Differentiable Feedback Delay Networks for Efficient Spatial Audio Rendering*. arXiv: `2510.00238v1` (DOI: `10.48550/arXiv.2510.00238`).
65. **Modulation Discovery Authors** (2025) `[Preprint]`. *Modulation Discovery with Differentiable Digital Signal Processing*. arXiv: `2510.06204` (DOI: `10.48550/arXiv.2510.06204`).
66. **Noisy FDN Attenuation Authors** (2025/2026) `[Preprint]`. *Learning Recursive Attenuation Filters in Feedback Delay Networks Under Noisy Conditions*. arXiv: `2512.16318`.
67. **Aliasing-Free Neural Synthesis Authors** (2025/2026) `[Preprint]`. *Aliasing-Free Neural Audio Synthesis (ADAA SnakeBeta)*. arXiv: `2512.20211v3`.
68. **DDSP-QbE++ Authors** (2026) `[Preprint]`. *DDSP-QbE++: PolyBLEP Anti-Aliasing Integration in DDSP Pipelines*. arXiv: `2604.09246v1`.
69. **Jiang, et al.** (2026) `[Preprint]`. *BMOA (`<B, M, O>`): Numerical Deviation Attribution for Floating-Point & Optimized Kernels*. arXiv: `2607.27270v1` *(carried over from `OpenStrata`)*.
70. **Smith, M., & Perera, D. G.** (2026) `[Preprint]`. *Monophonic Audio Synthesizer Using FPGAs*. arXiv: `2608.10116v1` (DOI: `10.48550/arXiv.2608.10116`).
71. **Super-Sample-Rate Fixed-Point IIR Authors** (2026) `[Preprint]`. *Error-Bounded Fixed-Point Design of Super-Sample-Rate IIR Filters*. arXiv: `2609.16488v1`.
72. **FPGA Recurrent VLSI Authors** (2026) `[Preprint]`. *VLSI Architectures for Efficient FPGA Realization of Optimized Recurrent Models*. arXiv: `2612.10835`.

---

## 3. Normative Standards & Hardware Manuals *(Shared with `OpenStrata`)*

73. **IEEE Std 754-2019** — *IEEE Standard for Floating-Point Arithmetic*.
74. **IEEE Std 1241** — *IEEE Standard for Terminology and Test Methods for Analog-to-Digital Converters* (SINAD/SFDR/ENOB).
75. **IEEE Std 1800-2023 (and 1800-2017)** — *IEEE Standard for SystemVerilog — Unified Hardware Design, Specification, and Verification Language*.
76. **AES17-2020** — *AES Standard Method for Digital Audio Engineering — Measurement of Digital Audio Equipment*.
77. **ITU-R BS.1770-5** (11/2023) — *Algorithms to Measure Audio Programme Loudness and True-Peak Audio Level*.
78. **EBU R128 / EBU Tech 3341 & 3342** — *Loudness Metering & Compliance Vectors*.
79. **ITU-R BS.1534-3** — *Method for the Subjective Assessment of Intermediate Quality Level of Audio Systems (MUSHRA)*.
80. **ABNT NBR 5891:2014** — *Regras de Arredondamento na Numeração Decimal*.
81. **JCGM 100:2008 (GUM)** — *Evaluation of Measurement Data — Guide to the Expression of Uncertainty in Measurement*.
82. **Accellera SystemRDL 2.0** (2018) & **ARM AMBA AXI4-Stream (`IHI 0051B`)**.
83. **Vendor Silicon Manuals:** AMD/Xilinx `DS180`, `DS181`, `UG479` (`DSP48E1`), `UG473`, `UG472`, `UG471`, `UG903`, `UG906`; Espressif *ESP32-P4 TRM* (2024); Lattice `FPGA-DS-02012`, `FPGA-TN-02205`, `FPGA-TN-02032`; Gowin `DS1103`, `UG287`, `UG289`; Analog Devices *SHARC+ Programming Reference*; TI `PCM5102A` & `PCM1808` Datasheets; `wuxx/Colorlight-FPGA-Projects` (`colorlight_i9plus_v6.1.md`) & `wuxx/icesugar-pro`.

---

## 4. Verified Open-Source Gateware, Tooling & Audio Ecosystem Repositories

84. **Amaranth HDL** (`amaranth-lang/amaranth`, `BSD-2-Clause`) — Python hardware description language (`amaranth.lib.wiring`, Yosys RTLIL & Verilog emitter): `https://amaranth-lang.org/`.
85. **`musicastudio/VOP3`** (`BSD-3-Clause`) — Yamaha `YSS236` (`VOP3`) DSP interpreter/JIT, ISA, microcode, pinout, and AN1x/PLG150-AN/FS1R/EX5 documentation (`ADR-0010`).
86. **`musicastudio/FSVR`** (`GPL-3.0`) & **`musicastudio/Hollow`** (`GPL-3.0`) — Yamaha FS1R software reconstruction and portable data-driven GUI framework.
87. **`dsp56300/gearmulator`** (`GPL-3.0-only`), **`zynthian/*`** (`GPL-3.0-or-later`/`LGPL-3.0`), **`mamedev/mame`** (`GPL-2.0-or-later`), **`jotego/jt12`/`jt51`/`jtopl`** (`GPL-3.0`), and **`ijor/fx68k`** (`LGPL-2.1`) — Cataloged in [`reusable-ecosystem.md`](reusable-ecosystem.md).
