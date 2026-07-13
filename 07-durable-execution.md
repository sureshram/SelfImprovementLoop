# 07 · Durable Execution — State, Checkpointing & Recovery

> "Everything is checkpointed and replayable" is a platform tenet ([00 §3](00-overview.md)) — this document is its owning deep dive. [05 §2](05-orchestration.md) introduced the three state models and [06 §3](06-guardrails-reliability.md) introduced recovery as a guardrail; here we go under both: the durable-execution programming model, how workflow engines make a crashed agent *resume exactly where it left off*, what determinism and idempotency mean when one of your "functions" is a non-deterministic LLM call, and the 2026 engine landscape (Temporal, Restate, Inngest, DBOS, LangGraph's checkpointer) that turned this from distributed-systems folklore into the default substrate for production agents.

Related: [Orchestration](05-orchestration.md) · [Guardrails & Reliability](06-guardrails-reliability.md) · [Agent Harness](03-agent-harness.md) · [Platform Services](17-platform-services.md) · [Reference Architecture](19-reference-architecture.md)

---

## 1. Why durability is a first-class system

A long-horizon agent is a **long-running distributed computation with side effects**. It will be interrupted — pod restarts, deploys, provider rate limits, context exhaustion, crashed tool calls — and each interruption is fatal unless the work can *resume rather than restart*. Restarting is not merely wasteful (all prior tokens re-spent); for side-effecting work it is dangerous: the ticket gets created twice, the email sends twice, the refund issues twice.

Durable execution is the primitive that solves this: **a function whose progress is persisted such that, after any crash, it continues from the exact point of interruption with all prior results intact**. In 2025 the pattern stopped being niche infrastructure, because agentic pipelines chaining many LLM calls, long-running sagas, and event-driven jobs all converged on the same need ([DBOS vs Temporal, 2026](https://www.tiarebalbi.com/en/blog/dbos-vs-temporal-postgres-durable-execution); [Inngest — Durable execution for AI agents](https://www.inngest.com/blog/durable-execution-key-to-harnessing-ai-agents)). Agent frameworks are, in effect, **rediscovering what workflow engines learned a decade ago** ([Agent workflows are rediscovering durable execution](https://nittikkin.medium.com/agent-workflows-are-rediscovering-durable-execution-be110661ed8c)).

```mermaid
flowchart LR
    subgraph Without["Without durability"]
        A1["step 1 ✓"] --> A2["step 2 ✓"] --> A3["step 3 💥 crash"] --> A4["restart from zero<br/>(re-spend tokens, duplicate side effects)"]
    end
    subgraph With["With durable execution"]
        B1["step 1 ✓ (journaled)"] --> B2["step 2 ✓ (journaled)"] --> B3["step 3 💥 crash"] --> B4["replay journal →<br/>resume at step 3"]
    end
```

## 2. The three state models

Promoted from [05 §2](05-orchestration.md), with the trade-offs spelled out ([Multi-agent frameworks, 2026](https://www.truefoundry.com/blog/multi-agent-orchestration-frameworks)):

| Model | Mechanism | Strengths | Weaknesses |
|-------|-----------|-----------|------------|
| **Checkpointed** | Persist a state snapshot at each step/node (LangGraph checkpointer) | Simple mental model; enables time travel & HITL pauses (§6) | Snapshot is only as good as what you put in it; no built-in failure detection (§4) |
| **Event-sourced** | Record the *event stream*; rebuild state by replay (Temporal history, CrewAI Flows) | Complete audit trail; exact-state recovery; supports deterministic replay | Requires replay-safe (deterministic) orchestration code |
| **Ephemeral** | No durable state | Cheapest | Useless beyond a single turn |

The platform mandate stands: **checkpointed or event-sourced for any task longer than one turn** ([05 §2](05-orchestration.md)). The deeper 2026 lesson is that these two models are converging: checkpoint systems add event logs for auditability, and event-sourced systems expose snapshot views for inspection.

```mermaid
sequenceDiagram
    participant L as Agent loop
    participant J as Journal / checkpoint store
    L->>J: journal(plan)
    L->>L: LLM call (plan step)
    L->>J: journal(llm result)
    L->>L: tool call — create ticket
    L->>J: journal(tool result + idempotency key)
    L->>L: 💥 crash / deploy / rate limit
    Note over L,J: new worker picks up the run
    J-->>L: replay journal (LLM + tool results returned from history, not re-executed)
    L->>L: continue at next step
```

## 3. The engine landscape (2026)

Durable execution and orchestration became one of the most heavily funded agent-infrastructure categories in 2025–26 ([AI agent infrastructure landscape](https://presenc.ai/research/ai-agent-infrastructure-startups-2026)):

| Engine | Model | Agent-relevant facts |
|--------|-------|----------------------|
| **Temporal** | Event history + deterministic replay; workflows/activities | Category anchor: $5B valuation after a $300M Series D (Feb 2026); OpenAI, ADP, and Block in production; **official OpenAI Agents SDK integration** wraps the agent loop in a workflow, each LLM/tool call an Activity ([announcement](https://temporal.io/blog/announcing-openai-agents-sdk-integration), [InfoQ](https://www.infoq.com/news/2025/09/temporal-aiagent/)) |
| **Restate** | Log-first durable execution, low-latency RPC-style | Lightweight self-hostable log + SDKs; positions for latency-sensitive agent loops ([orchestration comparison](https://www.spheron.network/blog/ai-agent-workflow-orchestration-temporal-inngest-restate-gpu-cloud/)) |
| **Inngest** | Event-driven, serverless-first steps | $21M Series A (Sep 2025); no stateful backend to operate; `step.run` journaling fits agent tool-call granularity ([Inngest](https://www.inngest.com/blog/durable-execution-key-to-harnessing-ai-agents)) |
| **DBOS** | Durable execution *as a library* — program state journaled in Postgres/SQLite, fully in-process | Zero new infrastructure; transactional guarantees come from the database ([DBOS vs Temporal](https://www.tiarebalbi.com/en/blog/dbos-vs-temporal-postgres-durable-execution)) |
| **LangGraph checkpointer** | Framework-native checkpointing (Memory/Sqlite/Postgres savers), state saved after every super-step | Enables resume, time travel, HITL ([persistence docs](https://docs.langchain.com/oss/python/langgraph/persistence)); see the caveat in §4 |

Two architectural camps: **external orchestrator** (Temporal/Restate/Inngest — a server owns the journal and schedules workers) vs. **in-process library** (DBOS, LangGraph — your app owns persistence). The external camp buys automatic failure detection, timers, and horizontal scheduling; the library camp buys operational simplicity.

## 4. Checkpoints ≠ durable execution

A framework checkpointer saves state; it does not *supervise*. With LangGraph-style checkpointing, **you are the orchestrator**: if the process crashes, nothing detects it, nothing reschedules the run, no heartbeat fires — the checkpoint just waits for someone to notice ([Diagrid — Checkpoints aren't durable execution](https://www.diagrid.io/blog/checkpoints-are-not-durable-execution-why-langgraph-crewai-google-adk-and-others-fall-short-for-production-agent-workflows)). Full durable execution adds:

1. **Failure detection** — heartbeats/timeouts on every step, so a dead worker is noticed in seconds;
2. **Automatic rescheduling** — the run resumes on another worker without human intervention;
3. **Durable timers** — "wait 3 days for the human to approve" survives restarts and deploys;
4. **Exactly-once-ish side effects** — retries governed by the journal + idempotency keys (§5).

The platform pairing that emerged as the 2026 default: **framework checkpointing for agent-level state + an engine for supervision** — e.g., LangGraph graphs executed inside Temporal workflows, or checkpoints in DynamoDB with an external scheduler ([AppScale — Temporal + LangGraph](https://appscale.blog/en/blog/durable-execution-llm-agents-temporal-langgraph-checkpointing-2026); [AWS — durable agents with LangGraph + DynamoDB](https://aws.amazon.com/blogs/database/build-durable-ai-agents-with-langgraph-and-amazon-dynamodb/)). This is the concrete form of [17 §8](17-platform-services.md)'s async job infrastructure.

## 5. Determinism and replay when one function is an LLM

Classic durable execution assumes orchestration code is **deterministic** so replay reconstructs identical state. Agent workflows violate this everywhere: LLM outputs, retrieval results, timestamps, tool responses ([Zylos — durable execution for agent runtimes](https://zylos.ai/research/2026-04-24-durable-execution-agent-runtimes/)). The resolution is a strict split:

- **Workflow code (deterministic):** the loop skeleton — PEV transitions ([03 §2](03-agent-harness.md)), branching on journaled results. No wall clocks, no randomness, no I/O.
- **Activities (non-deterministic, journaled):** every LLM call, tool call, retrieval. Executed **once**, result written to the journal; on replay the recorded result is returned instead of re-executing ([Temporal integration](https://temporal.io/blog/announcing-openai-agents-sdk-integration)). *You never re-ask the LLM on recovery* — its non-determinism becomes irrelevant to replay correctness.
- **Side effects (idempotent):** any write to the world (ticket, email, payment) carries an **idempotency key** derived from workflow identity + step, so a retry that races a slow success cannot double-execute ([The idempotency crisis: LLM agents as event-stream consumers](https://tianpan.co/blog/2026-04-19-llm-agents-event-stream-idempotency)).

> **Replay as a capability, not just recovery.** Once every step is journaled, the journal doubles as a *skill*: record a successful trajectory once, then re-execute it deterministically — skipping the LLM entirely — for repeat tasks. LOOP reports 99% success at ~1% of the token cost via one-shot recording + deterministic replay ([arXiv 2605.14237](https://arxiv.org/pdf/2605.14237)); this is the same move as compiling proven workflows to code ([06 §4](06-guardrails-reliability.md), [Compiled AI, arXiv 2604.05150](https://arxiv.org/pdf/2604.05150)) — durable execution supplies the recording.

## 6. Time travel, forking, and human-in-the-loop pauses

Because every step is persisted, the run's history becomes navigable like a git log:

- **Time travel** — rewind to any prior checkpoint, inspect state, optionally edit it, and re-execute forward; checkpoint IDs form a branching tree you can fork for counterfactual debugging ("what if the plan had been X?") ([LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)).
- **HITL pauses** — the approval gate ([06 §2](06-guardrails-reliability.md)) is implemented *here*: the workflow interrupts before a high-risk action, persists, and waits — minutes or days (durable timers, §4) — then resumes from the same state when the human decides. The intervention reaches a screen via the session layer ([17 §6](17-platform-services.md)).
- **Debugging and evals from journals** — a journaled run is a complete trace; replaying it against a *new* prompt/policy version is regression testing on real trajectories ([14 §5](14-eval-pipelines-production.md)).

```mermaid
flowchart LR
    C0["ckpt 0"] --> C1["ckpt 1"] --> C2["ckpt 2"] --> C3["ckpt 3 (bad decision)"]
    C2 -->|fork + edit state| C2b["ckpt 2′"] --> C3b["ckpt 3′ (alternate branch)"]
    C1 -->|interrupt: await approval| H["human decision<br/>(durable timer)"] --> C2
```

## 7. Recovery patterns

Promoted from [06 §3](06-guardrails-reliability.md) — reliability is recovery, not perfection:

```mermaid
flowchart TB
    A["Action"] --> D{"Error / anomaly?"}
    D -->|no| OK["continue"]
    D -->|transient tool/net error| Retry["retry w/ backoff<br/>(idempotency key, §5)"]
    D -->|step failed| Replay["resume from journal/checkpoint<br/>(don't restart)"]
    D -->|worker died| Sched["engine detects via heartbeat,<br/>reschedules on new worker (§4)"]
    D -->|context near limit / premature exit| Ralph["Ralph Loop:<br/>reinject intent into clean window"]
    D -->|irreversible / unsafe| Human["escalate to human<br/>(durable pause, §6)"]
    Retry --> A
    Replay --> A
    Sched --> A
    Ralph --> A
```

- **Retry with backoff** for transient errors — safe *only* because side effects are idempotent (§5).
- **Journal/checkpoint replay** — resume from durable state; prior LLM/tool results come from history.
- **Supervised rescheduling** — the engine, not an operator, notices dead workers (§4).
- **Ralph Loop** — context exhaustion is a *recoverable failure* like any other: reinject original intent into a clean window and continue ([01 §2.3](01-research-foundations.md)); the checkpoint is what makes the clean window possible without losing the task.
- **Human escalation** — the `ask` primitive ([03 §3](03-agent-harness.md)) as a durable pause.

## 8. Where this fits in the platform

Durable execution is the load-bearing floor under three other pillars: orchestration's state model ([05 §2](05-orchestration.md)) is *implemented* on it; guardrails' recovery ([06 §3](06-guardrails-reliability.md)) and HITL gates ([06 §2](06-guardrails-reliability.md)) *execute* on it; and platform services' async job infrastructure ([17 §8](17-platform-services.md)) *is* it, operationally. Checkpoints must respect the same boundaries as everything else: tenant-scoped ([17 §5](17-platform-services.md)), credential-free ([17 §4](17-platform-services.md)), and treated as trace data by the observability spine ([09](09-evaluation-observability.md)).

## 9. Design checklist

- [ ] Any task longer than one turn runs on **checkpointed or event-sourced** state; ephemeral is banned for long horizons.
- [ ] Orchestration code is **deterministic**; every LLM/tool/retrieval call is a **journaled activity** executed once and replayed from history.
- [ ] Every external write carries an **idempotency key** tied to workflow identity + step.
- [ ] Recovery **resumes, never restarts**: no re-asking the LLM, no duplicate side effects, no re-spent tokens.
- [ ] Something **supervises**: heartbeats, timeouts, and automatic rescheduling — a checkpointer alone is not durability (§4).
- [ ] Human approvals are **durable pauses** (interrupt + persist + timer), not polling loops holding a worker.
- [ ] Checkpoints/journals are **tenant-scoped and credential-free** ([17 §4–5](17-platform-services.md)).
- [ ] Journals feed the flywheel: replayed trajectories serve as **regression fixtures** ([14 §5](14-eval-pipelines-production.md)), and proven runs are candidates for **deterministic promotion** (§5).

→ Continue to [Extension Layer](08-extension-layer.md).
