# 16 · Reference Architecture — The Whole Platform, and the Flywheel

> This is the synthesis: the five pillars assembled into one platform, an end-to-end trace of a long-horizon task moving through it, the **self-improvement flywheel** that makes the system get better over time, and a build-order roadmap. The production ring *around* this runtime — model gateway, identity, secrets, tenancy, sessions, agent registry, durable jobs, cost & data governance — is [15 · Platform Services](15-platform-services.md). Read [00](00-overview.md)–[07](07-evaluation-observability.md) first; this ties them together.

Related: every prior doc. This is the capstone.

---

## 1. The platform blueprint

Four planes plus the model, instrumented by a fifth (observability) that cuts across all of them — and wrapped by the **platform-services ring** ([15](15-platform-services.md)), which every external interaction crosses.

```mermaid
flowchart TB
    Model["🧠 Model core — stateless reasoner"]

    subgraph CP["Control Plane — ① Harness + ② Orchestration"]
        Loop["PEV loop controller"]
        Ctx["Context manager (assembly · compaction)"]
        Prim["Capability primitives<br/>read·write·exec·search·delegate·ask"]
        Orch["Orchestrator (topologies · sub-agent contracts)"]
        Decomp["Task decomposer"]
    end

    subgraph DP["Data Plane — ② State & Memory"]
        Ckpt["Checkpoint / event store"]
        Mem["Tiered memory<br/>working·episodic·semantic·procedural [14]"]
        RAG["RAG — indexing pipeline<br/>· retrieval + rerank"]
    end

    subgraph PS["Platform Services ring — ⑥ [15]"]
        APIs["Session / API surface"]
        IAM["Identity & access"]
        GW["Model gateway"]
        SecV["Secrets"]
        AReg["Agent registry"]
        Sched["Job scheduler"]
        Gov["Cost & data governance"]
    end

    subgraph RP["Reliability Plane — ③ Guardrails"]
        GIn["Input guardrails"]
        GRun["Runtime monitor + policy"]
        GOut["Output / provenance verify"]
        Rec["Recovery (retry · replay · Ralph)"]
    end

    subgraph EF["Extension Fabric — ④"]
        MCP["MCP servers (typed)"]
        Sbx["Sandboxes (gVisor · limits)"]
        Cat["Capability catalog"]
    end

    subgraph OBS["Observability Spine — ⑤"]
        Trace["OTel traces"]
        Eval["3-tier evals + regression gate"]
    end

    World["🌐 External world (APIs · code · web · OS)"]

    Model <--> GW
    GW <--> Loop
    IAM --> APIs --> GIn
    Sched --> Loop
    Orch --> AReg
    SecV -.inject.-> Sbx
    GW -.usage.-> Gov
    Trace -.feeds.-> Gov
    Loop --> Ctx --> Mem
    Ctx --> RAG
    Loop --> Prim --> GRun
    Loop --> Orch --> Decomp
    Orch <--> Ckpt
    GIn --> Loop
    GRun --> Sbx
    Prim --> MCP --> Sbx --> World
    Cat --> MCP
    GOut --> Loop
    Rec <--> Ckpt
    Trace -.instruments.-> CP
    Trace -.instruments.-> RP
    Trace -.instruments.-> EF
    Eval ==>|regression verdict| CP
```

| Plane | Pillars | Responsibility |
|-------|---------|----------------|
| **Control** | ① ② | Drive the loop, assemble context, decompose & orchestrate |
| **Data** | ② | Durable state, checkpoints, tiered memory ([deep dive: 14](14-ai-memory-architecture.md)) |
| **Reliability** | ③ | Guard input/runtime/output, recover from failure |
| **Extension fabric** | ④ | Typed, sandboxed access to the world via MCP |
| **Observability spine** | ⑤ | Trace everything, evaluate, gate changes |
| **Platform services ring** | ⑥ ([15](15-platform-services.md)) | Gateway, identity, secrets, tenancy, sessions, agent registry, jobs, cost & data governance |

## 2. End-to-end: a long-horizon task

How a request flows through every pillar — with guardrail and trace touchpoints inline.

```mermaid
sequenceDiagram
    actor User
    participant H as Harness (PEV loop)
    participant G as Guardrails
    participant O as Orchestrator
    participant Sub as Sub-agent
    participant E as Extension (MCP+sandbox)
    participant S as State/Memory
    participant T as Observability

    User->>H: Goal
    H->>G: validate & disambiguate (input layer)
    G-->>H: spec OK (success criteria set)
    H->>S: checkpoint(plan)
    H->>O: decompose → sub-tasks
    O->>Sub: spawn (contract: objective/format/tools/bounds)
    activate Sub
    Sub->>E: tool call (code-exec via MCP)
    E->>G: runtime policy + sandbox check
    G-->>E: allowed
    E-->>Sub: distilled result
    Sub-->>O: result (own clean context)
    deactivate Sub
    O-->>H: aggregated results
    H->>H: Verify phase (checks vs criteria)
    alt context near limit
        H->>H: compact → fresh window
    end
    alt verify fails
        H->>S: resume(checkpoint) → Replan
    end
    H->>G: output provenance check
    G-->>H: claims supported, steps authorized
    H->>S: checkpoint(done) + write memory
    H-->>User: Result
    Note over T: every span traced → evals → regression gate
```

