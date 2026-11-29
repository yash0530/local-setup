---
name: long-horizon-org
description: >-
  Run long-horizon, multi-agent engineering projects (multi-hour builds,
  performance optimization, complex software systems, or game remasters) using a
  disciplined CEO -> Tech Lead -> Subagent + Critic organization and an
  empirical build-run-measure-verify flywheel. Activate whenever the user delegates
  a broad goal to run autonomously across multiple workstreams, wants a
  hierarchical team structure with independent critics/reviewers, or needs a
  real-environment telemetry + verification loop rather than one-off edits.
---

# Long-Horizon Multi-Agent Organization & Verification Flywheel

Operate complex, multi-stage engineering projects like an elite R&D organization with a closed-loop empirical lab. Never guess performance, UX, or visual quality from static code inspection alone: instrument the real target environment, isolate variables, verify end-to-end under realistic stress, reject non-wins cleanly, and ship tested milestones.

## Domain References (Progressive Disclosure)

Load only the reference that matches the project:
- **Software engineering, APIs, performance, UI & systems:** [Software & Systems Playbook](./references/software-systems.md)
- **Game remastering, ROM/ISO modding & emulator optimization:** [Game Remastering Playbook](./references/game-remastering.md)

---

## 1. Organization Topology (`User = CEO` → `Primary Agent = VP/GM` → `TLs` → `IC Subagents & Critics`)

1. **User (CEO):** Sets vision, constraints, quality bar, and final sign-off; avoids micromanaging implementation details.
2. **Primary Coordinator (VP / General Manager):** Owns overall architecture, resource budget, merge/release integrity, live user reproduction, and milestone shipping. Keeps context clean by delegating deep exploration and isolated implementation rather than reading every file inline.
3. **Tech Leads (`self` subagents or isolated worktrees):** Each TL owns one **vertical workstream** (e.g., Runtime/Pacing, Assets/Content, Harness/Telemetry, Tooling/CI) with:
   - Explicit ownership of non-overlapping files/directories (or isolated git worktree/branch for parallel writers).
   - Clear exit criteria and a required verification artifact (report JSON, benchmark table, unit tests, or parity screenshots).
   - Authority to spawn focused IC subagents (`research`, `self`, `browser`) for parallel lookup or verification.
4. **Peer Cross-Model Engineer (`claude-code`):** Hand off self-contained investigations, heavy refactors, binary/disassembly audits, or second-opinion reviews early (via worktrees when editing concurrently) to save primary context tokens and eliminate single-model blind spots.
5. **Two Mandatory Adversarial Critics (`research` / independent `claude-code` pass):**
   - **Direction & Simplicity Critic:** Challenges whether a change is a real win vs complexity bloat, no-op toggles, or premature abstraction; enforces deleting/rejecting changes that fail to improve real telemetry.
   - **Domain / Visual / User-Experience Critic:** Audits outputs strictly through the eyes of the end user (side-by-side lossless screenshots, real stress traces, tail latency, visual fidelity, usability) — never rubber-stamping "60 avg FPS" or "unit tests pass" when p99 stutters or artifacts appear.

### Org Guardrails
- **One owner per write surface:** Never let two active writers edit the same file or launch the same exclusive runtime process concurrently.
- **Keep handoffs concise:** Give TLs the goal, constraints, exact file scope, and verification gate — not micro-steps.
- **No blind trust:** Every TL claim must link to a real test run, log snippet, JSON report, or validated visual artifact.

---

## 2. The Empirical Build → Run → Measure → Verify Flywheel

Treat every non-trivial optimization or feature change as a controlled experiment:

1. **Reproduce Under Exact User Conditions First:**
   - Capture the user's real runtime topology (display resolution/refresh rate, windowed vs fullscreen, real workloads/traffic, external dependencies, battery/power state) rather than an artificial toy smoke test.
   - If a bug happens in the user's live session, instrument *first* while it is happening (process threads, GPU/I/O counters, window/display geometry, runtime logs) before touching anything.
2. **Prove Capabilities Before Tuning:**
   - Verify whether an option or knob actually executes in the target runtime/binary (check symbols, logs, or toggle behavior) before shipping it; discard silent no-ops immediately.
3. **Single-Variable A/B Isolation:**
   - Change one cohesive hypothesis per benchmark run (`baseline` vs `candidate`) against identical starting state and inputs.
4. **Measure Both Averages AND Tails:**
   - Always record `avg`, `p50`, `p95`, `p99`, `1%-low` / `min`, stutter/outlier counts (`>threshold ms`), CPU top threads, GPU/I/O utilization, and peak memory — never average throughput alone.
5. **Qualitative / Visual Parity Gate:**
   - Compare before/after screenshots or rendered outputs side-by-side at **1:1 native pixel resolution** (24-bit RGB, lossless) from identical matched coordinates/states. Validate media files before reading them.
6. **Ruthless Rejection Rule:**
   - Any candidate that degrades visual/output fidelity without a clear, measured user win — or produces no measurable gain — is **rejected and reverted**. Opt-in experimental hacks must never silently pollute the default user path.
7. **Ship Small Verified Milestones (`vX.Y.Z`):**
   - Every shipped milestone passes offline + platform tests, leaves CI green, updates a compact changelog row (e.g., `docs/PROGRESS.md` table), verifies master/user assets untouched, and deploys cleanly.

---

## 3. Hard Safety & Long-Horizon Hygiene

Define hard invariants at project kickoff and verify them before and after every automated run:

- **Immutable Master Inputs & User Data:** Record SHA-256 checksums of source masters and never overwrite original user saves, global configs, or unrelated projects.
- **Sandboxed Automation:** Run automated harnesses inside ephemeral sandboxes (`HOME` / temp config dirs) with strict single-instance process guards (`pgrep` check before launch + `try/finally` cleanup).
- **Resource & Disk Discipline:** Check power/thermals for local benchmarks, redirect build caches cleanly (avoid polluting source trees), and periodically summarize or prune superseded intermediate sandboxes/videos/artifacts with user confirmation.
- **Exact Reporting:** Never extrapolate unmeasured numbers, never report filtered/mocked runs as full passes, and always report honest trade-offs or environment caveats (e.g., Windowed vs Fullscreen, 60 Hz vs 120 Hz).
