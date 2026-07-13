# 04 · Context Engineering — Deciding What the Model Sees

> [01 §3](01-research-foundations.md) introduced context engineering as one of the three research currents, and [03 §6](03-agent-harness.md) located context assembly inside the harness as "the per-turn decision." This document is the deep dive: why the discipline exists (the failure evidence), the economics of the window (tokens *and* cache), the assembly pipeline, the four canonical strategies, the failure taxonomy, and how the leading agent builders — Anthropic, Manus, Cognition, LangChain — each operationalize it. Context engineering is the platform's answer to a hard fact: **the window is the model's entire perceived world, and it degrades before it fills.**

Related: [Research Foundations](01-research-foundations.md) · [Agent Harness](03-agent-harness.md) · [RAG Systems](02-rag-systems.md) · [AI Memory Architecture](16-ai-memory-architecture.md) · [Orchestration](05-orchestration.md)

---

## 1. Why context engineering is a first-class system

Prompt engineering optimizes a single instruction; **context engineering manages the entire information environment an agent sees over a multi-step task** — instructions, tool schemas, retrieved data, memory, and history. The 2025 survey that formalized the field (1,400+ papers reviewed) defines it as "the systematic optimization of information payloads for LLMs" and organizes it into retrieval/generation, processing, and management components ([A Survey of Context Engineering for LLMs, arXiv 2507.13334](https://arxiv.org/abs/2507.13334)).

Three findings make it a system, not a technique:

1. **Degradation is monotonic, not cliff-edged.** Chroma's study of 18 frontier models found performance degrades **at every increment of context growth**, not just near the limit ([Context Rot](https://research.trychroma.com/context-rot)); the "lost-in-the-middle" effect costs 30%+ accuracy for mid-context information ([Liu et al., arXiv 2307.03172](https://arxiv.org/abs/2307.03172)). Bigger windows do not repeal this — RULER showed most models' *effective* context is far below their *claimed* context ([arXiv 2404.06654](https://arxiv.org/abs/2404.06654)).
2. **Most agent failures are context failures.** The practitioner estimate that ~65% of enterprise agent failures trace to context drift, memory loss, and schema misalignment — not model incapacity ([00 §1](00-overview.md)) — is directional but consistent: the window is where reliability is lost.
3. **Every other pillar depends on it.** Memory ([16](16-ai-memory-architecture.md)) is only useful if retrieval lands in the window at the right turn; multi-agent topologies ([05 §3](05-orchestration.md)) exist largely *to partition context*; evaluation ([12 §3](12-rag-evaluation.md)) increasingly scores what entered the window, not just what came out.

> **Tenet restated.** Context is the scarce resource, not compute ([00 §3](00-overview.md)). Quality beats size — echoed independently by Anthropic, JetBrains, and the SWE-agent team ([Anthropic — Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)).

## 2. The window as a managed resource: tokens *and* cache

Token budgeting is half the economics; **KV-cache locality is the other half**, and production teams learned it the hard way. Manus — after four complete framework rebuilds — calls KV-cache hit rate "the single most important metric for a production agent": an agent's context grows every step while outputs stay short (Manus reports ~**100:1 input-to-output token ratio**), and cached input tokens cost ~**10× less** than uncached ones ([Manus — Context Engineering for AI Agents](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)). The design consequences:

- **Keep the prefix stable.** Anything early in the context (system prompt, tool schemas) must not churn — a single changed token invalidates the cache for everything after it. No timestamps in the system prompt; deterministic serialization.
- **Append, don't mutate.** Treat context as an append-only log within a session; edits belong in compaction events, not in-place rewrites.
- **Mask tools, don't remove them.** Dynamically adding/removing tool schemas breaks the cache prefix *and* confuses the model when history references tools that vanished. Manus masks unavailable tools at decode time (logit masking) instead of editing the schema list ([ibid.](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)).
- **Budget explicitly.** Tooling now treats context budgeting as a first-class engineering concern — per-source token allowances, spend tracked per turn ([Tokalator, arXiv 2604.08290](https://arxiv.org/pdf/2604.08290)).

```mermaid
flowchart LR
    subgraph Window["Context window (cache-aware layout)"]
        direction LR
        P1["Stable prefix<br/>system · policy · tool schemas<br/>(cached, never churns)"] --> P2["Slow-moving middle<br/>task spec · plan · retrieved memory<br/>(changes at phase boundaries)"] --> P3["Volatile tail<br/>compacted history · latest observations<br/>(changes every turn)"]
    end
    P1 -.->|"KV-cache hit (~10× cheaper)"| C["Provider cache"]
```

## 3. The per-turn assembly pipeline

Every turn, the context manager ([03 §6](03-agent-harness.md)) fits **system + policy + tools + memory + history + observations** into the budget. The decision is a pipeline with an explicit gate per source:

```mermaid
flowchart TB
    subgraph Sources
        sys["System / policy<br/>(versioned scaffolding)"]
        tools["Tool schemas<br/>(loadout for current phase)"]
        mem["Memory & notes<br/>(retrieved, scored)"]
        hist["History<br/>(compacted)"]
        obs["Latest observations<br/>(truncated / referenced)"]
    end
    sys & tools & mem & hist & obs --> B{"Budget gate<br/>per-source token allowance"}
    B --> W["Window (cache-aware layout, §2)"]
    W --> M["Model"]
    M -->|"turn output"| E["Eviction / compaction decision"]
    E -->|"externalize durable facts"| Notes["Note store / memory (16)"]
    E -->|"summarize + reinit"| hist
```

Two rules keep the pipeline honest:

- **Retrieve, don't dump.** Every source earns its tokens per turn; nothing enters "just in case" ([03 §6](03-agent-harness.md)).
- **Externalize aggressively.** Durable facts go to notes/memory ([16](16-ai-memory-architecture.md)); large tool outputs go to the filesystem with a *reference* in context — the file system as unlimited, restorable context ([Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)).

## 4. The four strategies: write, select, compress, isolate

LangChain's review of popular agent products converged on four buckets, which map cleanly onto Anthropic's three long-horizon techniques ([LangChain — Context engineering for agents](https://www.langchain.com/blog/context-engineering-for-agents); [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)):

| Strategy | What it does | Concrete techniques | Dossier hook |
|----------|--------------|---------------------|--------------|
| **Write** | Save context *outside* the window | Structured note-taking, scratchpads, memory writes, file-as-context | [16 §2](16-ai-memory-architecture.md) |
| **Select** | Pull the right context *in* | RAG ([02](02-rag-systems.md)), memory retrieval, **tool loadout** (only the schemas relevant now) | [03 §4](03-agent-harness.md) |
| **Compress** | Keep only the tokens the task needs | Compaction (summarize + reinitialize window — now a provider API, `compact-2026-01-12`), pruning retrieved docs, truncating observations | [Claude cookbook](https://platform.claude.com/cookbook/tool-use-automatic-context-compaction) |
| **Isolate** | Split context across windows | Sub-agent quarantine (each sub-task gets a clean window, returns a distilled result), sandbox-side data processing ([08 §2](08-extension-layer.md)) | [05 §3](05-orchestration.md) |

Compaction deserves its own note because it is the most-used and easiest to get wrong: summarize-and-reinitialize *loses information by design*, so the summary must preserve **intent, decisions, and open threads** — not narrative. Provider-native compaction plus tool-result clearing is now demonstrated end-to-end in Anthropic's cookbook ([context-engineering tools](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools)). Compaction quality is evaluable: run the same task with and without compaction and diff the outcomes ([11](11-eval-metrics.md)).

### 4.1 The isolate debate: sub-agents vs. one long thread

Isolation is the most contested strategy. **Cognition's position**: don't build multi-agents — parallel sub-agents make conflicting implicit decisions because context is fragmented; "at the core of reliability is context engineering," and the safest design is a single-threaded linear agent with continuous context, sharing *full traces* rather than summaries when work must be split ([Cognition — Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents)). **Anthropic's position**: their multi-agent research system outperforms single agents precisely by giving each sub-agent a clean window ([05 §3.2](05-orchestration.md)). The synthesis the platform adopts: isolation works for **read-heavy, parallelizable research**; it fails for **write-heavy, decision-dense work** where sub-agents' implicit choices must cohere. Choose per task shape, and when in doubt, one thread ([05 §3](05-orchestration.md)).

## 5. The failure taxonomy: poisoning, distraction, confusion, clash

Drew Breunig's four failure modes became the field's shared vocabulary ([How Long Contexts Fail](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html)):

| Failure | Mechanism | Primary mitigation ([How to Fix Your Context](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html)) |
|---------|-----------|--------------------------------------------------------------------|
| **Poisoning** | A hallucination or error enters context and gets *re-referenced* as fact | Validate before writing to durable notes; quarantine unverified claims; provenance tags ([06 §2.1](06-guardrails-reliability.md)) |
| **Distraction** | Context grows so long the model over-attends to it and under-uses its training | Compaction; keep the working set small; context budgets (§2) |
| **Confusion** | Superfluous content (esp. irrelevant tool schemas) steers output | Tool loadout / selective exposure; pruning retrieved docs |
| **Clash** | Newly accrued information contradicts earlier context | Compaction that resolves (not just concatenates); versioned facts in memory ([16 §6.2](16-ai-memory-architecture.md)) |

Poisoning is the bridge to security: an *adversarially* injected poisoned context is prompt injection, and a poisoned durable note is memory poisoning ([16 §6.1](16-ai-memory-architecture.md)) — the same mechanics with an attacker behind them ([06](06-guardrails-reliability.md)).

## 6. Advanced: self-evolving contexts and context routing

- **ACE-style evolving playbooks.** ACE ([01 §1.2](01-research-foundations.md)) treats the context itself as the substrate of self-improvement: an evolving, delta-updated playbook that resists the collapse that wholesale rewrites cause. Context engineering is thus not just hygiene — it is the *mechanism* by which the self-improvement loop edits the system ([01 §4](01-research-foundations.md)).
- **Context routing.** Long-horizon web agents now route context adaptively across parallel branches rather than assembling one monolithic window ([AgentSwing, arXiv 2603.27490](https://arxiv.org/pdf/2603.27490)).
- **The capability trade-off is real and shifting.** Anthropic reports that with a more capable base model they could drop multi-session handoff machinery and rely on compaction alone ([01 §3.2](01-research-foundations.md)). Context-engineering machinery must be **pluggable**: every technique in §4 should be removable when the model no longer needs it, or it becomes permanent complexity.

## 7. Industry landscape

| Player | Strategy | Signature contribution |
|--------|----------|------------------------|
| **Anthropic** | Provider-native primitives | Compaction API (`compact-2026-01-12`, cross-cloud, ZDR-compatible), effective-context-engineering guidance, cookbook patterns ([source](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)) |
| **Manus** | Cache-first production discipline | KV-cache hit rate as the #1 KPI; logit-masked tool loadout; file-system-as-context ([source](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)) |
| **Cognition (Devin)** | Single-thread continuity | Share full traces, not summaries; context engineering as the core of reliability ([source](https://cognition.com/blog/dont-build-multi-agents)) |
| **LangChain / LangGraph** | Framework-level state control | Write/select/compress/isolate taxonomy; state-schema fields that hold context *out* of the window until needed ([source](https://www.langchain.com/blog/context-engineering-for-agents)) |
| **Letta (MemGPT lineage)** | OS-style paging | The window as main memory, external stores as disk, the agent as its own memory manager ([16 §3.1](16-ai-memory-architecture.md)) |

The landscape's convergence point: **context engineering has moved from prompt-craft folklore to versioned, evaluated runtime code** — exactly the harness-over-prompt tenet ([00 §3](00-overview.md)).

## 8. Measuring it: benchmarks and KPIs

- **LOCA-bench** stresses agents under controllable, extreme context growth ([arXiv 2602.07962](https://arxiv.org/pdf/2602.07962)).
- **RULER** measures *effective* (vs. claimed) context length across task types ([arXiv 2404.06654](https://arxiv.org/abs/2404.06654)); **LongBench v2** covers realistic long-context multitasking ([arXiv 2412.15204](https://arxiv.org/abs/2412.15204)).
- **AgentSwing** evaluates adaptive context routing on long-horizon web tasks ([arXiv 2603.27490](https://arxiv.org/pdf/2603.27490)).
- **Operational KPIs:** KV-cache hit rate (§2), tokens-per-task by source, compaction frequency and information-loss rate, and context-attributable failure share in trace review ([09](09-evaluation-observability.md), [13 §6](13-agent-evaluation.md)).

## 9. Where this fits in the platform

The context manager lives in the harness ([03](03-agent-harness.md)); its *select* stage is fed by RAG ([02](02-rag-systems.md)) and memory ([16](16-ai-memory-architecture.md)); its *isolate* stage is implemented by orchestration ([05](05-orchestration.md)); its failure modes are policed by guardrails ([06](06-guardrails-reliability.md)); and its decisions are traced and evaluated by the observability spine ([09](09-evaluation-observability.md)). In the flywheel ([19 §3](19-reference-architecture.md)), context assembly is both a *subject* of improvement (evals catch context-attributable failures) and the *medium* of improvement (ACE-style playbook edits).

## 10. Design checklist

- [ ] Context assembly is **explicit pipeline code** — versioned, evaluated, observable — not string concatenation scattered across the codebase.
- [ ] Window layout is **cache-aware**: stable prefix, append-only session log, no churning tokens in the system prompt.
- [ ] **KV-cache hit rate** is tracked as a first-class production metric alongside cost and latency.
- [ ] Every context source has a **per-turn token budget**; nothing enters the window without earning it.
- [ ] Tool exposure is a **loadout decision** per phase — masked or selected, never schema-churned mid-session.
- [ ] Compaction preserves **intent, decisions, and open threads**; its information loss is measured, not assumed.
- [ ] Durable facts are **externalized** to notes/memory; large observations are stored and *referenced*, not inlined.
- [ ] Sub-agent isolation is chosen **per task shape** (read-heavy parallel: yes; decision-dense: single thread), not by default.
- [ ] The four failure modes (poisoning, distraction, confusion, clash) are **named categories in trace review**.
- [ ] Every context-engineering mechanism is **pluggable** — removable when a better model no longer needs it.

→ Continue to [Orchestration](05-orchestration.md).
