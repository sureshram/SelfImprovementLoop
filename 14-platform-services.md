# 14 · Platform Services — The Production Ring Around the Runtime

> The five pillars make an agent *good*; platform services make it a *product*. Everything in [00](00-overview.md)–[13](13-eval-advanced-and-program.md) lives inside the runtime boundary — the loop, memory, guardrails, tools, evals. This document covers the ring of services *around* that boundary that every multi-user, multi-agent deployment needs: the model gateway, identity for humans **and** agents, secrets, tenancy, the session/API surface, the agent registry, durable jobs, cost governance, and audit. None of it is agent-specific in origin — all of it changes shape when the workload is an autonomous loop that spends money and takes actions.

Related: [Extension Layer](06-extension-layer.md) · [Orchestration](04-orchestration.md) · [Evaluation & Observability](07-evaluation-observability.md) · [Reference Architecture](15-reference-architecture.md)

---

## 1. The sixth plane

The reference architecture ([15 §1](15-reference-architecture.md)) organizes the runtime into five planes. Platform services form a **sixth plane — the boundary ring**: every request enters through it, every credential is issued by it, every dollar is metered by it, and every action is attributable because of it.

```mermaid
flowchart TB
    subgraph Ring["Platform Services — the boundary ring"]
        direction TB
        API["Session / API surface<br/>(REST · SSE/WS · resumable streams)"]
        IAM["Identity & access<br/>(users · agents-as-principals · delegation)"]
        GW["Model gateway<br/>(routing · failover · caching)"]
        Sec["Secrets & credentials<br/>(short-lived, identity-bound)"]
        Reg["Agent registry<br/>(catalog · versions · Agent Cards)"]
        Jobs["Job infrastructure<br/>(queues · cron · durable execution)"]
        Fin["Cost governance<br/>(budgets · quotas · attribution)"]
        Gov["Data governance<br/>(PII · retention · audit log)"]
    end
    subgraph Runtime["Agent runtime — the five pillars ([00]–[13])"]
        Core["Harness · Orchestration · Guardrails<br/>Extension fabric · Observability"]
    end
    User(["Users / client apps"]) --> API --> IAM --> Runtime
    Runtime --> GW --> LLM["Model providers"]
    Sec --> Runtime
    Reg --> Runtime
    Jobs <--> Runtime
    Runtime -.usage.-> Fin
    Runtime -.events.-> Gov
```

The boundary rule: **the runtime never talks to a provider, holds a long-lived credential, or serves a client directly** — those flows always cross the ring, which is where policy, metering, and audit live.

| Service | One-line mandate | Section |
|---------|------------------|---------|
| Model gateway | One typed door to every model; route, fail over, cache, meter | §2 |
| Identity & access | Who is acting — human, agent, or agent-on-behalf-of-human | §3 |
| Secrets & credentials | Short-lived, identity-bound credentials; nothing static in context | §4 |
| Multi-tenancy | One tenant's agent can never see another tenant's anything | §5 |
| Session & API surface | Streaming, resumable, multi-device conversations | §6 |
| Agent registry | The catalog of *agents* (the tool catalog is [06 §3](06-extension-layer.md)) | §7 |
| Job infrastructure | Long-horizon tasks survive restarts and deploys | §8 |
| Cost governance | Budgets and quotas above the per-run token budget | §9 |
| Data governance | PII, retention, tamper-evident audit | §10 |

## 2. Model gateway & routing

