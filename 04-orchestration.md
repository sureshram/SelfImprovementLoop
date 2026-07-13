# 04 · Orchestration — Scaling Beyond One Agent and One Window

> **Pillar ②.** A single agent in a single context window hits two walls: the window fills, and one reasoner can't parallelize. Orchestration breaks both — with **memory** (state that outlives the window), **state management** (durable, recoverable execution), **multi-agent coordination** (many agents, divided labor), and **task decomposition** (splitting work into sub-tasks). This is how the platform scales *horizontally*.

Related: [Agent Harness](03-agent-harness.md) · [Guardrails & Reliability](05-guardrails-reliability.md) · [Research Foundations](01-research-foundations.md) · [RAG Systems](02-rag-systems.md) · [AI Memory Architecture](14-ai-memory-architecture.md)

---

## 1. Memory architecture

The defining constraint: an LLM agent can only attend to what's in its context. Everything else must live in **memory** and be retrieved on demand ([Agentic Memory, arXiv 2601.01885](https://arxiv.org/pdf/2601.01885)). The standard decomposition borrows from cognitive science:

```mermaid
flowchart TB
    subgraph STM["Short-term (in-context)"]
        Work["Working set:<br/>current task, recent turns,<br/>active observations"]
    end
    subgraph LTM["Long-term (persistent store)"]
        Epi["Episodic<br/>what happened<br/>(past runs, traces)"]
        Sem["Semantic<br/>facts & knowledge<br/>(docs, learned facts)"]
        Proc["Procedural<br/>how-to / skills<br/>(playbooks, tools)"]
    end

    Work -->|write/distill| Epi
    Work -->|extract facts| Sem
    Work -->|promote skill| Proc
    Epi -->|retrieve relevant| Work
    Sem -->|retrieve relevant| Work
    Proc -->|load skill| Work
```

| Type | Holds | Read path | Write path |
|------|-------|-----------|------------|
| **Working (STM)** | Current task, recent turns | In context now | — |
| **Episodic (LTM)** | Past runs, what happened | Similarity / recency retrieval | Distill at end of turn/session |
| **Semantic (LTM)** | Facts, domain knowledge | Vector / keyword / graph retrieval | Fact extraction |
| **Procedural (LTM)** | Skills, playbooks, tools | Skill selection | Promote validated strategies |

