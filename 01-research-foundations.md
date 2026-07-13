# 01 · Research Foundations — Recursive Self-Improvement, Loop Engineering, Context Engineering

> Three intellectual currents define how 2025–2026 thinks about agents. **Recursive self-improvement (RSI)** asks whether an agent can rewrite *itself*. **Loop engineering** says reliability lives in the control flow, not the prompt. **Context engineering** says the context window is a managed resource, and its curation is the highest-leverage lever you have. The rest of this dossier is applied versions of these three ideas.

Related: [Overview](00-overview.md) · [RAG Systems](02-rag-systems.md) · [Agent Harness](03-agent-harness.md) · [Guardrails & Reliability](06-guardrails-reliability.md)

---

## 1. Recursive self-improvement (RSI)

### 1.1 The lineage

The theoretical root is Schmidhuber's **Gödel Machine** (2006): a self-referential program that rewrites any part of its own code once it can *prove* the rewrite is beneficial. The proof requirement is the catch — it's intractable in practice. The 2024–2026 line of work keeps the *self-modification* idea and drops the proof, substituting **empirical evaluation** ("did the change score better on tasks?") for formal proof.

```mermaid
flowchart LR
    A["Gödel Machine (2006)<br/>provably-optimal self-rewrite"] --> B["STOP (2024)<br/>self-taught optimizer:<br/>LLM improves its own scaffolding"]
    B --> C["Gödel Agent (2024–25)<br/>self-referential agent edits<br/>its own logic at runtime"]
    C --> D["Darwin Gödel Machine (2025)<br/>open-ended evolution over<br/>an archive of agents"]
    D --> E["ACE / DARWIN / FLEX (2025–26)<br/>evolve the *context* &<br/>experience, not the weights"]
```

### 1.2 The key papers

