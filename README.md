# AgenticOps

[![Agentic Product Standard: Fleet operations](https://img.shields.io/badge/Agentic_Product_Standard-Fleet_operations-1E607A)](https://github.com/Moai-Team-LLC/agentic-product-standard/blob/main/SCORECARD.md)
[![CI](https://github.com/Moai-Team-LLC/AgenticOps/actions/workflows/ci.yml/badge.svg)](https://github.com/Moai-Team-LLC/AgenticOps/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)

**Runtime & fleet operations for agentic products.** The reference implementation
of the *Fleet operations* surface of the
[Agentic Product Standard](https://github.com/Moai-Team-LLC/agentic-product-standard).

## 🌐 The AgenticProduct ecosystem

One standard and six reference implementations you can run — together they close the loop every production agent needs: **run → remember → measure → heal**, with security as a cross-cutting assurance plane.

|  | Project | Role |
|---|---|---|
| 📐 | [agentic-product-standard](https://github.com/Moai-Team-LLC/agentic-product-standard) | The contract — principles, the autonomy ladder, the harness layers, and eval discipline (plus a Claude Code skill set). |
| ⚙️ | **AgenticOps** (this repo) | Runtime & operations — deployable manifests, scheduling, a durable backlog, a bounded runner, and fleet health. |
| 🧠 | [AgenticMind](https://github.com/Moai-Team-LLC/AgenticMind) | Knowledge & memory — auditable, self-improving, citation-enforced, over MCP; Postgres-only. |
| 📈 | [AgenticPerformance](https://github.com/Moai-Team-LLC/AgenticPerformance) | Evals & observability — OTel traces, golden-set evals with a CI gate, failure clusters, and the improvement loop. |
| 🩹 | [AgenticSelfHealingCode](https://github.com/Moai-Team-LLC/AgenticSelfHealingCode) | Self-healing ops — production monitoring, incident diagnosis/RCA, and test-suite healing on earned autonomy. |
| 🌉 | [AgenticGateway](https://github.com/Moai-Team-LLC/AgenticGateway) | Model & cost plane — one key, measured routing, ceilings, cache, evidence. |
| 🛡️ | [AgenticAssurance](https://github.com/Moai-Team-LLC/AgenticAssurance) | Security & assurance — red-teams any agent (OWASP Agentic + MITRE ATLAS), a toxic-flow graph, and SARIF output. |

**How they compose.** **AgenticOps** runs the fleet, **AgenticMind** gives agents auditable knowledge & memory, **AgenticPerformance** measures every run with traces and evals, and **AgenticSelfHealingCode** repairs what breaks — closing the **run → remember → measure → heal** loop. **AgenticGateway** is the model plane every LLM call in that loop passes through — one key, eval-measured routing, cost ceilings — and **AgenticAssurance** red-teams any agent in the loop, with the whole stack conforming to the **[agentic-product-standard](https://github.com/Moai-Team-LLC/agentic-product-standard)**.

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

## License

Apache-2.0 © Moai Team LLC.
