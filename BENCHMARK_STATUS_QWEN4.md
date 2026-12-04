# Qwen4-35B-A3B M5 Pro 64 GB Experiment Tracker (`2026-12-04`)

Complete benchmark & tuning dashboard for Qwen4-35B-A3B (`iogpu.wired_limit_mb = 51200`, `oMLX v0.8.5` + `llama.cpp 1.1.1-dev` gate).

- **Final Status:** **COMPLETE** (`Resident server: stopped` | **Kernel panics:** **`0`** | **Winner:** **`qwen4` (`mlx-community/Qwen4-35B-A3B-oQ6e-mtp`)**)
- **Winning Config:** `oMLX v0.8.5`, `qwen4_ple_ssd_offload: true`, `mtp_fixed_depth: 2`, `a8_prefill_enabled: true`, `turboquant_kv_enabled: false` (BF16 KV), `ctx 204800`, `top_k=20`, `top_p=0.95`, `temp=1.0`, default `--think xhigh`
- **Final Report:** [QWEN4_35B_A3B_REPORT_2026_12.md](QWEN4_35B_A3B_REPORT_2026_12.md)

## Experiment Matrix (Tiers 1–4 + Unsloth Gate)

| # | Arm | Config | Tier | Scope | Status | Speed & Cache | Quality / Recall | Peak RSS / Wired | Wall |
|---|---|---|---|---|---|---|---|---:|---:|
| Q1a | oQ4e-mtp (`35.2 GB` RAM-PLE) | MTP adaptive + `a8=off` | Tier 1 | Baseline resident gate | **DONE** | Dec `84.8`/`112.6` t/s · 16K PF `2223` t/s (`9.2s`) · Warm `0.24s` (`99.8%`) | Tools **PASS** | `22.9` / `40.0` GB | `78s` |
| Q1b | oQ4e-mtp (`22.4 GB` SSD-PLE) | SSD-PLE + MTP adaptive + `a8=off` | Tier 1 | Measures `12.2 GB` N-gram SSD offload delta | **DONE** | Dec `94.3`/`97.5` t/s · 16K PF `2739` t/s (`7.5s`) · Warm `0.26s` (`99.8%`) | Tools **PASS** | `13.8` / `27.8` GB | `69s` |
| Q1c | oQ4e-mtp (No MTP) | MTP OFF | Tier 1 | Isolates Lightning MTP speedup | **DONE** | Dec `72.3`/`76.2` t/s · 16K PF `2778` t/s (`7.4s`) · Warm `0.25s` (`99.8%`) | Tools **PASS** | `23.0` / `38.2` GB | `89s` |
| Q1e | oQ4e-mtp + DFlash2 | DFlash2 (`RadixArk`, unsupported fallback) | Tier 1 | Compares DFlash2 vs Lightning MTP | **DONE** | Dec `72.7`/`76.0` t/s · 16K PF `2827` t/s (`7.2s`) · Warm `0.25s` (`99.8%`) | Tools **PASS** | `23.0` / `38.2` GB | `91s` |
| Q1f | oQ4e-mtp (`a8_prefill=on`) | INT8 Activation Prefill ON | Tier 1 | Measures M5 prefill speedup | **DONE** | Dec `104.7`/`109.1` t/s · 16K PF `3241` t/s (`6.3s`) · Warm `0.25s` (`99.8%`) | Tools **PASS** | `23.2` / `39.5` GB | `62s` |
| Q1g | oQ4e-mtp (`TF32=0`) | `MLX_ENABLE_TF32=0` | Tier 1 | M5 TF32 parity/speed check | **DONE** | Dec `101.7`/`108.9` t/s · 16K PF `2734` t/s (`7.5s`) · Warm `0.24s` (`99.8%`) | Tools **PASS** | `23.2` / `40.1` GB | `69s` |
| Q1.2 | oQ4e-mtp (SSD-PLE, `fixed2`, `a8`) | `xhigh` Claude Code | Tier 2 | Warm ping + 12-turn CC | **DONE** | Ping `0.53s` (1st `8.3s`) · Cache `94.9%` (`47/48`) · Dec `75.3` t/s | **12/12 OK** · max `87,574` tok | `20.8` / `30.0` GB | `394s` |
| Q1.3 | oQ4e-mtp (SSD-PLE, `fixed2`, `a8`) | `xhigh` Depth Ladder | Tier 3 | `stress-corpus` 8-file recall | **DONE** | Depth `8` | **8/8** · `file1` `3/3` | `17.1` / `37.9` GB | `279s` |
| Q1.4 | oQ4e-mtp (SSD-PLE, `fixed2`, `a8`) | `xhigh` Coding Eval | Tier 4 | 6-Task Coding (`1200s` cap) | **DONE** | T1–T5 avg `177.6s` (0 TO) | **5/5** (`T1:✓ T2:✓ T3:✓ T4:✓ T5:✓ T6_ro:✓`) | — | `887.8s` |
| Q2.1 | oQ5e-mtp (`26.5 GB` SSD-PLE) | `fixed2`, `a8` | Tier 1 | 5.89 bpw Microbench | **DONE** | Dec `78.4`/`88.9` t/s · 16K PF `2414` t/s (`8.5s`) · Warm `0.30s` (`99.8%`) | Tools **PASS** | `15.4` / `32.0` GB | `82s` |
| Q2.2 | oQ5e-mtp (`26.5 GB` SSD-PLE) | `xhigh` Claude Code | Tier 2 | Warm ping + 12-turn CC | **DONE** | Ping `0.62s` (1st `6.8s`) · Cache `91.7%` (`41/42`) · Dec `72.6` t/s | **12/12 OK** · max `91,678` tok | `23.3` / `34.0` GB | `364s` |
| Q2.3 | oQ5e-mtp (`26.5 GB` SSD-PLE) | `xhigh` Depth Ladder | Tier 3 | `stress-corpus` 8-file recall | **DONE** | Depth `8` | **8/8** · `file1` `3/3` | `18.7` / `40.8` GB | `303s` |
| Q2.4 | oQ5e-mtp (`26.5 GB` SSD-PLE) | `xhigh` Coding Eval | Tier 4 | 6-Task Coding (`1200s` cap) | **DONE** | T1–T5 avg `199.2s` (0 TO) | **5/5** (`T1:✓ T2:✓ T3:✓ T4:✓ T5:✓ T6_ro:✓`) | — | `995.9s` |
| **Q3.1** | **oQ6e-mtp (`30.8 GB` SSD-PLE) ★** | **`fixed2`, `a8` (WINNER)** | Tier 1 | 6.88 bpw Microbench | **DONE** | Dec `76.3`/`97.3` t/s · 16K PF `2789` t/s (`7.35s`) · Warm `0.27s` (`99.8%`) | Tools **PASS** | `16.5` / `35.5` GB | `75s` |
| **Q3.2** | **oQ6e-mtp (`30.8 GB` SSD-PLE) ★** | **`xhigh` Claude Code** | Tier 2 | Warm ping + 12-turn CC | **DONE** | Ping `0.53s` (1st `8.0s`) · Cache `94.5%` (`102/103`) · Dec `70.5` t/s | **11/12 OK** (`T5 420s TO`) · max `128,089` tok | `26.2` / `39.3` GB | `1182s` |
| **Q3.3** | **oQ6e-mtp (`30.8 GB` SSD-PLE) ★** | **`xhigh` Depth Ladder** | Tier 3 | `stress-corpus` 8-file recall | **DONE** | Depth `8` | **8/8** · `file1` `3/3` | `19.9` / `43.7` GB | `243s` |
| **Q3.4** | **oQ6e-mtp (`30.8 GB` SSD-PLE) ★** | **`xhigh` Coding Eval** | Tier 4 | 6-Task Coding (`1200s` cap) | **DONE** | T1–T5 avg `176.2s` (0 TO) | **5/5** (`T1:✓ T2:✓ T3:✓ T4:✓ T5:✓ T6_ro:✓`) | — | `881.0s` |
| Q4.1 | oQ8e-mtp (`39.0 GB` SSD-PLE) | `fixed2`, `a8` | Tier 1 | 8-bit Microbench | **DONE** | Dec `73.1`/`87.0` t/s · 16K PF `2465` t/s (`8.3s`) · Warm `0.28s` (`99.8%`) | Tools **PASS** | `19.7` / `43.2` GB | `83s` |
| Q4.2 | oQ8e-mtp (`39.0 GB` SSD-PLE) | `xhigh` Claude Code | Tier 2 | 8-bit Claude Code | **DONE** | Ping `0.54s` (1st `6.5s`) · Cache `92.8%` (`49/50`) · Dec `64.7` t/s | **12/12 OK** · max `89,373` tok | `25.0` / `44.2` GB | `554s` |
| Q4.3 | oQ8e-mtp (`39.0 GB` SSD-PLE) | `xhigh` Depth Ladder | Tier 3 | 8-bit Depth Ladder | **DONE** | Depth `8` | **8/8** · `file1` `3/3` | `21.1` / `43.3` GB | `69s` |
| Q4.4 | oQ8e-mtp (`39.0 GB` SSD-PLE) | `xhigh` Coding Eval | Tier 4 | 8-bit Coding Eval | **DONE** | Avg `180s`/task (0 TO) | **5/5 + T6 PASS** (`1080.3s`) | — | `1080s` |
| G1 | Unsloth `UD-Q4_K_XL` | `llama-server 1.1.1-dev` `draft-mtp:2` + `mmap/lazy` | Tier 1 | GGUF Provider Gate | **DONE** | Dec `77.6`/`81.6` t/s · 16K PF `914.2` t/s (`22.4s`) · Warm `0.27s` (`99.8%`) | Gate skipped (`PF < 1500`) | `30.5` / `28.8` GB | ~`165s` |

