# Developer Setup: Local Agentic & LLM Environment

An optimized, production-ready environment setup for macOS (Apple Silicon MacBook Pro M5 Pro 64GB) combining Claude Code, Google Antigravity CLI (`agy`), Kiro CLI (`kiro-cli`), and fast local coding LLMs (**Ornith-1.5-35B-A3B**, **Inkling-2-Mini**, **DaisyRose-27B** on **oMLX v0.8.1**, plus **Qwen 3.8 27B Splash** on LM Studio) with speculative decoding.

The local models are integrated into **Claude Code only**, and are strictly opt-in — a plain `claude` session has no access to them whatsoever. See [LOCAL_LLM_HARNESS.md](LOCAL_LLM_HARNESS.md) and the Nov 2026 9-arm benchmark report in **[WALKTHROUGH_2026_11.md](WALKTHROUGH_2026_11.md)**.

---

## 1. Prerequisites & Tool Installation

### 1.1 Node.js & Claude Code
Install Node.js (via Homebrew) and the official Anthropic Claude Code CLI:
```bash
brew install node
npm install -g @anthropic-ai/claude-code
```

### 1.2 Google Antigravity CLI (`agy`)
Ensure `agy` is installed to your local binaries path. If setting up a new laptop, copy the compiled binary to your local path:
```bash
mkdir -p ~/.local/bin
# Copy the agy binary to ~/.local/bin/agy and make it executable:
chmod +x ~/.local/bin/agy
```
Run `agy` once to complete authentication.

### 1.3 Kiro CLI (`kiro-cli`)
`kiro-cli` is a high-productivity CLI for delegating coding work. Copy `kiro-cli` to your local path:
```bash
# Copy the kiro-cli binary to ~/.local/bin/kiro-cli and make it executable:
chmod +x ~/.local/bin/kiro-cli
```
Run the login command interactively to authorize:
```bash
kiro-cli login
```

---

## 2. Fast Installation via `setup.sh`

`setup.sh` configures everything. It will:
- Back up your existing `~/.claude/` configuration.
- Install the custom Claude plugins: `agy` (Antigravity) and `kiro` (Kiro CLI).
- Install global Antigravity (`~/.gemini/config/`) skills and rules from `antigravity/` (e.g., `claude-code` and `long-horizon-org` skills, `sync-local-setup` rule).
- Copy `settings.json` (skips permission alerts and enables plugins) and
  `statusline-command.sh` (the status line `settings.json` points at).
- Symlink the **local LLM stack** (`llm-serve`, `llm-proxy.mjs`, `qwen`, `qwen-cli`,
  `qwen-code`, `openrouter-code`, `claude-local-subagent`) into `~/.local/bin`.
- Stage the opt-in `local-llm` plugin (the `local-qwen` subagent + skill) into
  `~/.claude/local-plugins/` — **not** active in a plain `claude` session.
- Install and activate the **Claude Auto-Resume Daemon** (`launchd`).
- Add `dotfiles/zshrc_snippet` to `~/.zshrc` between marker lines; a re-run
  replaces that block in place.

```bash
chmod +x setup.sh
./setup.sh
source ~/.zshrc
```

**Two notes for a fresh machine:**
- The status line needs `jq` (`brew install jq`). The installer warns if it's missing.
- `settings.json` enables `frontend-design` and `swift-lsp` from the built-in
  `claude-plugins-official` marketplace. Those are **not** vendored here —
  Claude Code fetches them on first run.

---

## 3. Shell Commands & Aliases

### 3.1 The `claude` dispatcher

`claude` is a shell **function** (an alias cannot take subcommands). Plain `claude`
runs `claude --dangerously-skip-permissions` on your Pro subscription.

```bash
claude                                              # Pro subscription
claude open_router [ox_alpha|<model_id>]            # OpenRouter (default stealth/ox-alpha)
claude local [q6|omlx] [--think xhigh|high|low|off] # Qwen4-35B-A3B oQ6e-1207 (Splash v1.7.8 + DFlash2 default, oMLX fallback)
claude subagent                                     # Pro + the opt-in local-qwen delegation subagent
```

`claude local` uses `oMLX v0.8.5` (`--think xhigh` default; accepts `off|low|high|xhigh`, with `med`->`high`, `max`->`xhigh`, `min`->`low`, `none`->`off`). Every branch forwards `"$@"`, so `claude -p "..."` and `claude local --resume` work.