Note how each pillar earns its place: without the **input guardrail** the task is under-specified (the #1 failure mode, [05 §1.2](05-guardrails-reliability.md)); without **checkpoints** a crash restarts from zero; without **sub-agent contracts** the orchestrator sprawls; without **compaction** the window rots; without **provenance** you can't trust the output; without **traces** none of it is measurable.

## 3. The self-improvement flywheel

The platform's reason for being: it improves itself over time, **bounded by the eval gate** so improvement can't regress safety or quality.

```mermaid
flowchart LR
    Run["Agents run<br/>(production + evals)"] --> Obs["Observe<br/>(traces, [07])"]
    Obs --> Detect["Detect regressions /<br/>failure modes / drift"]
    Detect --> Propose["Propose improvement<br/>loop · prompt · tool · memory<br/>(human OR RSI proposer [01])"]
    Propose --> Gate{"Regression gate<br/>[07] — same gate for<br/>human & machine"}
    Gate -->|pass| Promote["Promote<br/>(version, deploy,<br/>compile if stable [05])"]
    Gate -->|fail| Propose
    Promote --> Run
    classDef hot fill:#fee,stroke:#c66;
    class Gate hot;
```

This is RSI ([01 §1](01-research-foundations.md)) made operational and safe:

- **What can improve automatically (low risk):** contexts/playbooks (ACE-style procedural memory, [01 §1.2](01-research-foundations.md)), prompt scaffolding, tool selection, sub-agent contracts, decomposition strategies.
- **What stays human-gated (high risk):** core safety/policy logic, irreversible-action permissions, the eval gate itself.
- **The invariant:** *every* change — whether a human edited a prompt or an RSI proposer rewrote a playbook — passes the **same regression gate** ([07 §3](07-evaluation-observability.md)) before promotion. The Darwin-Gödel archive pattern ([01 §1.2](01-research-foundations.md)) is a natural fit: keep an archive of agent/playbook variants, evolve openly, promote only gate-passers.

## 4. Key design decisions & trade-offs

| Decision | Choice | Trade-off |
|----------|--------|-----------|
| Loop style | **PEV phase-gate** over raw ReAct | More structure/latency; far better observability & recovery |
| State | **Checkpointed/event-sourced** | Storage + complexity; enables resume-not-restart |
| Multi-agent | **Only when parallelism/isolation pays** | ~15× tokens ([04 §3.2](04-orchestration.md)); 90%+ gains when warranted |
| Tool interface | **Code-execution-with-MCP** | Sandbox complexity; big token/latency savings |
| Improvement | **Bounded RSI behind eval gate** | Slower than free self-modify; safe & regression-proof |
| Stable workflows | **Compile to deterministic code** ([05 §4](05-guardrails-reliability.md)) | Less flexibility; maximal reliability where it counts |
| Instrumentation | **OTel GenAI conventions** | Upfront wiring; vendor-neutral, swappable backends |

## 5. Build-order roadmap

```mermaid
flowchart LR
    P0["Phase 0<br/>Harness MVP<br/>PEV loop · primitives<br/>· basic sandbox · OTel traces"] --> P1["Phase 1<br/>Reliability<br/>checkpoints · recovery<br/>· input/output guardrails<br/>· unit evals"]
    P1 --> P2["Phase 2<br/>Scale<br/>tiered memory · compaction<br/>· orchestration · sub-agent contracts"]
    P2 --> P3["Phase 3<br/>Extension fabric<br/>MCP catalog · onboarding pipeline<br/>· code-exec-with-MCP"]
    P3 --> P4["Phase 4<br/>Flywheel<br/>regression gate · LLM-judge suites<br/>· bounded RSI (ACE playbooks)"]
```

Rationale: **observability and the loop come first** (you can't improve what you can't see, and the loop is where reliability lives). Reliability before scale (a fast way to fail in parallel is not progress). The extension fabric once the core is trustworthy. The self-improvement flywheel **last** — it depends on a working regression gate, which depends on everything before it.

The platform-services ring slots into these phases rather than extending them ([15 §11](15-platform-services.md)): **gateway + secrets in Phase 0–1** (cheap early, painful to retrofit), **sessions/API + job infrastructure in Phase 2**, **tenancy + agent identity + registry in Phase 3**, and **cost/data-governance hardening alongside the Phase 4 flywheel** — the registry is where gate-passing versions get promoted.

## 6. Deployment & scaling view

```mermaid
flowchart TB
    CL["Clients (REST · SSE/WS)"] --> APIL["API / session layer"] --> LB
    LB["Task queue / scheduler<br/>(durable execution)"] --> W1["Agent worker"] & W2["Agent worker"] & W3["Agent worker"]
    W1 & W2 & W3 --> SBX["Sandbox pool (gVisor microVMs)"]
    W1 & W2 & W3 --> GWY["Model gateway"] --> PROV["Model providers"]
    W1 & W2 & W3 --> STATE[("State / checkpoint store")]
    W1 & W2 & W3 --> MEMDB[("Memory store<br/>vector + KV + graph")]
    W1 & W2 & W3 --> MCPF["MCP server fleet"]
    SEC[("Secrets service")] -.inject.-> SBX
    W1 & W2 & W3 -.OTel.-> OBSV["Observability + eval backend"]
    classDef store fill:#efe,stroke:#6a6;
    class STATE,MEMDB,SEC store;
```

Horizontal scaling is **stateless agent workers over shared durable stores**: clients hold resumable streams against the API/session layer ([15 §6](15-platform-services.md)), workers pull tasks from the durable queue ([15 §8](15-platform-services.md)), hydrate state from the checkpoint store, retrieve from the memory store, call models through the gateway ([15 §2](15-platform-services.md)), and act through the MCP fleet inside sandbox pools with runtime-injected credentials ([15 §4](15-platform-services.md)) — emitting traces throughout. Because state lives outside the worker, any worker can resume any task after a crash — the operational expression of "checkpoint everything" ([04 §2](04-orchestration.md), [05 §3](05-guardrails-reliability.md)). Every store and queue in this view is tenant-partitioned ([15 §5](15-platform-services.md)).

→ Reference material: [Benchmarks Appendix](17-benchmarks-appendix.md) · [Bibliography](18-bibliography.md).
