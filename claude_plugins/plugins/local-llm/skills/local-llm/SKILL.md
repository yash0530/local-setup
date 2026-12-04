---
name: local-llm
description: "Reference for the local Qwen4-35B-A3B coding model (mlx-community/Qwen4-35B-A3B-oQ6e-mtp via oMLX v0.8.5) — how to start it and the three ways to reach it. OPT-IN ONLY: read this when the user explicitly asks about or for the local model ('ask qwen', 'use the local model', 'llm-serve', 'qwen-code'). This skill does NOT authorise routing work to local models on your own judgement — never do that."
---

# local-llm

The local coding model (`Qwen4-35B-A3B-oQ6e-mtp`) is served on Apple Silicon via `oMLX v0.8.5` (with SSD N-gram offload, fixed depth-2 MTP, and `a8_prefill`). This skill is **reference material for when the user asks
for it** — it is not a suggestion to use it.

## Routing policy (the important part)

**Never send work to the local model unless the user explicitly asked in the
current request.** This setup exists for deliberate experimentation with local
models. The user pays for a Claude subscription and expects that quality by
default; silently substituting a local model degrades their real work.

Concretely:

- A task being bulky, repetitive, or "cheap enough for a small model" is **not**
  a reason to route it locally. Do it yourself.
- Do not suggest offloading to the local model unprompted.
- The `local-qwen` subagent and the `qwen` CLI are opt-in tools, not defaults.

Explicit triggers look like: "ask qwen…", "use the local model", "run this
locally", "use local-qwen", "test this on qwen4/qwen".

## The model (default `--think xhigh`)

- **`qwen4` (sole resident model):** `mlx-community/Qwen4-35B-A3B-oQ6e-mtp` on `oMLX v0.8.5` (`qwen4_ple_ssd_offload: true`, `mtp_fixed_depth: 2`, `a8_prefill_enabled: true`, BF16 KV, `ctx 204800`, `top_k=20`, `top_p=0.95`, `temp=1.0`) — `#1` in blind concurrency evaluation (`34.0/40`), `~70.5 tok/s` mean Claude Code decode (`0.53s` warm follow-ups, `94.5%` cache hit, up to `128K` in Claude Code / `256K` verified `3/3` needle recall), `5/5` Tier 4 (`881 s`), `8/8` deep recall, `~30.8 GB` resident (`~39.3–43.6 GB` wired under normal sessions). Launch: `claude local` or `llm-serve start`.

Start it with `llm-serve start`; check with `llm-serve status`. `--think` sets reasoning effort (`off | low | high | xhigh`, default `xhigh`).

## The three ways in

**1. `qwen` CLI.** Works from every harness's shell tool. The local model has no
filesystem access, so attach context explicitly:

```bash
qwen -f src/auth.ts "summarise this module in 5 bullets"
git diff | qwen "write a conventional-commit message"
qwen --think "why would this deadlock?" -f worker.go
```

Thinking is off by default here (~10–20x cheaper); `--think` opts in (effort xhigh).

**2. `local-qwen` subagent.** Delegate via `subagent_type: "local-qwen"` when the
user asked for the local model *and* its output is bulky enough that you only
want the conclusion.

**3. `qwen-code`.** Claude Code's full toolset driven by Qwen, via the
Anthropic→OpenAI proxy. Started by the user from their shell, not by you:

```bash
qwen-code -p "fix the failing lint in src/"
claude local
```

A 3-step edit-and-test task takes ~2 minutes. Fine for background chores; not a
substitute for a frontier model on hard problems.

## When it's not answering

`llm-serve status` shows whether the server and proxy are up and which model is
resident; `llm-serve start` brings it up; `llm-serve logs` tails it. A long generation
can block other requests. Do not start the model inside a task without saying
so: loading takes tens of seconds and uses ~17 GB.
