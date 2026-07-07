# 08 · Reference Architecture — The Whole Platform, and the Flywheel

> This is the synthesis: the five pillars assembled into one platform, an end-to-end trace of a long-horizon task moving through it, the **self-improvement flywheel** that makes the system get better over time, and a build-order roadmap. Read [00](00-overview.md)–[07](07-evaluation-observability.md) first; this ties them together.

Related: every prior doc. This is the capstone.

---

## 1. The platform blueprint

Four planes plus the model, instrumented by a fifth (observability) that cuts across all of them.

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
        Mem["Tiered memory<br/>working·episodic·semantic·procedural"]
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

    Model <--> Loop
    Loop --> Ctx --> Mem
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
| **Data** | ② | Durable state, checkpoints, tiered memory |
| **Reliability** | ③ | Guard input/runtime/output, recover from failure |
| **Extension fabric** | ④ | Typed, sandboxed access to the world via MCP |
| **Observability spine** | ⑤ | Trace everything, evaluate, gate changes |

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

## 6. Deployment & scaling view

```mermaid
flowchart TB
    LB["Task queue / scheduler"] --> W1["Agent worker"] & W2["Agent worker"] & W3["Agent worker"]
    W1 & W2 & W3 --> SBX["Sandbox pool (gVisor microVMs)"]
    W1 & W2 & W3 --> STATE[("State / checkpoint store")]
    W1 & W2 & W3 --> MEMDB[("Memory store<br/>vector + KV + graph")]
    W1 & W2 & W3 --> MCPF["MCP server fleet"]
    W1 & W2 & W3 -.OTel.-> OBSV["Observability + eval backend"]
    classDef store fill:#efe,stroke:#6a6;
    class STATE,MEMDB store;
```

Horizontal scaling is **stateless agent workers over shared durable stores**: workers pull tasks, hydrate state from the checkpoint store, retrieve from the memory store, act through the MCP fleet inside sandbox pools, and emit traces. Because state lives outside the worker, any worker can resume any task after a crash — the operational expression of "checkpoint everything" ([04 §2](04-orchestration.md), [05 §3](05-guardrails-reliability.md)).

→ Reference material: [Benchmarks Appendix](09-benchmarks-appendix.md) · [Bibliography](10-bibliography.md).