- **Gödel Agent** ([arXiv 2410.04444](https://arxiv.org/abs/2410.04444), ACL 2025) — a self-evolving framework where the agent uses an LLM to *dynamically modify its own logic and behavior*, guided only by high-level objectives, with no predefined optimization routine. It demonstrates continuous self-improvement that surpasses hand-crafted agents in performance, efficiency, and generalizability.
- **Darwin Gödel Machine** ([arXiv 2505.22954](https://arxiv.org/abs/2505.22954)) — replaces "prove it's better" with *open-ended evolutionary search*: maintain an **archive** of agent variants and keep exploring self-modifications even when they don't immediately improve score, which avoids getting stuck in local optima. This is the single most important RSI design pattern for a platform: **propose → evaluate → select → integrate, over a growing archive.**
- **Agentic Context Engineering (ACE)** ([arXiv 2510.04618](https://arxiv.org/abs/2510.04618)) — self-improvement *without* fine-tuning: treat the context as an evolving "playbook" maintained by three roles — **Generator, Reflector, Curator** — that merge small *delta* updates incrementally. It avoids **brevity bias** (summaries dropping hard-won detail) and **context collapse** (iterative rewrites eroding information), reporting +10.6% on agent tasks and +8.6% on finance, adapting from natural execution feedback with no labels. This is RSI you can actually ship safely.
- **Self-Improvement of LLMs: A Technical Overview** ([arXiv 2603.25681](https://arxiv.org/pdf/2603.25681)) — survey framing the design space.
- **DARWIN: Dynamic Agentically Rewriting Self-Improving Network** ([arXiv 2602.05848](https://arxiv.org/pdf/2602.05848)) and **From Language Models to Practical Self-Improving Computer Agents** ([arXiv 2404.11964](https://arxiv.org/pdf/2404.11964)) — practical agents that rewrite their own tools/scaffolding.

### 1.3 The platform takeaway

RSI is **dangerous if uncontrolled and powerful if sandboxed**. The safe, productive form for a platform is *bounded* self-improvement: the agent proposes changes to its own **context/playbook, prompts, or tools**, those changes are **evaluated offline** ([09](09-evaluation-observability.md)), and only regression-passing changes are promoted. Self-modification of core safety logic stays human-gated. The flywheel in [19](19-reference-architecture.md) is exactly this loop, made operational.

---

## 2. Loop engineering

### 2.1 The shift

Through mid-2026 the field's framing moved from *prompt engineering* (craft the perfect instruction) → *context engineering* (curate the window) → **loop engineering**: design the control flow that drives the agent, treating the prompt as just one input to a structured machine ([Loop Engineering guide, 2026](https://tosea.ai/blog/loop-engineering-ai-agents-complete-guide-2026)). The empirical backbone is a widely-circulated LangChain result — *change the harness, keep the model, and an agent goes from average to top-tier* — recounted in the same guide.

### 2.2 The dominant pattern: Plan–Execute–Verify (PEV)

A **phase-gate** loop forces the agent to (1) emit a structured plan, (2) execute tools, and (3) run a **separate verification step** before a workflow is allowed to finalize. Naive ReAct loops blur these; PEV separates them so each can be checked, retried, and observed independently.

```mermaid
stateDiagram-v2
    [*] --> Plan
    Plan --> Execute: structured plan emitted
    Execute --> Verify: tool results gathered
    Verify --> Finalize: checks pass
    Verify --> Replan: checks fail / new info
    Replan --> Execute
    Execute --> Recover: tool error / crash
    Recover --> Execute: resume from checkpoint
    Finalize --> [*]
```

### 2.3 Long-horizon continuity: the Ralph Loop

Long tasks fail in a characteristic way: the agent develops "context anxiety" near the window limit and tries to *exit prematurely*. The **Ralph Loop** pattern intercepts that exit, **reinjects the original intent into a clean context window**, and continues — preserving continuity even across network crashes or session suspension ([Reliability playbook](https://dev.to/monuminu/llm-agent-guardrails-the-engineering-playbook-for-taking-an-8b-local-model-from-53-to-99-on-18c)). This is loop engineering and context engineering meeting recovery ([06](06-guardrails-reliability.md)).

### 2.4 The platform takeaway

The harness ([03](03-agent-harness.md)) implements PEV as an explicit state machine, with every state transition checkpointed ([05](05-orchestration.md)) and traced ([09](09-evaluation-observability.md)). Reliability is a property of the *loop*, designed and tested, not hoped for.

---

## 3. Context engineering

### 3.1 Context rot is real and measurable

Chroma's 2025 study of 18 frontier models found **performance degrades at every increment of context growth** — not just at the limit ([Chroma — Context Rot technical report](https://research.trychroma.com/context-rot); practitioner summary: [Fighting context rot](https://inkeep.com/blog/fighting-context-rot)) — compounding the earlier-established **"lost-in-the-middle"** effect, where accuracy drops 30%+ for information buried mid-context ([Liu et al., arXiv 2307.03172](https://arxiv.org/abs/2307.03172)). The corollary, echoed by Anthropic, JetBrains, and the SWE-agent team: **context *quality* matters more than context *size*** ([Anthropic — Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)).

### 3.2 The three techniques

Anthropic names three techniques for working across long horizons ([Anthropic — Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)):

1. **Compaction** — when a conversation nears the window limit, summarize it and *reinitialize a fresh window* from the summary. Now a production API feature (`compact-2026-01-12`, working across Claude API / Bedrock / Vertex / Foundry with zero-data-retention support) ([Automatic context compaction cookbook](https://platform.claude.com/cookbook/tool-use-automatic-context-compaction)).
2. **Structured note-taking** — the agent writes durable notes to an external store and reads them back, instead of relying on the window to hold everything. (This is the bridge to **memory**, [05](05-orchestration.md).)
3. **Sub-agent context isolation** — spawn sub-agents with their own clean windows for sub-tasks, returning only distilled results to the parent. (The bridge to **multi-agent orchestration**, [05](05-orchestration.md).)

> Notable signal: Anthropic reports that with a *more capable* base model (Opus 4.6) they could drop multi-session handoff complexity and **rely on compaction alone** — improving the model reduces the context-management engineering burden. The platform must therefore make these techniques *pluggable*, not load-bearing forever.

### 3.3 The context-assembly mental model

Every turn, the harness decides which tokens enter the window. That decision *is* context engineering, and it's a pipeline — located in the harness ([03 §6](03-agent-harness.md)) and covered in full in its own deep dive, [Context Engineering](04-context-engineering.md).

```mermaid
flowchart LR
    sys["System / policy"] --> A((assemble))
    tools["Tool schemas<br/>(only what's needed)"] --> A
    mem["Retrieved memory<br/>& notes"] --> A
    hist["Compacted history"] --> A
    obs["Latest observations"] --> A
    A --> win["Context window<br/>(token budget)"]
    win --> model["Model"]
    model -->|may evict / compact| A
```

Benchmarks now explicitly stress this: **LOCA-bench** ([arXiv 2602.07962](https://arxiv.org/pdf/2602.07962)) measures agents under controllable, extreme context growth; **AgentSwing** ([arXiv 2603.27490](https://arxiv.org/pdf/2603.27490)) studies adaptive parallel context routing for long-horizon web agents; tooling like **Tokalator** ([arXiv 2604.08290](https://arxiv.org/pdf/2604.08290)) treats context budgeting as a first-class engineering concern.

---

## 4. How the three currents combine

```mermaid
flowchart TB
    CE["Context engineering<br/>(what's in the window)"] --> LE["Loop engineering<br/>(the control flow)"]
    LE --> RSI["Recursive self-improvement<br/>(the system edits itself)"]
    RSI -.evolves.-> CE
    RSI -.evolves.-> LE
    classDef k fill:#eef,stroke:#88a;
    class CE,LE,RSI k;
```

- **Context engineering** decides what the model sees each turn.
- **Loop engineering** decides what the model *does* with each turn and how failures are handled.
- **RSI** lets the system improve its own contexts and loops over time — bounded by evaluation.

ACE is the clearest synthesis: it's RSI *implemented as* context engineering *inside* a loop. The platform in [19](19-reference-architecture.md) is built so all three can be exercised safely.

→ Continue to [Agent Harness](03-agent-harness.md).