## MTP Depth & Speculative Decoding Sweep (`oQ4e-mtp` RAM-PLE)

| Arm | Note | `2K t0` Dec | `2K t1` Dec | Tool Call Dec | Peak Wired |
|---|---|---:|---:|---:|---:|
| `qwen4-oq4e-adapt4` | `--mtp-adaptive-max-depth 4` | `96.2` t/s | `110.4` t/s | `91.2` t/s | `37.3` GB |
| `qwen4-oq4e-adapt5` | `--mtp-adaptive-max-depth 5` | `97.8` t/s | `109.6` t/s | `91.6` t/s | `37.4` GB |
| **`qwen4-oq4e-fixed2`** | **`--mtp-fixed-depth 2` (WINNER)** | **`107.0` t/s** | **`114.2` t/s** | **`102.1` t/s** | `37.3` GB |
| `qwen4-oq4e-fixed3` | `--mtp-fixed-depth 3` | `96.8` t/s | `100.2` t/s | `89.8` t/s | `37.7` GB |
| `qwen4-oq4e-fixed4` | `--mtp-fixed-depth 4` | `82.2` t/s | `85.2` t/s | `77.0` t/s | `37.7` GB |
| `qwen4-oq4e-fixed5` | `--mtp-fixed-depth 5` | `73.0` t/s | `72.8` t/s | `70.0` t/s | `37.3` GB |

