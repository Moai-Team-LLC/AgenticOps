# AgenticOps

[![Agentic Product Standard: Fleet operations](https://img.shields.io/badge/Agentic_Product_Standard-Fleet_operations-1E607A)](https://github.com/Moai-Team-LLC/agentic-product-standard/blob/main/SCORECARD.md)
[![CI](https://github.com/Moai-Team-LLC/AgenticOps/actions/workflows/ci.yml/badge.svg)](https://github.com/Moai-Team-LLC/AgenticOps/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)

**Runtime & fleet operations for agentic products.** The reference implementation
of the *Fleet operations* surface of the
[Agentic Product Standard](https://github.com/Moai-Team-LLC/agentic-product-standard).

> Part of the Moai Team agentic stack:
> **[Standard](https://github.com/Moai-Team-LLC/agentic-product-standard)** (the contract) →
> **[AgenticMind](https://github.com/Moai-Team-LLC/AgenticMind)** (knowledge & memory) →
> **AgenticOps** (this repo — runtime & operations) →
> **[AgenticPerformance](https://github.com/Moai-Team-LLC/AgenticPerformance)** (evals & improvement) →
> **[AgenticAssurance](https://github.com/Moai-Team-LLC/AgenticAssurance)** (security & assurance).

## Why

The Standard tells you how to build *one correct agent or system* — durable
execution, observability, cost, security. It stops at the boundary of **running
many long-lived agents as deployed infrastructure**. That Day-2 surface is what
AgenticOps implements:

- **Agent = deployable manifest** — a versioned artifact (limits, runtime,
  schedule, env), distinct from the design-time Agent Contract; the same manifest
  runs dev↔prod; agent-logic stays split from the platform prompt.
- **Bounded runner** — every run has an explicit max-turns ceiling, a wall-clock
  timeout, and graceful cancellation. No unbounded loops.
- **Coordinated scheduling** — fleet cron with a lock (fire-once across replicas)
  and misfire handling (fires missed while down are coalesced).
- **Durable backlog** — overflow / deferred work survives restarts.
- **Fleet observability** — per-agent health + an append-only ops audit,
  layered on per-run traces.

Lean over platform: a runner is a function with limits, not a microservice, until
a real fleet exists.

## Status

| Module | Maps to SCORECARD *Fleet operations* | State |
|---|---|---|
| `src/manifest` | runtime manifest (M2) | ✅ schema + loader |
| `src/runner` | bounded execution (M2) | ✅ skeleton |
| `src/scheduler` | coordinated scheduling + misfire (M2) | ✅ cron + fire-once + coalesce |
| `src/backlog` | durable backlog (M2) | ✅ SQLite (bun:sqlite) |
| `src/telemetry` | fleet observability (M3) | ✅ audit + health |
| `src/policy` | inter-agent call matrix (M3) | ✅ default-deny |

## Requirements

AgenticOps is **Bun-native** — it uses `bun:sqlite` and `bun:test`, so it runs on
[Bun](https://bun.sh) ≥ 1.1, not Node. There is no build step; the TypeScript runs
directly.

## Install & run

```bash
bun install
bun run typecheck   # tsc --noEmit
bun test            # 22 tests
bun examples/end-to-end.ts
```

Add it to your own Bun project as a git dependency:

```bash
bun add github:Moai-Team-LLC/AgenticOps
```

## Quick look

```ts
import { loadManifest, runAgent } from "agenticops";

const manifest = loadManifest("./examples/agent.example.yaml");

const outcome = await runAgent(manifest, async ({ turn, signal }) => {
  // call your runtime (Claude Agent SDK / Claude Code / Gemini) here;
  // honour `signal` so timeout / cancellation can interrupt the turn.
  return { done: turn >= 1 };
});
// outcome.status: "completed" | "max-turns" | "timeout" | "cancelled" | "error"
```

For the full layer wired together — schedule → backlog → bounded run with audit
and health — see [`examples/end-to-end.ts`](examples/end-to-end.ts)
(`bun examples/end-to-end.ts`).

## 🌐 The AgenticProduct ecosystem

The AgenticProduct family — a standard plus runnable reference implementations, built in the
open. Each layer is its own product; adopt the ones you need.

| | Repo | Layer |
|---|---|---|
| 📐 | **[agentic-product-standard](https://github.com/Moai-Team-LLC/agentic-product-standard)** | The contract — principles, the autonomy ladder, the 8-layer harness, eval discipline. |
| 🧠 | **[AgenticMind](https://github.com/Moai-Team-LLC/AgenticMind)** | Knowledge & memory — auditable, self-improving, citation-enforced, over MCP. |
| ⚙️ | **AgenticOps** (this repo) | Runtime & operations — deployable manifests, bounded runner, scheduling, durable backlog, fleet health. |
| 📈 | **[AgenticPerformance](https://github.com/Moai-Team-LLC/AgenticPerformance)** | Performance & improvement — traces, evals, error taxonomy, and the governed improvement loop. |
| 🩹 | **AgenticSelfHealingCode** *(private beta — opening soon)* | Self-healing ops — production monitoring, auto-repair, and test-suite healing. |
| 🛡️ | **[AgenticAssurance](https://github.com/Moai-Team-LLC/AgenticAssurance)** | Assurance & security — red-team any agent for the OWASP Agentic risks (toxic-flow graph, side-effect detection, SARIF) and prove it is controlled with an auditor-ready evidence bundle. |

**How they compose:** the Standard sets the contract; AgenticMind is the auditable engine and
judge; **AgenticOps runs the fleet**; AgenticPerformance measures and improves it;
AgenticSelfHealingCode repairs what breaks; and AgenticAssurance red-teams the result and proves
it is safe under attack and audit-ready. All conform to the Standard.

## License

Apache-2.0 © Moai Team LLC.