Key research directions: **unifying** short- and long-term management (still largely open) ([Agentic Memory, arXiv 2601.01885](https://arxiv.org/pdf/2601.01885)); **brain-inspired** multi-agent memory that shares and consolidates across agents ([BMAM, arXiv 2601.20465](https://arxiv.org/pdf/2601.20465)); training agents specifically for **extremely long horizons** ([KLong, arXiv 2602.17547](https://arxiv.org/abs/2602.17547)). The connection to context engineering is direct: memory + **structured note-taking** is how compaction ([01 §3.2](01-research-foundations.md)) avoids losing detail.

> **Design note.** ACE ([01 §1.2](01-research-foundations.md)) is essentially *procedural memory done right*: an evolving playbook with incremental delta-updates that resists collapse. Treat learned strategies as first-class, versioned, evaluated memory — not as prose appended to a prompt.

For the deep dive on memory architectures — OS-style paging (MemGPT/Letta), temporal knowledge graphs (Zep/Graphiti), extraction pipelines (Mem0), self-organizing note graphs (A-MEM), consolidation/forgetting, memory poisoning risks, and the benchmark landscape (LoCoMo, LongMemEval) — see [AI Memory Architecture](14-ai-memory-architecture.md).

## 2. State management

Long-horizon work must be **durable and recoverable**. The three dominant models ([Multi-agent frameworks, 2026](https://www.truefoundry.com/blog/multi-agent-orchestration-frameworks)):

- **Checkpointed** (e.g., LangGraph) — persist a snapshot at each node; resume from the last good checkpoint after a crash. Supports human-in-the-loop pauses natively ([LangGraph guide](https://latenode.com/blog/ai-frameworks-technical-infrastructure/langgraph-multi-agent-orchestration/langgraph-multi-agent-orchestration-complete-framework-guide-architecture-analysis-2025)).
- **Event-sourced** (e.g., CrewAI Flows) — record the stream of events; reconstruct state by replay. Strong audit trail.
- **Ephemeral** — no durable state; cheapest, but useless for long horizons.

The platform mandates **checkpointed or event-sourced** state for any task longer than a single turn, so recovery ([05](05-guardrails-reliability.md)) resumes rather than restarts.

```mermaid
sequenceDiagram
    participant L as Loop
    participant S as State store
    L->>S: checkpoint(plan)
    L->>L: execute step 1
    L->>S: checkpoint(after step 1)
    L->>L: execute step 2 💥 crash
    Note over L,S: restart / resume
    S-->>L: load last checkpoint (after step 1)
    L->>L: re-execute step 2
```

## 3. Multi-agent coordination

### 3.1 Topologies

```mermaid
flowchart TB
    subgraph OW["Orchestrator–Worker"]
        O["Lead agent"] --> W1["Worker"] & W2["Worker"] & W3["Worker"]
        W1 & W2 & W3 -.results.-> O
    end
    subgraph GR["Graph (LangGraph)"]
        n1["Node A"] --> n2["Node B"] --> n3["Node C"]
        n2 --> n4["Node D"] --> n3
    end
    subgraph SW["Swarm / Handoff"]
        a1["Agent 1"] -->|handoff| a2["Agent 2"] -->|handoff| a3["Agent 3"]
    end
```

| Topology | Coordination | Best for | Framework |
|----------|--------------|----------|-----------|
| **Orchestrator–worker** | Lead delegates, workers run in parallel, lead synthesizes | Research, broad fan-out search | Anthropic Research, OpenAI Agents SDK |
| **Graph** | Nodes = agents, edges = control/data flow | Deterministic, branching workflows | LangGraph |
| **Role/crew** | Named roles collaborate under a flow | Process-shaped business tasks | CrewAI |
| **Swarm/handoff** | Peer agents pass control | Routing, escalation chains | OpenAI Agents SDK |

### 3.2 What Anthropic learned building one

Anthropic's Research system uses **orchestrator–worker**: a lead agent (Opus) analyzes the query, spawns specialized sub-agents (Sonnet) that explore aspects in parallel, then synthesizes. Results worth internalizing ([How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)):

- The multi-agent setup **outperformed a single agent by 90%+** on their research eval.
- **Token usage alone explained ~80% of performance variance** — gains come mainly from *more parallel context*, not cleverer prompts.
- Cost: multi-agent burns **~15× the tokens** of a chat — use it only when outcome value justifies it.
- Failure modes were coordination, not capability: agents spawning 50 sub-agents for trivial queries, searching endlessly, distracting each other. The fix was an **explicit sub-agent contract**: objective, output format, tool/source guidance, and clear task boundaries.

> **Design rule.** Every delegated sub-agent gets a *contract*: `{objective, output_format, tools, boundaries}`. Context isolation ([01 §3.2](01-research-foundations.md)) means the sub-agent works in its own clean window and returns only distilled results — keeping the parent's context lean.

### 3.3 Coordination failures dominate

Across 1,600+ annotated traces from seven frameworks, **inter-agent coordination failures (~37%)** and **specification failures (~42%)** were the leading causes — **79% of failures are not infrastructure problems** (MAST taxonomy, [*Why Do Multi-Agent LLM Systems Fail?*, arXiv 2503.13657](https://arxiv.org/abs/2503.13657); discussed in [05 §1.2](05-guardrails-reliability.md)). Multi-agent is not free: more agents means more coordination surface to get wrong. Add agents only when parallelism or context isolation clearly pays for the coordination cost.

## 4. Task decomposition

Decomposition turns a goal into a tree of sub-tasks the topology can execute. The 2026 frontier is **automated** decomposition and sub-agent creation:

```mermaid
flowchart TB
    G["Goal"] --> P["Planner decomposes"]
    P --> T1["Sub-task 1"] & T2["Sub-task 2"] & T3["Sub-task 3"]
    T2 --> T2a["Sub-task 2a"] & T2b["Sub-task 2b"]
    T1 -.spawns.-> A1["Sub-agent (contract)"]
    T2a -.spawns.-> A2["Sub-agent (contract)"]
    A1 & A2 -.distilled results.-> Synth["Synthesize"]
    Synth --> R["Result"]
```

**AOrchestra** ([arXiv 2602.03786](https://arxiv.org/pdf/2602.03786)) automates *sub-agent creation* for orchestration — generating the right specialized agents for a decomposition rather than hand-authoring them. This is where orchestration meets RSI ([01 §1](01-research-foundations.md)): the system improves not just its prompts but the *shape of its own agent team*. Keep it bounded by evaluation ([07](07-evaluation-observability.md)).

## 5. Orchestration design checklist

- [ ] Memory is tiered (**working / episodic / semantic / procedural**) with explicit read/write paths.
- [ ] Learned strategies live in **versioned procedural memory** (ACE-style), not prompt prose.
- [ ] State is **checkpointed or event-sourced**; recovery resumes from last good state.
- [ ] Topology is chosen deliberately; **add agents only when parallelism/isolation pays for coordination cost**.
- [ ] Every sub-agent has an explicit **contract** `{objective, output_format, tools, boundaries}`.
- [ ] Sub-agents run in **isolated context windows**, returning distilled results.
- [ ] Decomposition output is **observable and evaluated** ([07](07-evaluation-observability.md)).

→ Continue to [Guardrails & Reliability](05-guardrails-reliability.md).
