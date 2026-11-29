# Software, Systems & Full-Stack Reference

Use this reference alongside [SKILL.md](../SKILL.md) when applying the `long-horizon-org` workflow to software builds, architecture migrations, backend/systems performance work, or interactive web/desktop applications.

## 1. Suggested TL Division

| Role | Scope | Required Proof Before Sign-Off |
| :--- | :--- | :--- |
| **Core Architecture / API TL** | Domain logic, data schemas, interfaces, migrations | Clean unit + contract tests, zero duplicate logic, backward-compatibility check |
| **Performance / Runtime TL** | Hot paths, concurrency, caching, queries, profiling | Baseline vs candidate `p50/p95/p99` + CPU/mem/lock contention profiles under realistic load |
| **Test Harness & CI TL** | Reproducible fixtures, integration/E2E suite, lint/type/CI gates | Full offline + CI green run, deterministic seeds, zero flaky timeouts |
| **UI / UX & E2E TL** *(when visual)* | Frontend components, flows, layout, accessibility | Real browser/UI automation (`browser` subagent) + matched screenshots across viewports |

## 2. Standard Software Flywheel

1. **Baseline & Bottleneck Attribution:**
   - Before optimizing, measure where wall time is actually spent (`CPU`, `GPU`, `disk/network I/O`, or **synchronization/lock waits**). Low CPU/GPU utilization paired with high tail latency usually signals double-buffering, lock/VSync/event-loop serialization, or blocking I/O.
2. **Real Workload Harness:**
   - Never validate a multi-user or heavy-data path purely with empty-DB or idle unit mocks. Build a seeded, repeatable stress scenario (concurrent requests, large payloads, cold + warm caches).
3. **Contract & UI Parity Gate:**
   - Verify API schemas, error states, and real UI rendering (`browser` subagent or headless snapshot diff) before declaring a refactor or optimization complete.
4. **Release Hygiene:**
   - Run full lint/typecheck/unit/integration suites locally, watch remote CI until green, keep tracked docs compact, and verify rollback/config-only toggle paths exist when shipping risky changes.

## 3. TL / Subagent Brief Template

Include these five items in every delegated TL or `claude-code` prompt:
1. **Goal:** What user-visible outcome defines success.
2. **Owned Files / Worktree:** Exact paths this agent may edit (and explicitly what not to touch).
3. **Hard Constraints:** Invariants, compatibility guarantees, and banned shortcuts.
4. **Measurement / Verification Gate:** Exact commands, stress scenario, or metrics (`p99`, pass count, visual diff) required.
5. **Deliverable:** Patch + concise evidence summary (or rejection verdict if the hypothesis failed).
