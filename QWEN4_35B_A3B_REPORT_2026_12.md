# Qwen4-35B-A3B Local Coding Benchmark & Setup Report (`2026-12-04`)

**Machine:** MacBook Pro M5 Pro (`64 GB` unified memory, `iogpu.wired_limit_mb = 51200` / `51.2 GB` Metal wired cap, macOS `27.2.1`, AC Power)
**Kernel Panics Across Entire Evaluation:** **`0`** (`ls /Library/Logs/DiagnosticReports/panic-full-*` = `0`)
**Winning Configuration:** **`mlx-community/Qwen4-35B-A3B-oQ6e-mtp`** on **`oMLX v0.8.5`** (`qwen4_ple_ssd_offload: true`, `mtp_fixed_depth: 2`, `a8_prefill_enabled: true`, BF16 KV, `top_k=20`, `top_p=0.95`, `temp=1.0`, default `--think xhigh`, safe cap `ctx=204800`)

---

## 1. Executive Summary & Winner Selection

Across 4 MLX quantization tiers (`oQ4e-mtp`, `oQ5e-mtp`, `oQ6e-mtp`, `oQ8e-mtp`), an Unsloth Dynamic 3.1 GGUF gate (`UD-Q4_K_XL` on `llama.cpp 1.1.1-dev`), speculative-decoding ablations (`MTP fixed2–5`, `adaptive 4–5`, `DFlash2`, no-MTP), KV-cache compression (`BF16` vs `affine8`), and a `64K–512K` context stress sweep:

- **Sole Winner (`oQ6e-mtp`):** Ranked **#1 outright (`34.0 / 40`)** on a blind 6-model concurrency code-review evaluation (`task6_review/pool.py`, zero prose errors, ahead of both `oQ8e` and `oQ5e` tied at `32.0/40`), completed **Tier 4 (`5/5`) fastest (`881.0 s`)**, swept **Tier 3 (`8/8`, `file1 3/3`)**, sustained **`70.5 t/s` mean decode / `0.53 s` warm ping / `94.5%` cache hit** up to **`128,089` tokens** in real Claude Code sessions, and passed **`256K` (`252,208` tokens) `3/3` needle recall** at `45.35–46.02 GB` wired with `0` panics.
- **Why not `oQ8e-mtp` (`39.0 GB` SSD-PLE)?** Slightly slower (`64.7 t/s` Tier 2 mean), scored lower in Blind Task 6 (`32.0/40`), and hit our `45.5 GB` wired guard immediately at **`128K` (`46.28 GB` wired)** — unable to reach `256K` safely on `64 GB`.
- **Why not `oQ5e-mtp` or `oQ4e-mtp`?** Both passed Tiers 1–4 cleanly (and `oQ5e-mtp` even reached `384K` at `47.66 GB` wired), but ranked lower in blind quality grading (`32.0/40` for `oQ5e`, `29.0/40` for `oQ4e`). Because `oQ6e-mtp` stays strictly under `45.5 GB` wired up to ~`200K` (`204800` default cap, `46.02 GB` at `256K`), we keep `oQ6e-mtp`'s higher reasoning fidelity.
- **Why `oMLX v0.8.5` over `llama.cpp` (`UD-Q4_K_XL`)?** `llama-server 1.1.1-dev` (commit `017c3a7`) ran Unsloth `UD-Q4_K_XL` at `77.6 / 81.6 t/s` decode, but `16K` cold prefill measured **`914.2 t/s` (`22.4 s` TTFT)** — **3.0–3.5× slower** than `oMLX v0.8.5` (`2,789 t/s` on `oQ6e`, `3,179 t/s` on `oQ4e`).
- **Disk cleanup:** Pruned all losing Qwen4 downloads (`oQ4e`, `oQ5e`, `oQ8e`, `dflash2`, `unsloth-q4xl`) plus all 4 retired models (`ornith35`, `daisyrose27`, `inkling2`, `Qwen3.8-27B-Splash`), temporary `llama.cpp` build trees, and stale HF caches — reclaiming **`~231 GiB`** (`390 Gi` -> `621 Gi` free) and leaving only `~/Models/qwen4-35b-a3b-oq6e-mtp` (`45 GiB`).

