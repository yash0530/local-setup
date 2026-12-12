# Local Chat, Web Research & Hermes Agent Guide (`Splash` + `Qwen4`)

Your Mac has **three ready-to-use local chat interfaces** backed by one shared **`Splash v1.7.8 + DFlash 2`** inference server (`llm-serve start`), so coding (`claude local`), browser chat (`http://127.0.0.1:8089/`), and personal assistant workflows (`Hermes Agent`) share the same resident **`oQ6e-1207`** weights and `64 GB` persistent SSD prefix cache.

---

## 1. Which UI Should I Open?

| Interface | How to Launch | URL / Mode | Best For |
|---|---|---|---|
| **Hermes Desktop *(Primary GUI)*** | `hermes desktop --skip-build` *(or open `Hermes.app`)* | Native macOS window | ChatGPT/Claude-class native window, streaming tool output, side-by-side preview pane, file browser, approvals, voice, shared `~/.hermes/` memory & skills |
| **Hermes Modern TUI** | `llm-serve start && hermes --tui` | Terminal full-screen UI | Fast keyboard chat (`hermes -c` resumes, `hermes sessions browse` picks history) |
| **`Splash` Built-In Web Chat** | `llm-serve start` | `http://127.0.0.1:8089/` | Lightweight zero-extra-process browser chat + live `/status` telemetry |
| **Claude Code Local** | `llm-serve start && claude local` | CLI coding agent (`--think xhigh\|high\|low\|off`) | Agentic coding inside repositories (native Anthropic `/v1/messages` or via `:8790` proxy) |
| **Hermes Admin Dashboard** | `hermes dashboard` | `http://127.0.0.1:9119` (`--stop`, `--status`) | Lightweight admin/ops console (sessions, logs, cron, config) with a CLI-style chat box |

- **Native macOS bundle path:** `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- **Instant relaunch:** `hermes desktop --skip-build` skips rebuilds when nothing changed (`--force-build` rebuilds after `hermes update`).
- **Keep macOS permissions across rebuilds:** `hermes desktop --setup-tcc-identity` anchors macOS TCC permissions (Files/Folders, Accessibility, etc.) to a local login-keychain signing identity.

> Why not LM Studio? LM Studio `0.4.26+4` (`mlx_vlm==0.8.0`) does not support `qwen4_moe` or `trust_remote_code=true`, so it cannot load the Qwen4-35B-A3B `oQe` checkpoints.

---

## 2. How Hermes Agent (`v0.23.6`) Is Configured

Hermes (`~/.hermes/`, CLI `~/.local/bin/hermes`) runs in its own isolated Python `3.14.9` + Node environment:

- **Endpoint & Model (`~/.hermes/config.yaml`):**
  - `model.default: "qwen4"` (advertised via Splash `--served-model-name qwen4 --announce-served-name`, so both `Splash` default and `oMLX` fallback work with zero edits to `~/.hermes/config.yaml`)
  - `model.provider: "omlx"` (`base_url: "http://127.0.0.1:8089/v1"`)
  - `model.context_length: 262144`
  - `providers.omlx.extra_body`: `temperature: 1.0`, `top_p: 0.95`, `top_k: 20`, `chat_template_kwargs.preserve_thinking: true`
  - `agent.reasoning_effort: "xhigh"` (use `--reasoning high` or `/reasoning low` for faster replies)
- **Active Engine & Checkpoint (`Splash v1.7.8` + `DFlash 2` on `oQ6e-1207`):**
  - **Model & Drafter:** `~/Models/qwen4-35b-a3b-oq6e-mtp` (`1207` MTP shards, `45 GB`) symlinked with `~/Models/qwen4-tokenizer-compat` (`23 MB`) at `~/Models/splash-oq6e-1207/`, plus `~/Models/qwen4-35b-a3b-dflash2` (`754 MB`).
  - **Benchmarked Performance:** **`76.2%` (`61/80`, `35/40` tasks, `14.51 solved tasks/hr`)**, **`129.6 tok/s`** sustained (`207 tok/s` burst), **`55–67 ms` warm TTFT**, `610K` max recall, and **100% (`0 MB` swap)** across `8 × 256K` unrelated agents (`0.36s` SSD reload) and `16 × 64K` rotating agents (`0.44s` SSD reload) using `--max-memory 40G --max-cache-disk 64G --strict-thinking --activations auto`.
  - **Fallback Engine:** `llm-serve start omlx` (`llm_omlx`) switches live to `oMLX v0.8.6rc1` on `oQ6e-1207` if needed.
- **Web Research (`~/.hermes/.env`, `chmod 600`):**
  - `BRAVE_SEARCH_API_KEY` (copied from `~/.config/local-llm/brave_api_key`, outside git) + built-in keyless `ddgs` + `web_extract`.
- **Approval Safety:** Human confirmation stays on for shell execution and protected agent instruction files (`AGENTS.md`, `CLAUDE.md`, `SOUL.md`). Never pass `--yolo` when processing untrusted web pages or emails.

---

## 3. Daily Commands

```bash
llm-serve start                 # Start Splash v1.7.8 + DFlash2 (oQ6e-1207) on :8089 + proxy :8790
llm-serve start omlx            # Switch live to oMLX v0.8.6rc1 fallback — zero Hermes config edits
llm-serve which                 # Show active profile (q6 or omlx)
hermes desktop --skip-build     # Launch native macOS Hermes Desktop GUI immediately
hermes --tui --reasoning high   # Snappy full-screen terminal UI
hermes chat -q "..." --oneshot  # Single headless research query
hermes -c                       # Resume latest conversation
hermes dashboard                # Lightweight admin console on http://127.0.0.1:9119 (--stop to quit)
llm-serve stop                  # Stop server & free wired unified RAM
```

---

## 4. Safe Email Access (**Read + Draft Only — Never Send/Delete**)

To avoid prompt-injection risk from untrusted incoming emails, expose **read + create-draft ONLY** (never expose `send` or `delete`):

1. **Gmail MCP (under `mcp_servers:` in `~/.hermes/config.yaml`):**
   Use OAuth scopes `https://www.googleapis.com/auth/gmail.readonly` and `https://www.googleapis.com/auth/gmail.compose` ONLY (omit `gmail.send` and `gmail.modify`).
2. **Apple Mail MCP (macOS native):**
   Wrap only `list_inbox`, `read_message`, and `create_draft` via AppleScript; keep `send` and `delete` unimplemented.
3. **Locked-down email session:**
   ```bash
   hermes --tui -t web,mcp_gmail
   ```
   Omitting the `terminal` toolset ensures an untrusted email body can never trigger local shell commands.