`agy` is a plain alias: `alias agy="agy --dangerously-skip-permissions"`.

### 3.2 Sleep Prevention
```bash
alias sleep_no="sudo pmset -a disablesleep 1"  # Disable sleep
alias sleep_ok="sudo pmset -a disablesleep 0"  # Enable sleep
```

### 3.3 Auto-Resume Daemon Controls
```bash
alias claude_resume="claude-resume"
alias claude_resume_logs="claude-resume logs"
```

### 3.4 Local LLM commands
```bash
llm-serve start [q6|omlx]   # q6 = Splash v1.7.8 + DFlash2 on oQ6e-1207 (default), omlx = oMLX v0.8.6rc1 fallback
llm-serve stop | status | which | logs [server|proxy]
llm-serve restart [q6|omlx] # full restart (reloads weights)
llm-serve restart-proxy     # reload just the proxy, model stays resident

qwen "explain this regex"   # one-shot prompt against the active model
qwen-cli [q6|omlx]          # interactive terminal chat (REPL)

# aliases
llm_start / llm_q6 / llm_omlx / llm_stop / llm_status / llm_logs
claude_local / qwen_chat
```

**Local models never leak into real work:**

| Command | Model driving | Local subagent available? |
|---|---|---|
| `claude` | Pro subscription | **No — not present in the session at all** |
| `claude subagent` | Pro subscription | Yes, and only when you name it in the prompt |
| `claude local ...` | Local Qwen | n/a — the whole session is local |

The `local-llm` plugin lives in `~/.claude/local-plugins/`, which Claude Code does
**not** read; `claude subagent` loads it for one session via `--plugin-dir`.
`ANTHROPIC_BASE_URL` is never exported globally — it is scoped inside `qwen-code`.

### 3.5 OpenRouter (`claude open_router`)

Add your key to `~/.zshrc` and reload:
```bash
export OPENROUTER_API_KEY="sk-or-v1-your-key-here"
```

```bash
claude open_router ox_alpha                                  # interactive (1M context)
claude open_router ox_alpha -p "summarize the architecture"  # headless
claude open_router <model_id>                                # any OpenRouter model
claude_openrouter / claude_openrouter_ox_alpha / claude_ox_alpha   # aliases
```

`openrouter-code` scopes the OpenRouter credentials and `ANTHROPIC_BASE_URL` to its
own process, so plain `claude` stays on your Anthropic subscription.

---

## 4. Claude Auto-Resume Daemon

The auto-resume daemon runs silently in the background via `launchd` (`com.user.clauderesume`). 
- **Detection**: It reads the active sessions' transcripts (`~/.claude/projects/*/<sessionId>.jsonl`) and detects structured rate-limit errors (`error:"rate_limit"`, `apiErrorStatus:429`).
- **Resuming**: It sends `continue` to the active session's terminal window/pane (supports Terminal.app, iTerm2, and tmux) when the rate limit window resets.
- **Controls**:
  ```bash
  # Check status
  claude-resume status
  # Restart daemon
  claude-resume restart
  ```

---

## 5. Local LLM Setup (`Qwen4-35B-A3B oQ6e-1207` on `Splash v1.7.8 + DFlash 2`)

Production local configuration on M5 Pro 64 GB (`52.0 GiB` Metal wired cap, `iogpu.wired_limit_mb=53248`, `64 GB` persistent SSD prefix cache), selected across `880+` Track C coding trials and 4-bit/5-bit/6-bit/8-bit comparisons (`oMLX v0.8.5/v0.8.6rc1` vs `Splash v1.7.8 + DFlash 2`):