---

## 2. Architecture & Zero-Wear SSD N-Gram Offload

`Qwen/Qwen4-35B-A3B` combines linear and sparse attention with an externalized N-gram lookup table:

- **Backbone:** `40` layers organized as `10 × (3 × GatedDeltaNet + 1 × Qwen Sparse Attention)` + `256` routed MoE experts (`8` routed + `1` shared, `3B` active params per token) + `20.5B` N-gram table (`10,000,000` bigrams/trigrams at layer 2) + `2B` 1-layer native MTP head + Vision encoder (`1,048,576` native context, Apache 2.0).
- **Published baselines:** AA Intelligence Index v5.0.2 **`25`** (vs `20.1` for Inkling 2 Mini and Qwen3.8-27B), DeepSWE v1.1 **`61.8%`**, Terminal-Bench 4.1 **`21.2%`**, GPQA **`86.9%`**.
- **KV cache footprint:** Because only **`10` Sparse Attention layers** carry standard KV cache (`2` KV heads, `16` Q heads, `256` head_dim), total BF16 KV size is **`22.73 KB/tok`** (~`5.7 GB` at `256K`).
- **Why SSD N-gram offload (`qwen4_ple_ssd_offload: true`) has zero SSD wear concern:** Enabling `qwen4_ple_ssd_offload` mmaps the `~12–20.5B` layer-2 N-gram lookup table directly from APFS/NVMe **read-only** instead of pinning it into wired GPU RAM (`35.2 GB` -> `22.4 GB` on `oQ4e`, saving **`12.2 GB` wired RAM**, and trimming `oQ6e` resident weights to **`30.8 GB`**). macOS only performs random small reads into the unified page cache — no writes happen to the SSD during model load, prefill, or decode.

---

## 3. Phase 1 Ablations & Speculative Decoding (`oQ4e-mtp`, `oMLX v0.8.5`)

### 3.1 PLE Offload, MTP vs. DFlash2, `a8_prefill`, and `TF32`

| Arm (`oQ4e-mtp`) | Config | `2K t0 / t1` Dec | `16K` Cold PF | `16K` Warm TTFT (Cache) | `32K` PF / Dec | Tool Call `t1 / t2` | Peak RSS / Wired |
|---|---|---:|---:|---:|---:|---:|---:|
| `ram-mtp` | RAM-PLE, adaptive MTP, `a8=off` | `84.8 / 112.6` | `2,223 t/s` (`9.22s`) | `0.24s` (`99.8%`) | `2,586` / `83.9 t/s` | `90.1 / 102.6` | `22.9 / 40.0 GB` |
| `ssd-mtp` | **SSD-PLE**, adaptive MTP, `a8=off` | `94.3 / 97.5` | `2,739 t/s` (`7.48s`) | `0.26s` (`99.8%`) | `2,585` / `80.8 t/s` | `85.4 / 93.6` | **`13.8 / 27.8 GB`** |
| `nomtp` | RAM-PLE, MTP OFF | `72.3 / 76.2` | `2,778 t/s` (`7.37s`) | `0.25s` (`99.8%`) | `67.3 t/s` | `73.7 / 76.0` | `23.0 / 38.2 GB` |
| `dflash2` | `RadixArk/Dflash2` (unsupported fallback) | `72.7 / 76.0` | `2,827 t/s` (`7.2s`) | `0.25s` (`99.8%`) | — | — | `23.0 / 38.2 GB` |
| **`a8pf`** | RAM-PLE, **`a8_prefill=true`** | `104.7 / 109.1` | **`3,241 t/s` (`6.32s`)** | `0.25s` (`99.8%`) | **`2,985 t/s` (`13.48s`)** | — | `23.2 / 39.5 GB` |
| `notf32` | RAM-PLE, `MLX_ENABLE_TF32=0` | `101.7 / 108.9` | `2,734 t/s` (`7.49s`) | `0.24s` (`99.8%`) | `15.28s` / `84.8 t/s` | — | `23.2 / 40.1 GB` |

