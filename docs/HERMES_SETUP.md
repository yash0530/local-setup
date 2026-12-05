# Local Chat, Deep Research & Hermes Agent Setup (`oMLX` + `Qwen4-35B-A3B oQ4e-mtp`)

Empirically tuned from [M5-Bench `v1.0.0`](https://github.com/yash0530/M5-Bench) on Apple M5 Pro (`64 GB` UMA, `50.0 GiB` Metal cap):
- **Default local quant:** `qwen4-35b-a3b-oq4e-mtp` (`10/20` Pass@1, `96.8 tok/s` median decode, `300K` max healthy context, `8` purge-free concurrent subagents at `--hot-cache-max-size 8GB`, `0 MB` swap, `0` kernel panics).
- **Safe context default:** `262144` (`256K` high-throughput default; `LLM_QWEN4_CTX=307200` pushes up to `300K`).

---

## 1. Option A — Built-In `oMLX` Web Chat UI (Zero Extra Apps)

When `llm-serve start` is running (`omlx-cli serve` without `--headless`):

```bash
llm-serve start
open http://127.0.0.1:8089/admin/chat
```

- **Web Chat:** `http://127.0.0.1:8089/admin/chat` (Markdown + KaTeX rendering, MCP `/v1/mcp/*`, DuckDuckGo/Brave `/v1/web/*` search).
- **Telemetry Dashboard:** `http://127.0.0.1:8089/admin/dashboard` (hot/SSD cache hit rates, active wired footprint, memory pressure).

> Why not LM Studio? LM Studio `0.4.26+4` (`mlx_vlm==0.8.0`) does not support `qwen4_moe` or `trust_remote_code=true`, so it cannot load the Qwen4-35B-A3B `oQe` checkpoints.

---

## 2. Option B — Hermes Agent (`v0.23.6` Local Personal Assistant)

Hermes Agent (`~/.hermes/`, binary `~/.local/bin/hermes`) is pre-configured to talk directly to `oMLX`:

- **Endpoint & Model (`~/.hermes/config.yaml`):**
  - `model.default: "qwen4"`
  - `model.provider: "omlx"` (`base_url: "http://127.0.0.1:8089/v1"`)
  - `model.context_length: 262144`
  - `providers.omlx.extra_body`: `temperature: 1.0`, `top_p: 0.95`, `top_k: 20`, `chat_template_kwargs.preserve_thinking: true`
  - `agent.reasoning_effort: "xhigh"` (override with `--reasoning high` or `/reasoning low` per session)

### Daily Usage

```bash
llm-serve start          # starts oMLX on :8089 (+ /admin/chat) & Anthropic proxy on :8790
hermes                   # interactive local TUI with web research, tools & session memory
hermes chat --oneshot -q "Research latest Apple MLX paged KV changes and summarize"
# Or web dashboard / gateway:
hermes gateway run
```

Stop the local stack when done to free RAM (`~24–38 GB` wired when active):

```bash
llm-serve stop
```

---

## 3. Enabling Web Research & Read/Draft-Only Email Access Safely

### Web Research
Hermes includes built-in `web_search` (`ddgs` keyless fallback + `BRAVE_SEARCH_API_KEY`) and `web_extract` (`web` toolset). `~/.hermes/.env` holds local search API tokens outside git (`chmod 600 ~/.hermes/.env`). **Never commit API keys or `.env` files.**

### Safe Email Integration (**Read & Draft Only — No Send/Delete**)
Because local models can suffer prompt injection from untrusted incoming emails, expose **read + create-draft ONLY** (never auto-send or delete):

1. **Option 1 — Apple Mail (macOS native, read + draft only):**
   Add an Apple Mail MCP server in `~/.hermes/config.yaml` under `mcp_servers:` (or a tiny local stdio MCP wrapper using `osascript` that exposes *only* `search_inbox`, `read_message`, and `create_draft` — omitting `send` / `delete` entirely). Keep terminal approval prompts enabled (`--yolo` off) whenever Hermes asks to run scripts or external writes.
2. **Option 2 — Gmail API (OAuth `gmail.readonly` + `gmail.compose` only):**
   Connect a stdio Gmail MCP server under `mcp_servers:` in `~/.hermes/config.yaml` scoped strictly to:
   - `https://www.googleapis.com/auth/gmail.readonly`
   - `https://www.googleapis.com/auth/gmail.compose` (drafts only; omit `gmail.send` and `gmail.modify`/delete)
   And restrict Hermes toolset in `config.yaml` or `--toolsets` when triaging untrusted mail (`hermes chat -t web,gmail_mcp` with human approval enabled).
