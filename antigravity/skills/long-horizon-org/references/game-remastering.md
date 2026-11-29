# Game Remastering & Emulator Optimization Reference

Distilled from the **NFSMW: Rockport 2026** multi-milestone remaster (`v0.5` → `v2.4.5` / `v2.9`). Use this reference alongside [SKILL.md](../SKILL.md) when modding, upscaling, texture-packing, binary-patching, or tuning emulators for classic games.

## 1. Suggested TL Division

- **Engine / Binary Reverse-Engineering TL:** Disassembly, ELF/DOL/XBE symbol & pipeline mapping (`0x...` addresses verified against actual instructions), safe runtime/static patches (`.pnach` / ELF), verifying game-loop and post-processing flags.
- **Asset & Rendering Pipeline TL:** High-res texture replacement packs (lossless/BC7 DDS with real alpha-weighted mipmaps), baked lighting/AO/geometry upgrades, fast native encoders (`Rust`/`Swift`), strict art-direction fidelity.
- **Automated Playtest & Telemetry Lab TL:** Sandboxed emulator instances (`HOME` override, never touching user saves or global INI), programmatic IPC memory telemetry (e.g., PCSX2 PINE at 250 Hz), automated input driver that actually plays menus + full races, host CPU/GPU/battery sampler.
- **Visual & Gameplay Critics:** Side-by-side **1:1 24-bit RGB lossless parity sheets** captured from matched exact world coordinates/frames, plus real gameplay feel verification.

## 2. Hard Invariants for Game Projects

1. **Master ISO/ROM & User Saves Are Sacred:** Record the retail ISO SHA-256 upfront; always read it strictly read-only, build patched ISOs in `build/` copies, and keep user memory cards (`Mcd001.ps2`) + global emulator INI untouched during benchmarks.
2. **Zero-Config-Drift Check:** Print `diff -u` on installed per-game INIs before finishing; check exact replacement texture count and symlinks (`NFSMW_latest.iso`).
3. **Never Trust Menu or Empty-World FPS:** Solitary free-roam or idle grid benchmarks hide multi-car physics, AI, particle overdraw, audio mixing, and streaming stalls. Always benchmark **worst-case multi-opponent races/combat** (launch countdown + initial pack acceleration + heavy traffic).
4. **Audio/Sim Sync Check:** Measure both **display frame rate (`FPS`)** AND **simulation / VBlank speed (`100%`)** — frame-skipping or slow-motion (`75% speed / 45 FPS`) feels terrible even if `IntFPS` reports `60`.

## 3. Proven Root Causes & Pitfalls to Check First

- **Display Refresh & VSync Pacing Mismatch:**
  - *Windowed on 60.00 Hz external monitor:* Compositor (e.g., macOS `WindowServer`) already prevents tearing; enabling emulator `VsyncEnable = true` alongside a 60 Hz CPU limiter (`FramerateNTSC = 60`) can double-VSync against `CAMetalLayer.nextDrawable()` and cause `32–44 ms` stalls (`75%` speed) despite <60% CPU/GPU usage. Fix: `VsyncEnable = false` + `VsyncQueueSize = 2` for external 60 Hz Windowed.
  - *Fullscreen on 120 Hz ProMotion internal panel:* Direct presentation without `setDisplaySyncEnabled:YES` risks horizontal tear lines; enabling `VsyncEnable = true` + `VsyncQueueSize = 2` on 120 Hz eliminates tearing with locked `60 FPS` (`59.88 FPS`, `20.42 ms p99`). When an external 60 Hz display is attached, ensure the window enters Fullscreen on the 120 Hz display.
  - *Verify INI keys against the emulator binary:* Do not assume flags like `EnableThreadPinning` (no-op on macOS Darwin), `DisableMailboxPresentation` (Vulkan-only), or `SyncToHostRefreshRate` actually execute — check `strings`/`nm`/`otool` + `emulog.txt`.
- **Optical Disc Seek Stalls (`STREAML2RA` / streaming micro-freezes):**
  - Enabling `fastCDVD = true` eliminates emulated DVD seek delays during high-speed world/traffic streaming (note: keep opt-in hardware checks clean and test save/load compatibility).
- **Double-Lining / Post-Process Ghosting:**
  - Upscaled framebuffers (`6x`) re-feeding low-res blur/filter RTs create thick dark/double outlines around scenery/horizon. Zeroing the post-process flag in memory (`0x00550D28 = 0`) + `CASSharpness = 0` + `FXAA` restores crisp native edges.
- **CPU/GPU Fill-Rate vs Real Bottleneck Attribution:**
  - Never drop resolution (`6x → 4x/5x`), reduce reflection cubemap faces, or underclock `EECycleRate` on a hunch. Run an A/B test first: on Apple Silicon (e.g., M5 Pro), `4x` vs `6x` proved zero relief during a VSync stall (`57.82 FPS, gt25=227` even at `4x`).
- **Media Validation & Disk Hygiene:**
  - Validate PNGs with Pillow `verify()` + `load()` before reading them into model context. Keep intermediate benchmark sandboxes, videos, and experimental ISOs under `build/` so they are easy to prune (`~46.6 GB` reclaimable) while preserving only retail master + active playable ISO + active `.dds`/saves.
