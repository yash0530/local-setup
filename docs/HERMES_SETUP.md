# Local Chat, Web Research & Hermes Agent Guide (`oMLX` + `Qwen4`)

Your Mac has **three ready-to-use local chat interfaces** backed by one shared `oMLX` inference server (`llm-serve start`), so coding (`claude local`), browser chat (`/admin/chat`), and personal assistant workflows (`Hermes Agent`) share the same resident weights and prefix cache.

---

## 1. Which UI Should I Open?

| Interface | How to Launch | URL / Mode | Best For |
|---|---|---|---|
| **Hermes Desktop *(Primary GUI)*** | `hermes desktop --skip-build` *(or open `Hermes.app`)* | Native macOS window | ChatGPT/Claude-class native window, streaming tool output, side-by-side preview pane, file browser, approvals, voice, shared `~/.hermes/` memory & skills |
| **Hermes Modern TUI** | `llm-serve start && hermes --tui` | Terminal full-screen UI | Fast keyboard chat (`hermes -c` resumes, `hermes sessions browse` picks history) |
| **`oMLX` Built-In Web Chat** | `llm-serve start` | `http://127.0.0.1:8089/admin/chat` | Lightweight zero-extra-process browser chat + live cache telemetry at `/admin/dashboard` |
| **Claude Code Local** | `llm-serve start && claude local` | CLI coding agent (`--think xhigh\|high\|low\|off`) | Agentic coding inside repositories |
| **Hermes Admin Dashboard** | `hermes dashboard` | `http://127.0.0.1:9119` (`--stop`, `--status`) | Lightweight admin/ops console (sessions, logs, cron, config) with a CLI-style chat box |

- **Native macOS bundle path:** `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- **Instant relaunch:** `hermes desktop --skip-build` skips rebuilds when nothing changed (`--force-build` rebuilds after `hermes update`).
- **Keep macOS permissions across rebuilds:** `hermes desktop --setup-tcc-identity` anchors macOS TCC permissions (Files/Folders, Accessibility, etc.) to a local login-keychain signing identity.

> Why not LM Studio? LM Studio `0.4.26+4` (`mlx_vlm==0.8.0`) does not support `qwen4_moe` or `trust_remote_code=true`, so it cannot load the Qwen4-35B-A3B `oQe` checkpoints.

---

## 2. How Hermes Agent (`v0.23.6`) Is Configured

Hermes (`~/.hermes/`, CLI `~/.local/bin/hermes`) runs in its own isolated Python `3.14.9` + Node environment:

- **Endpoint & Model (`~/.hermes/config.yaml`):**
  - `model.default: "qwen4"` (shared upstream API ID so `llm-serve start q6` and `llm-serve start q5` both work with zero edits to `~/.hermes/config.yaml`)
  - `model.provider: "omlx"` (`base_url: "http://127.0.0.1:8089/v1"`)
  - `model.context_length: 262144`
  - `providers.omlx.extra_body`: `temperature: 1.0`, `top_p: 0.95`, `top_k: 20`, `chat_template_kwargs.preserve_thinking: true`
  - `agent.reasoning_effort: "xhigh"` (use `--reasoning high` or `/reasoning low` for faster replies)
- **Available Quant Checkpoints (`q6` vs `q5`):**
  - **`q6` (`oQ6e-mtp`, default, `45G` disk):** #1 unconfounded M5-Bench `v2.0` coding accuracy (`63/80 = 78.8%`, `84.3 tok/s`), rock-solid up to `4 × 128K` concurrent/staggered agents and solo `256K` deep sessions.
  - **`q5` (`oQ5e-mtp`, optional, `39G` disk):** `75.0%` coding (`87.8 tok/s`) with ~`4.7 GB` extra wired RAM headroom (`43.38 GB` at `256K` vs `48.09 GB` on `q6`) — ideal when rotating `4 × 256K` or `8 × 64K` staggered long-running subagents.
  - Switching with `llm-serve start q5` or `llm-serve start q6` (`llm_q5` / `llm_q6`) automatically switches **Hermes Desktop**, **Hermes CLI**, **`/admin/chat`**, **`claude local`**, and **`qwen`**, while keeping each quant's `64GB` SSD spillover cache isolated (`~/.local/state/local-llm/omlx-cache/q5` and `.../q6`).
- **Web Research (`~/.hermes/.env`, `chmod 600`):**
  - `BRAVE_SEARCH_API_KEY` (copied from `~/.config/local-llm/brave_api_key`, outside git) + built-in keyless `ddgs` + `web_extract`.
- **Approval Safety:** Human confirmation stays on for shell execution and protected agent instruction files (`AGENTS.md`, `CLAUDE.md`, `SOUL.md`). Never pass `--yolo` when processing untrusted web pages or emails.

---

## 3. Daily Commands

```bash
llm-serve start                 # Start default q6 (oQ6e-mtp) on oMLX (:8089) + proxy (:8790)
llm-serve start q5              # Switch live to q5 (oQ5e-mtp) — zero Hermes config edits
llm-serve which                 # Show active checkpoint (q6 or q5)
hermes desktop --skip-build     # Launch native macOS Hermes Desktop GUI immediately
hermes --tui --reasoning high   # Snappy full-screen terminal UI
hermes chat -q "..." --oneshot  # Single headless research query
hermes -c                       # Resume latest conversation
hermes dashboard                # Lightweight admin console on http://127.0.0.1:9119 (--stop to quit)
llm-serve stop                  # Stop oMLX & free wired unified RAM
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
