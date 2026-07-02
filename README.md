# AgenticOps

[![Agentic Product Standard: Fleet operations](https://img.shields.io/badge/Agentic_Product_Standard-Fleet_operations-1E607A)](https://github.com/Moai-Team-LLC/agentic-product-standard/blob/main/SCORECARD.md)
[![CI](https://github.com/Moai-Team-LLC/AgenticOps/actions/workflows/ci.yml/badge.svg)](https://github.com/Moai-Team-LLC/AgenticOps/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)

**Runtime & fleet operations for agentic products.** The reference implementation
of the *Fleet operations* surface of the
[Agentic Product Standard](https://github.com/Moai-Team-LLC/agentic-product-standard).

> Part of the Moai Team agentic stack:
> **Standard** (the contract) → **[AgenticMind](https://github.com/Moai-Team-LLC/AgenticMind)**
> (the knowledge / judgment layer) → **AgenticOps** (the runtime / ops layer).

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

## 🌐 Ecosystem

AgenticOps is the **fleet-operations member** of the AgenticProduct family — the reference
implementation of the [Agentic Product Standard](https://github.com/Moai-Team-LLC/agentic-product-standard)'s
Fleet operations surface.

|     | Repo                                                                                       | Use it when                                                                                          |
| --- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| 📐  | **[agentic-product-standard](https://github.com/Moai-Team-LLC/agentic-product-standard)**   | You're **designing or building** an agent / agentic product — the standard + skills tell you _how_.  |
| 🧠  | **[AgenticMind](https://github.com/Moai-Team-LLC/AgenticMind)**                              | You need a **knowledge & memory layer** — citation-enforced answers, replayable why-trace, over MCP. |
| 🚦  | **AgenticOps** (this repo)                                                                  | You're **running a fleet** — manifests, backlog, scheduler, telemetry, policy.                        |
| 🩺  | **[AgenticSelfHealingCode](https://github.com/Moai-Team-LLC/AgenticSelfHealingCode)**        | Your product needs **self-healing ops** — incident diagnosis (RCA copilot), test-suite healing, outcome-earned autonomy. |
| 📊  | **Agent Performance Layer (APL)** — public release in progress                              | You need **observability & evals** — OTel traces, golden-set evals, failure clusters.                 |

## License

Apache-2.0 © Moai Team LLC.