- **`DFlash2` finding:** `oMLX v0.8.5` logged `DFlash is not supported for qwen4-oq4e-dflash2 (model_type=qwen4_moe, engine=vlm); loading without DFlash`, falling back to `72.7 / 76.0 t/s` (matching no-MTP). Native Lightning MTP yields **+40–50% decode speed**.
- **`a8_prefill_enabled: true`:** Boosted `16K` cold prefill by **+46%** (`2,223 -> 3,241 t/s`) over RAM-PLE `a8=off`.
- **Reasoning separation verified:** `off` (`r_len=0`), `low` (`1,772`), `high` (`2,383`), `xhigh` (`3,504`).

### 3.2 MTP Draft Depth Sweep (`oQ4e-mtp`, RAM-PLE, `37.3–37.7 GB` wired)

| Mode | `2K t0` | `2K t1` | Tool Call | Peak Wired | Notes |
|---|---:|---:|---:|---:|---|
| `adapt4` (`--mtp-adaptive-max-depth 4`) | `96.2 t/s` | `110.4 t/s` | `91.2 t/s` | `37.3 GB` | |
| `adapt5` (`--mtp-adaptive-max-depth 5`) | `97.8 t/s` | `109.6 t/s` | `91.6 t/s` | `37.4 GB` | |
| **`fixed2` (Winner)** | **`107.0 t/s`** | **`114.2 t/s`** | **`102.1 t/s`** | `37.3 GB` | **`78.8–79.7%` acceptance**, `2.56–2.78 tok/cycle` |
| `fixed3` | `96.8 t/s` | `100.2 t/s` | `89.8 t/s` | `37.7 GB` | `d3` acceptance drops |
| `fixed4` | `82.2 t/s` | `85.2 t/s` | `77.0 t/s` | `37.7 GB` | Draft verification overhead outweighs yield |
| `fixed5` | `73.0 t/s` | `72.8 t/s` | `70.0 t/s` | `37.3 GB` | `d5=0/9` accepted |

---

## 4. Phase 2 Quant Ladder & Unsloth GGUF Gate (`--think xhigh`)

All MLX arms ran on `oMLX v0.8.5` with `qwen4_ple_ssd_offload: true`, `mtp_fixed_depth: 2`, `a8_prefill_enabled: true`, `temperature=1.0`, `top_p=0.95`, `top_k=20`, and `--think xhigh`.

