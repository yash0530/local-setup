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
claude                                           # Pro subscription
claude open_router [ox_alpha|<model_id>]         # OpenRouter (default stealth/ox-alpha)
claude local [qwen4] [--think xhigh|high|low|off] # Qwen4-35B-A3B (oQ4e-mtp) on oMLX v0.8.5 (default local)
claude subagent                                  # Pro + the opt-in local-qwen delegation subagent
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
llm-serve start [qwen4]     # loads Qwen4-35B-A3B (oQ4e-mtp) on oMLX v0.8.5 + proxy + /admin/chat UI
llm-serve stop | status | which | logs [server|proxy]
llm-serve restart [qwen4]   # full restart (reloads weights)
llm-serve restart-proxy     # reload just the proxy, model stays resident

qwen "explain this regex"   # one-shot prompt against the resident model
qwen-cli [qwen4]            # interactive terminal chat (REPL on oMLX)

# aliases
llm_start / llm_stop / llm_status / llm_logs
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

## 5. Local LLM Setup (`Qwen4-35B-A3B` on `oMLX v0.8.5`)

Sole winning local configuration on M5 Pro 64 GB (`50.0 GiB` Metal wired cap), selected from M5-Bench `v1.0.0` (`oQ4e`/`oQ5e`/`oQ6e`/`oQ8e` across concurrency, context, and 20-task agentic coding):

| CLI Flag (`claude local ...`) | `llm-serve` alias | Model & Engine | Warm TTFT | Decode (Median / N=8) | Context Verified | M5-Bench Agentic (`xhigh`) |
|---|---|---|---:|---:|---|---|
| `(default)` or `qwen4` | `qwen4` | `mlx-community/Qwen4-35B-A3B-oQ4e-mtp` (`oMLX v0.8.5`, SSD-PLE + MTP `fixed2` + `a8_prefill`, BF16 KV, `8GB` hot cache, `N=8`) | **0.53 s** | **96.8 / 78.8 agg t/s** | **300K** `3/3` recall (`45.15 GB` wired, `0 MB` swap; `256K` comfort default) | **#1 (`10/20`, 50.0%)** + **8** purge-free subagents |

Thinking defaults to `xhigh` everywhere (`LLM_EFFORT`, `--think`); `--think off|low|high|xhigh` trades depth for latency dynamically through the proxy. Web chat UI is live whenever running at **`http://127.0.0.1:8089/admin/chat`** (`/admin/dashboard` for telemetry).

The local model is wired into **Claude Code Local**, **`oMLX /admin/chat`**, and **Hermes Agent** (`~/.hermes/config.yaml`, see [HERMES_SETUP.md](docs/HERMES_SETUP.md)). Antigravity Desktop App 2.0 (`agy`) has no native local OpenAI/oMLX provider setting (only its Python SDK, Skills, or MCP), and Kiro's MCP integration stays clean (`{}`). Full integration guide: **[LOCAL_LLM_HARNESS.md](LOCAL_LLM_HARNESS.md)**.

```bash
llm-serve start                    # load Qwen4-35B-A3B (oQ4e-mtp) + Anthropic proxy + /admin/chat
qwen "explain this regex"          # one-shot, from your shell or a Bash call
claude local                       # Claude Code running 100% on local Qwen4 (--think xhigh)
claude local --think low           # faster minimal thinking
```

`WebSearch` works on the local stack too: the proxy runs it itself (keyless DuckDuckGo by default). See [LOCAL_LLM_HARNESS.md §7](LOCAL_LLM_HARNESS.md).

### 5.1 Engine & weights (`oMLX v0.8.5`)

- **Engine:** `/Applications/oMLX.app` (`v0.8.5` via `omlx-cli serve`, `--hot-cache-max-size 8GB`, `--max-concurrent-requests 8`, `qwen4_ple_ssd_offload: true`, `mtp_fixed_depth: 2`, `a8_prefill_enabled: true`, `turboquant_kv_enabled: false` BF16 KV).
- **Weights:** `~/Models/qwen4-35b-a3b-oq4e-mtp` (`33 GiB` on disk, `22.40 GB` wired resident with read-only SSD-mmap of the 20.5B N-gram table — zero SSD write wear).
- **Safe context window:** `oQ4e-mtp` runs cleanly up to **`300K`** (`300,426` tokens, `45.15 GB` wired, `0 MB` swap) and defaults to `256K` (`262144`; `LLM_QWEN4_CTX=307200` overrides up to `300K`). See [LOCAL_LLM_HARNESS.md §4](LOCAL_LLM_HARNESS.md).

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