| CLI Flag (`claude local ...`) | `llm-serve` alias | Model & Engine | Disk / Resident | Warm TTFT / Decode | Context & SSD Spillover Verified | Track C Coding (`high`, `7200s`) |
|---|---|---|---:|---:|---|---|
| `(default)` or `q6` | `q6` (API id `qwen4`) | `Qwen4-35B-A3B-oQ6e-mtp` (`1207`, `6.859 bpw`) on **`Splash v1.7.8` + `DFlash 2`** (`--max-memory 40G`, `INT8` KV, `--activations auto`, `--strict-thinking`) | `46 GB` / `~31 GB` (`16.7 GiB` PLE on SSD) | **55–67 ms** (`64K`) / **129.6 tok/s** med (`207` peak) | **610K** `3/3` recall; **`8 × 256K`** unrelated (`0.36s` SSD reload, `0 MB` swap); **`16 × 64K`** (`0.44s`); `12`-agent hybrid (`33.9 tok/s` ea) | **#1 Throughput (`61/80 = 76.2%`, `35/40` tasks, `14.51 solved/hr`)** |
| `omlx` | `omlx` (API id `qwen4`) | Same `oQ6e-1207` weights on `oMLX v0.8.6rc1` (`mtp_fixed_depth: 2`, `BF16` KV, `8GB` hot + `64GB` SSD cache) | `45 GB` / `30.8 GB` | `0.49–0.75 s` / `99.8 tok/s` med | `256K` `3/3` recall (`47.01 GB` wired); `+17%` cold `64K` prefill (`2,958 tok/s`) | `55/80` (`68.8%`, `32/40` tasks, `10.22 solved/hr`) |

Thinking defaults to `xhigh` everywhere (`LLM_EFFORT`, `--think`); `--think off|low|high|xhigh` trades depth for latency dynamically. Web chat UI is live whenever running at **`http://127.0.0.1:8089/`** (`/status` for telemetry).

The local model is wired into **Claude Code Local**, **`Splash` Web Chat**, and **Hermes Agent** (`~/.hermes/config.yaml`, see [HERMES_SETUP.md](docs/HERMES_SETUP.md)). Antigravity Desktop App 2.0 (`agy`) has no native local OpenAI/custom-endpoint provider setting (only its Python SDK, Skills, or MCP), and Kiro's MCP integration stays clean (`{}`). Full integration guide: **[LOCAL_LLM_HARNESS.md](LOCAL_LLM_HARNESS.md)**.

```bash
llm-serve start                    # load q6 (oQ6e-1207 on Splash v1.7.8 + DFlash2) + proxy :8790
llm-serve start omlx               # optional switch to oMLX v0.8.6rc1 fallback
qwen "explain this error"          # one-shot, from your shell or a Bash call
claude local                       # Claude Code running 100% on local Qwen4 (--think xhigh)
claude local --think high          # faster reasoning effort
```

`WebSearch` works on the local stack too: the proxy runs it itself (keyless DuckDuckGo by default). See [LOCAL_LLM_HARNESS.md §7](LOCAL_LLM_HARNESS.md).

### 5.1 Engine & weights (`Splash v1.7.8` + `DFlash 2`)

- **Engine:** `/opt/homebrew/bin/splash` (`v1.7.8` via `incoai/tap/splash`), launched with `--offline --max-memory 40G --max-context 256K --max-concurrent-requests 8 --idle-release off --persistent-cache --max-cache-disk 64G --strict-thinking --activations auto`.
- **Weights (`~46 GB` total):** `~/Models/qwen4-35b-a3b-oq6e-mtp` (`45G`, `1207` MTP shards), `~/Models/qwen4-35b-a3b-dflash2` (`754M`), `~/Models/qwen4-tokenizer-compat` (`23M`), and zero-copy symlink profile `~/Models/splash-oq6e-1207`.
- **Safe context window:** Defaults to `256K` (`262144`; `LLM_CTX=524288` or `600000` works up to `610K` with `3/3` recall and `0 MB` swap). See [LOCAL_LLM_HARNESS.md §4](LOCAL_LLM_HARNESS.md).

---

## 6. Emulators (PCSX2 / NFS Most Wanted)

A tuned PCSX2 setup for **Need for Speed: Most Wanted (Black Edition)** on Apple Silicon
— a full game-ready config, a working DualSense control layout, and the reasoning behind
the performance choices. See [emulators/README.md](emulators/README.md); the live config is
[emulators/PCSX2.ini](emulators/PCSX2.ini).

Restore on a machine:
```bash
mkdir -p "$HOME/Library/Application Support/PCSX2/inis"
cp emulators/PCSX2.ini "$HOME/Library/Application Support/PCSX2/inis/PCSX2.ini"
```
The `.ini` paths are relative, so it's safe to share. Details on the Rosetta/CPU
bottleneck, the QHD rendering config, and the PCSX2 SDL-binding gotchas are in that file.