## Blind Task 6 (`task6_review/pool.py`, `--think xhigh`)

| Rank | Blind ID | Model / Arm | Accuracy | Depth | Actionability | Signal | Total (`/40`) |
|---:|---|---|---:|---:|---:|---:|---:|
| 1 | Model A | **`qwen4-oq6e-win` ★** | 8.5 | 9.0 | 8.0 | 8.5 | **34.0** |
| 2 (tie) | Model E | `qwen4-oq8e-win` | 7.5 | 8.5 | 7.5 | 8.5 | **32.0** |
| 2 (tie) | Model C | `qwen4-oq5e-win` | 7.0 | 9.0 | 8.0 | 8.0 | **32.0** |
| 4 | Model B | `qwen38-splash4` | 7.5 | 9.0 | 5.0 | 8.5 | **30.0** |
| 5 | Model D | `qwen4-oq4e-win` | 6.5 | 8.5 | 5.5 | 8.5 | **29.0** |
| 6 | Model F | `daisyrose-27b-oq4e-omlx` | 6.5 | 6.5 | 6.5 | 8.5 | **28.0** |

## Long-Context Stress Sweep (`64K -> 512K`, `45.5 GB` Guard, `0` Panics)

| Arm | `64K` | `128K` | `256K` | `384K+` |
|---|---|---|---|---|
| `oQ8e-mtp` (BF16) | `3/3` · `2,611.9 t/s` · `63.7 t/s` · `43.59 GB` | `3/3` · `2,326.0 t/s` · `46.28 GB` (*guard*) | — | — |
| **`oQ6e-mtp` (BF16) ★** | `3/3` · `2,629.3 t/s` · `66.6 t/s` · `36.35 GB` | `3/3` · `2,503.7 t/s` · `58.2 t/s` · `39.74 GB` | `3/3` · `2,115.5 t/s` · `44.6 t/s` · `45.35–46.02 GB` (*guard*) | — |
| `oQ6e-mtp` (`affine8`) | `3/3` · `2,641.5 t/s` · `68.7 t/s` · `36.29 GB` | `3/3` · `2,509.7 t/s` · `59.3 t/s` · `39.67 GB` | `3/3` · `2,111.4 t/s` · `45.5 t/s` · `44.71–46.25 GB` (*guard*) | — |
| `oQ5e-mtp` (BF16) | `3/3` · `2,706.9 t/s` · `69.2 t/s` · `32.01 GB` | `3/3` · `2,596.3 t/s` · `60.9 t/s` · `35.82 GB` | `3/3` · `2,284.2 t/s` · `48.0 t/s` · `40.85/40.20 GB` | `384K`: `3/3` · `1,949.8 t/s` · `47.66 GB` (*guard*) |
| `oQ4e-mtp` (BF16) | — | — | `3/3` · `2,499.3 t/s` · `47.8 t/s` · `39.97/38.50 GB` | `512K`: `50.97 GB` Metal cap, `0/3` (`251.2s`) |