The dossier treats the model as a stateless external API ([00 §1](00-overview.md)) — the gateway is the single component that makes that abstraction real. In 2026 it has graduated from convenience to critical infrastructure, owning six load-bearing concerns: **provider abstraction, routing, retries/fallback, caching, observability hooks, and rate limits** — so none of them leak into harness code ([LLM gateway architecture reference](https://www.digitalapplied.com/blog/llm-gateway-architecture-2026-engineering-reference)).

```mermaid
flowchart LR
    H["Harness / workers"] --> GW["Gateway"]
    GW --> R{"Router"}
    R -->|"quality-critical"| P1["Frontier model"]
    R -->|"routine / cheap"| P2["Small model"]
    R -->|"provider down / rate-limited"| P3["Fallback provider"]
    GW --> C["Semantic + prompt cache"]
    GW -.per-key budgets, PII filter, usage log.-> M["Metering / governance"]
```

- **Provider abstraction.** One OpenAI-compatible (or provider-native) API over 100+ providers; keys live in the gateway, not the app (LiteLLM/Portkey-class, [comparison](https://www.developersdigest.tech/blog/llm-router-comparison-2026), [gateway playbook](https://medium.com/@adnanmasood/portkey-vs-litellm-routing-fallbacks-cost-tracking-and-control-the-llm-gateway-playbook-part-195855dc25c3)).
- **Routing is a cost lever, not just plumbing.** Learned routers that send easy queries to a weak model and hard ones to a strong model cut cost >2× without quality loss ([RouteLLM, arXiv 2406.18665](https://arxiv.org/abs/2406.18665)); the design space — difficulty estimation, cascading, uncertainty-based escalation — is now a survey-sized field ([arXiv 2603.04445](https://arxiv.org/abs/2603.04445)).
- **Failover is three different decisions.** Transport failures (timeout/5xx), content-policy refusals, and context-window overflows each need *different* fallback lists — most setups only handle the first ([router comparison](https://www.developersdigest.tech/blog/llm-router-comparison-2026)).
- **Platform hooks.** The gateway is where per-tenant spend caps (§9), PII redaction (§10), and usage attribution attach — one choke point instead of N call sites.

Trade-off: a self-hosted gateway (LiteLLM, Portkey OSS) keeps data residency; managed edge gateways buy operational simplicity. Either way, the harness ([03](03-agent-harness.md)) calls *one* endpoint.

## 3. Identity & access — users, agents, and delegation

[06 §4](06-extension-layer.md) covers authz at the **tool boundary** (scoped tokens per capability). The platform needs two more layers above it:

1. **Human identity.** SSO for the people who build, deploy, and operate agents; RBAC over environments and agent configs (who may edit a prompt that ships to production — the flywheel gate in [15 §3](15-reference-architecture.md) assumes this exists).
2. **Agent identity.** Agents become **first-class principals** with their own identities — distinct from the users they serve — so their actions can be independently permissioned, rate-limited, and audited ("Agent as Principal", [Auth0 for AI Agents, May 2026](https://www.okta.com/newsroom/articles/auth0-may-2026-product-innovations/)). A 2026 survey frames agent identity as six capabilities — authentication, authorization/delegation, credentials, portable identity, provenance, governance — and finds no current solution covers them all ([arXiv 2604.23280](https://arxiv.org/pdf/2604.23280)).
3. **Delegation.** The hard part: an agent acting *on behalf of* a user. The mechanism is **OAuth 2.0 token exchange (RFC 8693)** — the agent trades its identity token for a short-lived, down-scoped token carrying the user's delegated permissions, never the user's credentials ([Okta token-exchange guide](https://developer.okta.com/docs/guides/ai-agent-token-exchange/authserver/main/)). Cross App Access (XAA) extends this pattern across app boundaries ([Okta](https://www.okta.com/blog/ai/agent-security-identity-authorization/)).

```mermaid
flowchart LR
    U["User (SSO)"] -->|delegates| A["Agent principal<br/>(own identity)"]
    A -->|"RFC 8693 token exchange"| STS["Token service"]
    STS -->|"short-lived, down-scoped,<br/>on-behalf-of token"| A
    A --> T["Tool / API<br/>(sees: agent X for user Y,<br/>scope Z, expires T)"]
```

Multi-agent systems raise the stakes: authorization must *propagate* correctly through delegation chains — transitive delegation, aggregation inference (an agent assembling data it couldn't read directly), and temporal validity are the three failure modes ([arXiv 2605.05440](https://arxiv.org/abs/2605.05440)). Emerging answers put the decision **off-host**: intercept each tool call, evaluate against central policy, fail closed, and emit signed, hash-chained audit records ([aiAuthZ, arXiv 2607.05518](https://arxiv.org/html/2607.05518); [AIP, arXiv 2603.24775](https://arxiv.org/pdf/2603.24775)) — the same fail-closed posture as the runtime guardrails in [05 §2](05-guardrails-reliability.md), enforced one layer down.

## 4. Secrets & credential management

Agents are the fastest-growing class of **non-human identities**, and static vault patterns don't survive them: a long-lived API key injected into an agent's environment is one prompt-injection away from exfiltration ([Aembit](https://aembit.io/blog/future-of-secrets-management-in-the-era-of-agentic-ai/)). The 2026 pattern:

- **Short-lived over static.** The agent requests a minutes-scale credential for a single task and discards it; access decisions are made at request time against the agent's identity (§3) and task context ([HashiCorp — agentic runtime security](https://www.hashicorp.com/en/products/vault/use-cases/agentic-runtime-security)).
- **Inject at point of use, never into context.** Credentials go into the sandbox/MCP-server boundary ([06 §4](06-extension-layer.md)) at call time — never into the prompt, environment dumps, or checkpoints ([04 §2](04-orchestration.md)); vault SDKs now target agent runtimes directly ([1Password](https://1password.com/blog/credential-management-for-ai-agents)).
- **Rotation and revocation are per-agent.** Because agents are principals, one compromised agent's credentials can be killed without rotating a shared key across the fleet.

## 5. Multi-tenancy

What makes tenancy harder for agent platforms than for ordinary SaaS: **a boundary failure enters the agent's reasoning chain and gets acted on** — the blast radius is whatever the agent's tools can reach, not just a leaked row ([multi-tenant isolation guide](https://blaxel.ai/blog/multi-tenant-isolation-ai-agents)).

| Layer | What must be tenant-scoped | Dossier hook |
|-------|---------------------------|--------------|
| Compute | Sandbox pools — untrusted generated code never shares a kernel across tenants | [06 §4](06-extension-layer.md); microVM isolation ([Modal](https://modal.com/resources/best-sandbox-infrastructure-multi-tenant-ai-apps)) |
| Data | Memory tiers, RAG indexes, checkpoints — one tenant's agent must never retrieve another's index or history | [04 §1](04-orchestration.md), [02 §5](02-rag-systems.md) (ACL-aware retrieval) |
| Identity | Per-tenant agent principals and token scopes | §3 |
| Observability | Traces and eval datasets are tenant-partitioned (they contain prompts and data) | [07 §1](07-evaluation-observability.md) |

The standard architecture is **hybrid/namespace isolation** — shared infrastructure, isolation enforced in code at every layer — rather than fully siloed (cost) or purely logical (risk) ([design guide](https://fast.io/resources/ai-agent-multi-tenant-architecture/)). It scales: Salesforce runs a multi-tenant agent platform at 7K+ concurrent sessions with ~5 ms of platform overhead per request, using workspace-level RBAC and policy to keep tenants apart ([Salesforce engineering](https://engineering.salesforce.com/building-a-multi-tenant-ai-agent-platform-handling-7k-sessions-without-cross-team-interference/)).

## 6. Session & API surface

The deployment view ([15 §6](15-reference-architecture.md)) shows stateless workers over durable stores — the session layer is how *clients* get the same property. Plain SSE token streaming works for chat, but agentic workloads (tool calls, minutes-long tasks, multi-device users) need **durable sessions**: the server tracks delivery offsets so a client that drops at minute 4 of a 5-minute task reconnects and resumes at the exact token, on any device — instead of restarting and re-spending the compute ([WebSocket.org — AI streaming](https://websocket.org/guides/use-cases/ai-streaming/)).

- **Transport:** SSE for one-way token streams; WebSockets when the client must interject mid-run (approvals, corrections) ([WebSockets and AI](https://websocket.org/guides/websockets-and-ai/)).
- **Protocol:** **AG-UI** is the emerging open standard for the agent↔frontend edge — typed event streams (state deltas, messages, generative UI, **intervention requests**) over pluggable transports ([AG-UI overview](https://starlog.is/articles/ai-agents/ag-ui-protocol-ag-ui/)). Intervention events are how the human-in-the-loop gate ([05 §2](05-guardrails-reliability.md)) actually reaches a screen.
- **State:** the session store is a *view* over the checkpoint/event store ([04 §2](04-orchestration.md)) — resume-not-restart, extended to the client edge.

## 7. Agent registry

The capability catalog ([06 §3](06-extension-layer.md)) answers "what tools exist"; the **agent registry** answers "what *agents* exist, at which version, with which contract." Each entry is an **Agent Card** — a machine-readable descriptor of skills, endpoints, and auth requirements — the discovery unit standardized by **A2A**, which reached v1.0 in April 2026 with signed cards and 150+ production adopters under the Linux Foundation ([A2A agent discovery](https://a2a-protocol.org/latest/topics/agent-discovery/); [A2A 2026 guide](https://rapidclaw.dev/blog/a2a-protocol-complete-guide-2026)).

The registry carries the platform metadata the flywheel depends on: **version history, owner, lifecycle state (enabled/deprecated), and the eval-gate verdict per version** ([enterprise registry pattern](https://ascendingdc.com/jarvis-ai/agent-registry/)) — promotion through the regression gate ([07 §3](07-evaluation-observability.md)) is literally a registry state transition, and the Darwin-Gödel archive of variants ([01 §1.2](01-research-foundations.md)) is a registry with more branches. Orchestrators ([04 §3](04-orchestration.md)) resolve sub-agents from it instead of hard-coding them.

## 8. Async job infrastructure

The "task queue/scheduler" box in the deployment view ([15 §6](15-reference-architecture.md)) is a real subsystem. Agent tasks are long-running, expensive, and non-deterministic — they must survive worker crashes, deploys, and provider outages without re-executing completed (paid-for) steps. That is **durable execution**: persist every step's result; on failure, replay history to reconstruct state and resume from the failure point ([Inngest](https://www.inngest.com/blog/durable-execution-key-to-harnessing-ai-agents); [Temporal model](https://www.kunalganglani.com/blog/temporal-workflow-engine-guide)). The pattern went mainstream in 2025–26 — Temporal, Inngest, Restate, LangGraph checkpointing, cloud-native workflow services ([production survey](https://agentmarketcap.ai/blog/2026/04/10/durable-agent-execution-production-temporal-modal-event-sourced)).

This is the same event-sourced state design as [04 §2](04-orchestration.md) — the platform question is *where it runs*: queues with per-tenant fairness (§5), cron for scheduled agents, retry policies that distinguish transient provider errors from real failures ([05 §3](05-guardrails-reliability.md)), and timers/signals so a workflow can park for hours awaiting a human approval (§6) without holding a worker. Research is pushing one level deeper — transactional tool use, so a crashed multi-tool step rolls back atomically instead of half-applying ([Atomix, arXiv 2602.14849](https://arxiv.org/pdf/2602.14849)).

## 9. Cost governance

Per-run token budgets are a harness concern ([03 §6](03-agent-harness.md)); the platform layer is **organizational**: 98% of FinOps teams now manage AI spend, up from 63% a year earlier ([State of FinOps 2026 via FinOps X](https://www.usage.ai/blogs/finops/ai-ml-cost/finops-x-2026-takeaways); [FinOps for AI](https://www.finops.org/wg/finops-for-ai-overview/)), and "TokenOps" — FinOps where the unit is the token, and consumption scales with agent *behavior* rather than provisioned capacity — is its own discipline ([Finout](https://www.finout.io/blog/token-economics-and-tokenops-the-definitive-guide-to-finops-for-tokens)).

Three mechanisms, all attaching at the gateway (§2):

1. **Hard caps** — spend limits enforced at the gateway, set high enough for real work, low enough that a misconfigured agent loop can't produce a five-figure overnight bill ([LLM cost management](https://cloudatler.com/blog/llm-cost-management-controlling-generative-ai-spending-in-2026)).
2. **Quotas** — daily/monthly token ceilings per tenant, per user, per agent.
3. **Attribution** — every request tagged with app/tenant/agent/feature metadata; cost per trajectory is already in the trace model ([07 §1](07-evaluation-observability.md), [11 §6](11-agent-evaluation.md)) — this rolls it up to invoices and showback.

## 10. Data governance & audit

Scattered pieces already exist — PII-scrubbed traces ([12 §2](12-eval-pipelines-production.md)), event-sourced audit trails ([04 §2](04-orchestration.md)), provenance ([05 §3](05-guardrails-reliability.md)). The platform consolidates them, with a regulatory floor: the **EU AI Act's high-risk obligations became enforceable August 2, 2026** — Article 12 requires automatic, tamper-evident event logging retained ≥6 months (24 for some categories), exportable to authorities on request; append-only logs with hash chaining are the technical standard ([audit-trail requirements](https://www.asqav.com/blog/posts/eu-ai-act-audit-trail-requirements); [what to log](https://www.superblocks.com/blog/ai-audit-trail)).

- **PII boundary:** detect/redact at the gateway *before* any third-party model sees the request; re-hydrate on response where appropriate ([governance guide](https://www.digitalapplied.com/blog/ai-agent-governance-policy-compliance-2026)).
- **Retention:** traces, checkpoints, and memory tiers each get explicit retention/deletion policies — "the agent remembers" ([04 §1](04-orchestration.md)) must coexist with the right to be forgotten.
- **Audit unification:** identity decisions (§3), tool calls ([06](06-extension-layer.md)), and trace spans ([07](07-evaluation-observability.md)) share correlation IDs — one query answers *who did what, on whose behalf, with which version, at what cost*.

## 11. The request path, end to end

Where the ring sits on a single request — compare the runtime-internal trace in [15 §2](15-reference-architecture.md):

```mermaid
sequenceDiagram
    actor U as User
    participant API as Session/API
    participant IAM as Identity
    participant J as Job infra
    participant RT as Runtime (pillars ①–⑤)
    participant GW as Gateway
    U->>API: goal (stream open)
    API->>IAM: authn user → mint agent on-behalf-of token
    IAM-->>API: scoped principal
    API->>J: enqueue durable task (tenant-fair)
    J->>RT: worker picks up, hydrates checkpoint
    RT->>GW: model calls (routed, cached, metered)
    GW-->>RT: completions
    RT-->>API: AG-UI events (state, messages, interventions)
    API-->>U: resumable stream
    Note over IAM,GW: every hop: tenant-scoped, budget-checked,<br/>audit-logged with shared correlation ID
```

**Build order:** these services slot into the roadmap ([15 §5](15-reference-architecture.md)) rather than extending it — gateway + secrets belong in Phase 0–1 (they're cheap early and painful to retrofit), sessions/API and job infra in Phase 2, tenancy + identity-for-agents + registry in Phase 3, cost and data governance hardening alongside the Phase 4 flywheel (the registry is where gate-passing versions get promoted).

## 12. What stays out of scope

Two deliberate exclusions, consistent with [00 §1](00-overview.md): **inference serving** (GPUs, batching, model hosting — the model is an external API; if you self-host, that's a separate serving platform with its own dossier) and **billing/monetization** (§9 stops at metering and caps; invoicing is a business system).

---

→ Continue to the capstone: [Reference Architecture](15-reference-architecture.md) · sources indexed in the [Bibliography](17-bibliography.md).