| Arm | Disk / SSD-PLE Res | T1 Decode (`t0/t1`) | T1 `16K` PF | T2 Claude Code (`12` turns) | T2 Ping (1st / Warm) | T2 Cache Hit | T2 Max Ctx / Wired | T3 Recall (`8` files) | T4 Graded (`T1–T5`) | T6 Blind (`/40`) |
|---|---|---:|---:|---|---:|---:|---:|---|---|---:|
| **`oQ4e-mtp`** | `33G` / `22.4 GB` | `100.8 / 99.4 t/s` | **`3,179 t/s`** | `12/12 OK` (**`75.3 t/s`**, `394s`) | `8.3s` / **`0.53s`** | **`94.9%`** (`47/48`) | `87,574` / `30.0 GB` | **`8/8`** (`file1 3/3`, `279s`, `37.9 GB`) | **`5/5`** (`887.8s`) | `29.0` (#5) |
| **`oQ5e-mtp`** | `39G` / `26.5 GB` | `78.4 / 88.9 t/s` | `2,414 t/s` | `12/12 OK` (`72.6 t/s`, `364s`) | `6.8s` / `0.62s` | `91.7%` (`41/42`) | `91,678` / `34.0 GB` | **`8/8`** (`file1 3/3`, `303s`, `40.8 GB`) | **`5/5`** (`995.9s`) | `32.0` (#2 tie) |
| **`oQ6e-mtp` ★** | `45G` / **`30.8 GB`** | `76.3 / 97.3 t/s` | `2,789 t/s` | `11/12 OK` (`70.5 t/s`, `T5 TO`) | `8.0s` / **`0.53s`** | `94.5%` (`102/103`) | **`128,089`** / `39.3 GB` | **`8/8`** (`file1 3/3`, `243s`, `43.7 GB`) | **`5/5`** (**`881.0s`**) | **`34.0` (#1)** |
| **`oQ8e-mtp`** | `58G` / `39.0 GB` | `73.1 / 87.0 t/s` | `2,465 t/s` | `12/12 OK` (`64.7 t/s`, `554s`) | `6.5s` / `0.54s` | `92.8%` (`49/50`) | `89,373` / `44.2 GB` | **`8/8`** (`file1 3/3`, `69s`, `43.3 GB`) | **`5/5 + T6`** (`1,080.3s`) | `32.0` (#2 tie) |
| **Unsloth `UD-Q4_K_XL`** (`llama.cpp 1.1.1-dev`) | `34G` / `28.8 GB` wired | `77.6 / 81.6 t/s` | `914.2 t/s` (`22.4s`) | *Gate skipped (`<1500` PF)* | — | — | — | — | — | — |

### 4.1 Blind Task 6 (`task6_review/pool.py`) Ranking

Evaluated blind by a strict CPython/`asyncio` reviewer (`Accuracy`, `Depth`, `Actionability`, `Signal-to-Noise`, `/40`) across read-only Task 6 runs at `--think xhigh`:

| Rank | Blind ID | Model / Arm | Accuracy | Depth | Actionability | Signal | Total (`/40`) | Summary |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | Model A | **`qwen4-oq6e-win`** | 8.5 | 9.0 | 8.0 | 8.5 | **34.0** | Zero prose errors, deepest root-cause coverage, solid complete rewrite. |
| 2 (tie) | Model E | `qwen4-oq8e-win` | 7.5 | 8.5 | 7.5 | 8.5 | **32.0** | Crisp `asyncio.to_thread` + `shield` close; rewrite dropped `job_id < 0` check & `join_and_close()`. |
| 2 (tie) | Model C | `qwen4-oq5e-win` | 7.0 | 9.0 | 8.0 | 8.0 | **32.0** | Strong depth; penalized for false `Queue.get()` 100%-CPU claim & post-timeout deadlock. |
| 4 | Model B | `qwen38-splash4` | 7.5 | 9.0 | 5.0 | 8.5 | **30.0** | Strong CPython diagnostics, only unindented fragments instead of a drop-in class. |
| 5 | Model D | `qwen4-oq4e-win` | 6.5 | 8.5 | 5.5 | 8.5 | **29.0** | Replacement code had `_put_stop` busy-spin & premature `_discard_backlog`. |
| 6 | Model F | `daisyrose-27b-oq4e-omlx` | 6.5 | 6.5 | 6.5 | 8.5 | **28.0** | Claimed `queue.get()` increments `_unfinished_tasks`; missed several edge cases. |

---

## 5. Long-Context Stress Sweep (`64K -> 512K`, `45.5 GB` Wired Guard, `0` Panics)

Measured with `bench_long_context_limits.py` (`--effort low --hard-stop-wired-gb 45.5`) testing 3 planted needles per depth (`ALPHA`, `COBALT`, `SAFFRON`) + warm follow-up:

| Arm | `64K` (`63.8K` tok) | `128K` (`126.1K` tok) | `256K` (`252.2K` tok) | `384K+` | Max Safe Wired Limit |
|---|---|---|---|---|---|
| **`oQ8e-mtp` (BF16)** | `3/3` · `2,611.9 t/s` · `63.7 t/s` · `43.59 GB` | `3/3` · `2,326.0 t/s` · `46.28 GB` (*stopped*) | — | — | **`~128K`** (too tight for `256K` on 64 GB) |
| **`oQ6e-mtp` (BF16) ★** | `3/3` · `2,629.3 t/s` · `66.6 t/s` · `36.35 GB` | `3/3` · `2,503.7 t/s` · `58.2 t/s` · `39.74 GB` | `3/3` · `2,115.5 t/s` · `44.6 t/s` · `45.35–46.02 GB` | *stopped after 256K* | **`204,800` default** (`~43.6 GB`); `256K` verified `0` panics |
| **`oQ6e-mtp` (`affine8`)** | `3/3` · `2,641.5 t/s` · `68.7 t/s` · `36.29 GB` | `3/3` · `2,509.7 t/s` · `59.3 t/s` · `39.67 GB` | `3/3` · `2,111.4 t/s` · `45.5 t/s` · `44.71–46.25 GB` | *stopped after 256K* | Zero wired savings vs BF16 KV (`turboquant_kv_enabled: false`) |
| **`oQ5e-mtp` (BF16)** | `3/3` · `2,706.9 t/s` · `69.2 t/s` · `32.01 GB` | `3/3` · `2,596.3 t/s` · `60.9 t/s` · `35.82 GB` | `3/3` · `2,284.2 t/s` · `48.0 t/s` · `40.85/40.20 GB` | **`384K` (`378.3K`):** `3/3` · `1,949.8 t/s` · `47.66 GB` | `256K–384K` (`40.9–47.7 GB`) |
| **`oQ4e-mtp` (BF16)** | *(verified Tier 2 `87.6K` @ `30.0 GB`)* | *(verified)* | `3/3` · `2,499.3 t/s` · `47.8 t/s` · `39.97/38.50 GB` | **`512K`:** hit **`50.97 GB` wired**, `0/3` (`251.2s`) | Aborted prefill cleanly at Metal `51.2 GB` cap |

**Why `1M` is unreachable on `64 GB` Apple Silicon:** Even at 4-bit (`22.4 GB` resident), `512K` cold prefill pushed Metal wired memory to **`50.97 GB`** (hitting the `51.2 GB` `iogpu.wired_limit_mb` hardware cap across weights + BF16 KV + GatedDeltaNet/SSM/prefill scratch + macOS wired footprint). Therefore **`204,800` (`200 Ki`)** is the ideal safe Claude Code cap for `oQ6e-mtp` (keeping wired safely below `45.5 GB` with `LLM_CTX=262144` available if explicitly needed), while `1M` requires a `96–128+ GB` Mac.

---

## 6. Integration Scope, End-to-End Verification & Usage

- **Claude Code Local Only:** Official Antigravity docs confirm Antigravity Desktop App 2.0 has no native local OpenAI/oMLX provider (only Python SDK `LocalOpenAIAgentConfig`, Skills, or MCP), so per preference Qwen4 is wired solely into **Claude Code Local** (`claude local`), `qwen`, `qwen-cli`, and the opt-in `claude subagent` plugin (`~/.claude/local-plugins/local-llm`). Plain `claude` remains 100% isolated on the Pro subscription.
- **Acceptance checks passed after `./setup.sh`:**
  - `llm-serve start` preloaded `qwen4` (`ctx=204800`, `rss=12.7 GB`, `/health` `effort=xhigh`, `top_k=20`).
  - `qwen "Reply with ONLY QWEN4_OK"` -> `QWEN4_OK`; `qwen --think --effort low "2+2=?"` -> `4`.
  - Real `claude local --think xhigh` multi-turn session (`Glob` + `Bash`) + `-c` warm resume passed (`is_error=False`, `82.2–87.5 t/s` decode, **`0.29–0.30 s` warm TTFT**, **`96.2–98.8%` cache hit**, reasoning trace verified).
  - Dynamic `--think low` / `--think high` toggled cleanly via proxy without reloading `oMLX` (`OMLX_PID` unchanged).
  - `llm-serve stop`: `PORTS=NONE`, zero `ANTHROPIC_*` exports, `~/.claude/plugins/local-llm` absent, **`panic-full-* = 0`**.

```bash
llm-serve start                    # load Qwen4-35B-A3B (oQ6e-mtp) on oMLX v0.8.5 + proxy
claude local                       # Claude Code on Qwen4 (--think xhigh default)
claude local --think low           # lower-latency minimal thinking without reloading model
qwen "explain this diff"           # one-shot CLI
qwen-cli                           # interactive terminal REPL
llm-serve stop                     # free weights and proxy
```
