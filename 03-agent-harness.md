# 03 · Agent Harness — The Runtime Control Plane

> **Pillar ①.** The harness is everything around the model that turns a stateless token predictor into an agent: the **loop** that drives it, the **tools** it can call, the **prompt scaffolding** that frames each turn, the **execution environments** it acts in, and the **capability primitives** it composes. This is where most production reliability is won or lost.

Related: [Research Foundations](01-research-foundations.md) · [Orchestration](04-orchestration.md) · [Extension Layer](06-extension-layer.md)

---

## 1. What a harness is

A useful separation of concerns ([Architectural Design Decisions in AI Agent Harnesses, arXiv 2604.18071](https://arxiv.org/html/2604.18071v1); [LLMs as the new OS](https://www.decodingai.com/p/agentic-harness-engineering)):

- **Model** = raw cognition. Stateless. Given tokens, predicts tokens. Knows nothing of your filesystem, your retry policy, or yesterday's session.
- **Harness** = the *runtime software infrastructure*: tool dispatch, context management, loop control, safety enforcement, delegation, persistence. Reusable, **non-LLM** engineering.

Think of it as an operating system for a CPU that happens to reason in natural language: the model is the processor; the harness is the kernel, scheduler, syscall table, and memory manager.

```mermaid
flowchart TB
    subgraph Harness["Agent Harness (runtime)"]
        Loop["Loop controller<br/>(PEV state machine)"]
        CtxMgr["Context manager<br/>(assembly · compaction)"]
        Dispatch["Tool dispatcher<br/>(schema · validation · routing)"]
        Policy["Policy / safety gate"]
        Persist["State & checkpoint store"]
    end
    Model["🧠 Model"]
    subgraph Env["Execution environments"]
        Sandbox["Code sandbox"]
        FS["Filesystem"]
        Net["Network / APIs"]
    end

    Model <-->|prompt / completion| Loop
    Loop --> CtxMgr
    Loop --> Dispatch
    Dispatch --> Policy
    Policy --> Env
    Env -->|observations| CtxMgr
    CtxMgr --> Loop
    Loop <--> Persist
```

## 2. The agent loop

### 2.1 From ReAct to Plan–Execute–Verify

The baseline loop is **ReAct** (interleave reasoning and tool calls). It works for short tasks but blurs planning, acting, and checking into one undifferentiated stream — which makes failures hard to localize and retry. The 2026 default is a **phase-gated PEV loop** ([01 §2.2](01-research-foundations.md)): explicit `Plan → Execute → Verify` states, each independently observable, retryable, and checkpointed.

```mermaid
stateDiagram-v2
    [*] --> Plan
    Plan --> Execute
    Execute --> Verify
    Verify --> Compact: window near limit
    Compact --> Execute
    Verify --> Replan: failed / new info
    Replan --> Execute
    Execute --> Recover: tool error
    Recover --> Execute: resume(checkpoint)
    Verify --> Done: success criteria met
    Done --> [*]
```

### 2.2 Loop responsibilities

| Concern | Harness behavior |
|---------|------------------|
| **Turn budget** | Cap steps/tokens/wallclock; escalate or summarize on exhaustion |
| **Tool-call validation** | Validate args against schema *before* dispatch; reject/repair malformed calls |
| **Verification gate** | Run explicit success checks (tests, assertions, judge) before finalizing |
| **Recovery** | Catch tool/network errors; resume from last checkpoint, don't restart ([05](05-guardrails-reliability.md)) |
| **Continuity** | Detect premature-exit ("context anxiety"); reinject intent (Ralph Loop, [01 §2.3](01-research-foundations.md)) |

## 3. Capability primitives

A small, composable set of primitives keeps the surface area testable. Most harnesses converge on:

- **read** — fetch a resource (file, URL, record) into context.
- **write** — persist an artifact (file, note, memory entry).
- **exec** — run code/commands in a sandbox ([§5](#5-execution-environments)).
- **search** — query an index/web/repo to *find* before reading (cheaper than dumping everything into context).
- **delegate** — spawn a sub-agent with an isolated context for a sub-task ([04](04-orchestration.md)).
- **ask** — escalate to a human for a decision the agent shouldn't make alone ([05](05-guardrails-reliability.md)).

Everything else (a Jira ticket, a SQL query, a browser click) is a *tool* exposed through the extension layer ([06](06-extension-layer.md)) and ultimately reduces to these primitives. Keeping the primitive set small is a deliberate KISS choice: fewer things to secure, validate, and evaluate.

## 4. Prompt scaffolding

Scaffolding is the *structured, versioned* framing the harness assembles every turn — distinct from the user's message. It typically layers:

```mermaid
flowchart TB
    s1["System identity & role"] --> s2["Operating policy<br/>(allowed/forbidden, escalation rules)"]
    s2 --> s3["Tool schemas<br/>(only the tools relevant now)"]
    s3 --> s4["Memory / notes injection<br/>(retrieved, not dumped)"]
    s4 --> s5["Task & success criteria"]
    s5 --> s6["Compacted history + latest observation"]
```

Principles: keep scaffolding **versioned and evaluated** (it's code, not prose you tweak in production); **inject tools selectively** (more tools = more tokens + more confusion); **state success criteria explicitly** so the Verify phase has something to check against. This is where context engineering ([01 §3](01-research-foundations.md)) is operationalized.

## 5. Execution environments

`exec` is the highest-risk, highest-value primitive. Agent-generated code must run in a **sandbox** with isolation, resource limits, and monitoring — Docker or gVisor-class isolation, capped CPU/memory/time, least-privilege network and filesystem ([06 §sandboxing](06-extension-layer.md)). The 2026 trend is **code execution *as* the tool interface**: rather than exposing dozens of tool schemas, expose MCP servers as code APIs and let the agent *write code* that calls them, loading only what it needs and processing data inside the sandbox ([Anthropic — Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)). This cuts token usage and latency dramatically and is detailed in [06 §2](06-extension-layer.md).

## 6. Context assembly (the per-turn decision)

The context manager is arguably the most important harness component. Each turn it must fit **system + policy + tools + memory + history + observations** into a finite window without triggering context rot ([01 §3](01-research-foundations.md)). Strategies:

- **Retrieve, don't dump.** Pull only the memory/notes relevant to the current step ([03 memory](04-orchestration.md)).
- **Selective tool exposure.** Show the model only the tools plausibly needed for the current phase.
- **Compaction on pressure.** Summarize-and-reinitialize when nearing the limit ([01 §3.2](01-research-foundations.md)).
- **Externalize state.** Push durable facts to notes/memory so the window holds *working set*, not *everything*.

## 7. Harness design checklist

- [ ] Loop is an explicit, observable **PEV state machine**, not an implicit ReAct stream.
- [ ] Every tool call is **schema-validated** before dispatch.
- [ ] A distinct **Verify** phase gates finalization with concrete success criteria.
- [ ] State is **checkpointed** at each transition; recovery resumes, never restarts ([04](04-orchestration.md), [05](05-guardrails-reliability.md)).
- [ ] Prompt scaffolding is **versioned and evaluated** like code ([07](07-evaluation-observability.md)).
- [ ] `exec` runs only in a **sandbox** with resource limits ([06](06-extension-layer.md)).
- [ ] Context assembly **retrieves selectively** and **compacts under pressure**.
- [ ] Capability primitives are a **small, composable** set.

→ Continue to [Orchestration](04-orchestration.md).
