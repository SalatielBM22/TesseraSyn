<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# `targets/desktop-plugin/` — Phase P2 Desktop Studio & Zynthian Plugin Target `[WIP]`

* **License:** `GPL-3.0-or-later` (`REUSE.toml`, `ADR-0009`).
* **Formats:** **CLAP**, **LV2** (for direct **Zynthian** appliance interoperability), and **VST3** via `nih-plug` (`ISC`) / LV2 export wrappers.
* **Role:** Thin host-plugin adapter exposing identical Layer 2 `crates/synth-core`, native synthesis engines, and `crates/synth-fx-spatial` inside DAWs (Ableton Live, REAPER, Kushview Element, Zynthian) with zero DSP duplication.
* **Real-Time & GUI Rules:**
  * Enforces strictly `no_alloc`, lock-free audio callbacks (`process`) communicating with the optional `crates/ui-hollow` GUI thread solely over `Acquire`/`Release` SPSC queues (`spec/control-packet.proto`).
  * Passes AES17-2020, ITU-R BS.1770-5 chunk-size determinism (`1..4096` frames), and `llvm-objdump` hot-loop audits (`0` spills, `0` inner-loop `vzeroupper` / NEON `fneg`, `0` scalar `libm`).
