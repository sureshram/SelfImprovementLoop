# 14 · AI Memory Architecture — Giving a Stateless Reasoner a Past

> [04 §1](04-orchestration.md) introduced memory as one of orchestration's four jobs and sketched the working/episodic/semantic/procedural split. This document is the deep dive: the taxonomies underneath that split, how production systems actually implement each memory type (OS-style paging, temporal knowledge graphs, note-graph consolidation, extract-and-score pipelines), what breaks when memory is wrong, and how the field measures whether a memory system works at all. Memory is what turns "a model that answers well" into "an agent that knows you, remembers what it tried, and doesn't repeat its mistakes."

Related: [Orchestration](04-orchestration.md) · [Research Foundations](01-research-foundations.md) · [RAG Systems](02-rag-systems.md) · [Platform Services](15-platform-services.md) · [Reference Architecture](16-reference-architecture.md)

---

## 1. Why memory is a first-class system, not a feature

A frontier model is a stateless function: same weights, same forward pass, no persistence between calls ([00 §1](00-overview.md)). Left alone, every session starts from zero — the agent re-asks preferences it was already told, re-derives facts it already learned, and re-tries strategies that already failed. Two separate, if related, engineering problems create the need for memory:

1. **The context window is finite and degrades before it fills** — "context rot" ([01 §2](01-research-foundations.md)) means even a window that *could* hold everything shouldn't. Memory is the mechanism for keeping the window small while keeping the agent informed.
2. **Sessions are not the unit of continuity users or operators want.** A support agent that forgets a customer's billing history the moment the chat window closes is not "stateless" in a neutral sense — it is broken. Continuity has to be engineered in, because it does not fall out of a bigger context window ([Memory in the Age of AI Agents, arXiv 2512.13564](https://arxiv.org/pdf/2512.13564)).

Stanford's 2026 review of production agent limits names **memory** as one of exactly four hard constraints on deployed agents — alongside reliability, interoperability, and efficiency — because context length "is still not enough to remember all the details needed to execute many multistep tasks, especially across different sessions" ([Agent interoperability & limits, 2026](https://conectia.pro/en/blog/ai-agents-mcp-interoperability-wall-2026)).

## 2. Types of memory: three taxonomies that agree more than they disagree

### 2.1 The cognitive-science-derived taxonomy (CoALA)

The field converged on borrowing human memory categories almost verbatim. **CoALA** (Cognitive Architectures for Language Agents — Princeton/CMU, [arXiv 2309.02427](https://arxiv.org/abs/2309.02427)) is the canonical reference: it formalizes the split into **working memory** (the active context), **episodic memory** (instance-specific records of what happened, context-preserved), **semantic memory** (abstracted, generalized facts), and **procedural memory** (skills and code) — and this four-way split has held up as the dominant convention through 2026 ([From Human Memory to AI Memory, arXiv 2504.15965](https://arxiv.org/pdf/2504.15965)).

```mermaid
flowchart TB
    subgraph STM["Working memory — in-context, ephemeral"]
        Work["Current task · recent turns ·<br/>active tool observations"]
    end
    subgraph LTM["Long-term memory — persistent store"]
        Epi["Episodic<br/>what happened, when<br/>(traces, past sessions)"]
        Sem["Semantic<br/>facts, entities, preferences<br/>(profile, world knowledge)"]
        Proc["Procedural<br/>how-to, skills<br/>(playbooks, learned tools)"]
    end
    Work -->|distill at session end| Epi
    Work -->|extract & generalize| Sem
    Work -->|promote validated strategy| Proc
    Epi -->|retrieve by recency/similarity| Work
    Sem -->|retrieve by relevance| Work
    Proc -->|select applicable skill| Work
    Epi -.consolidate.-> Sem
```

| Type | Holds | Solves | Typical store |
|------|-------|--------|----------------|
| **Working (STM)** | Current task, recent turns, live observations | The immediate reasoning substrate | The context window itself |
| **Episodic (LTM)** | Timestamped records of past interactions/runs | "What did we already try / discuss?" | Event log, vector store keyed by session |
| **Semantic (LTM)** | Facts, entities, user preferences, domain knowledge | "What do I know that's true?" | Vector DB, knowledge graph, key-value profile |
| **Procedural (LTM)** | Playbooks, validated tool strategies, skills | "How do I do this well?" | Versioned playbook store (ACE-style, [01 §1.2](01-research-foundations.md)) |

### 2.2 The mechanism-oriented taxonomy

A 2026 survey covering work from 2022 through early 2026 argues the *content* taxonomy above (what memory holds) is only half the picture, and formalizes agent memory as a **write → manage → read loop** tightly coupled with perception and action, adding a second axis of **how** memory is mechanized ([Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers, arXiv 2603.07670](https://arxiv.org/html/2603.07670v1)):

| Mechanism family | How it works | Representative systems |
|---|---|---|
| **Context-resident compression** | Summarize/compress history to fit the window | Rolling summarization, compaction ([01 §3.2](01-research-foundations.md)) |
| **Retrieval-augmented stores** | Externalize memory, retrieve on demand | Mem0, most vector-backed systems |
| **Reflective self-improvement** | Agent critiques its own history to extract lessons | Reflexion-style loops, ACE playbooks |
| **Hierarchical virtual context** | OS-style paging between memory tiers | MemGPT / Letta |
| **Policy-learned management** | A learned controller decides what to keep/evict | Emerging; see [§6](14-ai-memory-architecture.md) |

An earlier and still-cited survey ([A Survey on the Memory Mechanism of LLM-based Agents, arXiv 2404.13501](https://arxiv.org/abs/2404.13501)) organizes the same space around memory **sources, forms, and operations** — the terminology differs but the shape doesn't: every system has to decide *what* gets written, *where* it lives, and *how* it comes back.

### 2.3 Memory vs. RAG: a distinction the field keeps re-litigating

Memory and retrieval-augmented generation look identical at the API level (embed → store → retrieve) but solve different problems, and conflating them is a recurring production mistake:

- **RAG** retrieves from a large, externally-maintained, largely static corpus for a *single task invocation* — "what does the documentation say?" ([RAG Systems, 02](02-rag-systems.md)).
- **Memory** evolves over *multi-turn, multi-session interaction* with one user/agent pair — "what have we already established?" ([RAG vs Memory for AI Agents](https://memorilabs.ai/blog/rag-vs-memory-for-ai-agents/), [Agent Memory vs RAG](https://vectorize.io/articles/agent-memory-vs-rag)).

Using RAG *as* memory (embedding every past turn and retrieving top-k) is a common anti-pattern: it returns "a grab bag of vaguely related conversation fragments — with no concept of time, no understanding of how the situation evolved" ([RAG vs. Memory, Mem0](https://mem0.ai/blog/rag-vs-ai-memory)). The field's 2026 convergence point is a **hybrid**: factual long-term memory (who the user is, what's true) *plus* working short-term context *plus* RAG for corpus lookup — three different retrieval problems, one architecture ([Vector Databases vs. Graph RAG for Agent Memory](https://machinelearningmastery.com/vector-databases-vs-graph-rag-for-agent-memory-when-to-use-which/)).

## 3. Architectures: four ways production systems actually build this

### 3.1 OS-inspired paging — MemGPT / Letta

**MemGPT** ("Towards LLMs as Operating Systems," Packer et al.) treats the context window as physical RAM and external storage as disk, borrowing **virtual memory paging** directly from operating-system design ([MemGPT paper walkthrough](https://www.leoniemonigatti.com/papers/memgpt.html)). **Letta** (the project's successor name) is the production runtime built on the idea:

```mermaid
flowchart LR
    subgraph Core["Core memory — always in-context"]
        Persona["Agent persona"]
        Human["User block"]
    end
    subgraph Recall["Recall memory — searchable history"]
        Hist["Full conversation log"]
    end
    subgraph Archival["Archival memory — vector storage"]
        Vec["Long-term facts, documents"]
    end
    Core <-->|self-editing tool calls| LLM["Agent reasoning"]
    LLM -->|page out| Recall
    LLM -->|page out| Archival
    Recall -->|page in on search| Core
    Archival -->|page in on retrieval| Core
```

The distinguishing feature: the agent manages its **own** memory via function calling — it decides what to page in/out, rather than a fixed external policy doing it for them ("self-editing memory," [Letta memory models deep dive](https://medium.com/@piyush.jhamb4u/stateful-ai-agents-a-deep-dive-into-letta-memgpt-memory-models-a2ffc01a7ea1)).

### 3.2 Temporal knowledge graphs — Zep / Graphiti

**Zep**'s core engine, **Graphiti**, builds a knowledge graph rather than a flat vector store, with three subgraphs — episode, semantic-entity, and community — deliberately mirroring the episodic/semantic split from §2.1 ([Zep: A Temporal Knowledge Graph Architecture for Agent Memory, arXiv 2501.13956](https://arxiv.org/abs/2501.13956)):

```mermaid
flowchart TB
    subgraph Ep["Episode subgraph"]
        Raw["Raw messages/text/JSON<br/>(non-lossy)"]
    end
    subgraph Se["Semantic entity subgraph"]
        Ent["Entities & relationships<br/>extracted from episodes"]
    end
    subgraph Co["Community subgraph"]
        Comm["Clusters of related entities<br/>(higher-level summaries)"]
    end
    Raw -->|extract| Ent
    Ent -->|cluster| Comm
    Ent -.bi-temporal edges<br/>t_valid / t_invalid.-> Ent
```

The key mechanism is a **bi-temporal model**: every edge tracks both when an event occurred and when it was ingested, and facts are **invalidated, not deleted**, when information changes — so the system can answer "what's true now" *and* "what was true at time T." On the LongMemEval benchmark ([§5](14-ai-memory-architecture.md)), this bought Zep up to **18.5% higher accuracy and 90% lower latency** than naive full-context baselines ([Zep paper](https://arxiv.org/html/2501.13956v1)). **Graphiti** is open-sourced separately as a general-purpose real-time knowledge-graph library ([GitHub: getzep/graphiti](https://github.com/getzep/graphiti)).

### 3.3 Extraction-and-scoring pipelines — Mem0

**Mem0** takes the leanest approach: an LLM extracts salient facts from each conversation turn and a routing controller classifies each as **ADD / UPDATE / DELETE / NOOP** against the existing store, which is a plain vector (or vector+graph, "Mem0g") database — no bespoke runtime required ([Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory, arXiv 2504.19413](https://arxiv.org/abs/2504.19413)). On the LoCoMo benchmark it reports **91% lower p95 latency and >90% token-cost savings** versus stuffing full history into context, while outperforming compared memory systems across single-hop, multi-hop, temporal, and open-domain question categories.

### 3.4 Self-organizing note graphs — A-MEM

**A-MEM** applies the **Zettelkasten** method (a note-taking system built on atomic, densely cross-linked notes) to agent memory: each new memory note gets an autonomously generated contextual description and is linked to related existing notes based on shared attributes, with the graph structure **evolving** as new experience arrives rather than being fixed at design time ([A-MEM: Agentic Memory for LLM Agents, arXiv 2502.12110](https://arxiv.org/abs/2502.12110)). The pitch is adaptability: systems with static, predetermined memory operations (fixed schemas, fixed retrieval rules) don't generalize across task types as well as one that restructures itself.

### 3.5 Trade-off summary

| System | Core mechanism | Storage | Standout property | Cost |
|---|---|---|---|---|
| **MemGPT / Letta** | OS-style paging, self-editing | Tiered (core/recall/archival) | Agent controls its own memory | Requires running the Letta runtime |
| **Zep / Graphiti** | Bi-temporal knowledge graph | Graph DB | "What was true when" temporal queries | Graph-query complexity |
| **Mem0** | LLM extraction + ADD/UPDATE/DELETE/NOOP | Vector (+ optional graph) | Lowest latency/cost overhead | Less structure than a graph |
| **A-MEM** | Zettelkasten note-linking | Graph of notes | Self-organizing, no fixed schema | Link-maintenance overhead as memory grows |
| **Cognee** | Hybrid graph+vector "cognify" pipeline | Graph + vector + relational | 14 retrieval modes, self-hosted, `remember/recall/improve/forget` API | Operational surface of running a full pipeline |

**Cognee** is worth calling out separately as the leading fully open-source, self-hostable option: it builds a persistent knowledge graph automatically and exposes memory as a first-class API (`remember`, `recall`, `improve`, `forget`) with first-party integrations into Claude Code, Cursor, and LangGraph ([Cognee 1.0 announcement](https://www.cognee.ai/blog/cognee-news/cognee-1-0-announcement), [Cognee architecture](https://www.cognee.ai/blog/fundamentals/how-cognee-builds-ai-memory)).

## 4. Framework and platform landscape

### 4.1 Framework-native memory (build-it-yourself layer)

**LangGraph/LangMem** separates the two timescales explicitly: **short-term memory** is thread-scoped checkpointing (the same mechanism that gives crash recovery, [04 §2](04-orchestration.md)), while **long-term memory** lives in a namespaced store (JSON documents under `namespace/key`, analogous to folders/files) that survives across threads ([LangGraph memory concepts](https://docs.langchain.com/oss/python/concepts/memory)). **LangMem** adds memory *managers* on top: LLM-driven extraction of new memories, updating/removing outdated ones, and consolidating/generalizing from accumulated conversation ([LangMem SDK launch](https://www.langchain.com/blog/langmem-sdk-launch)).

### 4.2 Commercial, product-level memory

| Product | Mechanism | Notable design choice |
|---|---|---|
| **ChatGPT memory** | Silent background synthesis of facts from prior chats | Incorporates memory into responses **without** telling the user it did so |
| **Claude memory** | Three distinct surfaces at different layers | See below — explicit, tiered by product surface |
| **Gemini Memory Bank** (Enterprise Agent Platform) | Dynamically generated long-term memories + "Memory Profiles" | Built for multi-day autonomous agent runs, not just chat |

Anthropic's approach is architecturally the most instructive because it treats memory as **three separate mechanisms at three separate layers**, not one feature ([Claude Memory 2026 guide](https://lumichats.com/blog/claude-memory-2026-complete-guide-how-to-use)):

1. **Claude.ai consumer memory** — synthesizes facts from prior conversations, product-level, opaque storage.
2. **The `memory` tool (API/Agent SDK)** — a client-side tool exposing a **file-style `/memories` directory** that Claude itself reads and writes via ordinary tool calls; the *application* owns the storage backend, Claude only issues file operations ([Memory tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)). Paired with **context editing** (auto-clearing stale tool results as the window fills), Anthropic reports **84% token savings and a 39% performance improvement** on a 100-turn benchmark task ([Advanced tool use announcement](https://www.anthropic.com/engineering/advanced-tool-use)).
3. **Claude Code's auto-memory + `CLAUDE.md`** — plain markdown on disk, git-visible, human-readable project memory (the mechanism this very dossier session uses).

A load-bearing transparency difference: **Claude tells the user when a memory is being used; ChatGPT does not** ("AI that remembers" comparison, [Notebookcheck, 2026](https://www.notebookcheck.net/AI-that-remembers-ChatGPT-Gemini-and-Claude-compared.1336513.0.html)) — a design choice with direct consequences for the trust and auditability concerns in [§6](14-ai-memory-architecture.md).

### 4.3 Interoperability: memory meets MCP

Memory stores are increasingly exposed as **MCP servers** rather than bespoke SDKs, letting any MCP-speaking agent (Claude Code, Cursor, custom harnesses) read/write the same memory store through the extension fabric ([06](06-extension-layer.md)) instead of a proprietary API — Cognee, for instance, ships as an MCP-connectable service ([MCP & agent interoperability, 2026](https://orca.security/resources/blog/bringing-memory-to-ai-mcp-a2a-agent-context-protocols/)). This is the same "one fabric for new capabilities" principle from [00 §3](00-overview.md) applied to memory specifically: a memory backend change should not require rewriting every agent that reads from it.

## 5. Consolidation and forgetting

Unbounded accumulation is itself a failure mode: an ever-growing memory store degrades retrieval precision, inflates cost, and — per §6 — expands the attack surface. Production systems borrow directly from sleep-consolidation neuroscience:

- **Time-based decay** — assign each memory a recency score that decays (commonly a Weibull-style decay function) so stale, low-access memories naturally sink in retrieval ranking ([Memory consolidation techniques](https://apxml.com/courses/agentic-llm-memory-architectures/chapter-3-designing-memory-systems/memory-consolidation-summarization)).
- **Sleep-phase consolidation** — periodically (not on every write) merge related episodic memories into generalized semantic ones, mirroring hippocampal replay ([SCM: Sleep-Consolidated Memory, arXiv 2604.20943](https://arxiv.org/html/2604.20943v1), [Human-Inspired Memory Architecture, arXiv 2605.08538](https://arxiv.org/html/2605.08538)).
- **Reconsolidation on retrieval** — a memory that's retrieved and used gets reinforced/updated, echoing use-strengthens-recall.
- **Deliberate/intentional forgetting** — actively discarding noise is treated as a *feature*: it reduces memory bloat, limits retention exposure, and improves relevance, not merely a cost-saving shortcut ([FadeMem: Biologically-Inspired Forgetting, arXiv 2601.18642](https://arxiv.org/html/2601.18642)).

> **Design note.** Treat forgetting as a governed operation with its own audit trail, not silent deletion — the same "every change is evaluated" principle from [00 §3](00-overview.md) tenet 6 applies to memory *removal*, not just memory addition.

## 6. Risks, challenges, and how they're currently addressed

```mermaid
flowchart LR
    subgraph Risks["Risks across the memory lifecycle"]
        Poison["Memory poisoning<br/>(write-time)"]
        Stale["Staleness / contradiction<br/>(persistence-time)"]
        Leak["Cross-user / PII leakage<br/>(read-time)"]
        Scale["Retrieval precision decay<br/>at scale (read-time)"]
        Eval["Hard to evaluate<br/>(no ground truth over time)"]
    end
    subgraph Mitigations["Current mitigations"]
        Prov["Provenance-tagged writes,<br/>origin-bound authority"]
        Tenant["Per-tenant/user segmentation"]
        TTL["Expiry windows,<br/>governed forgetting"]
        Bench["Temporal/multi-hop<br/>benchmarks (§7)"]
    end
    Poison --> Prov
    Leak --> Tenant
    Stale --> TTL
    Scale --> Bench
    Eval --> Bench
```

### 6.1 Memory poisoning — the headline risk

An adversary injects seemingly harmless content that later steers agent behavior; because the poisoned record sits in *persistent* memory, the attack and its effect are **temporally decoupled** — "someone can plant an instruction today that the AI follows months later" ([AI Memory Problem 2026](https://www.mayhemcode.com/2026/07/ai-memory-problem-2026-risks-in-chatgpt.html)). This is distinct from ordinary prompt injection precisely because it survives past the session where the injection occurred, and it does not require direct access to the memory store — untrusted content from web pages, documents, or tool outputs can enter memory silently and later cross session, role, or even user boundaries in multi-agent/shared-state systems ([From Untrusted Input to Trusted Memory, arXiv 2606.04329](https://arxiv.org/html/2606.04329v1)).

Documented attack success rates against real memory-backed agent deployments (including systems built on Gemini, Azure, and Bedrock) have reached **80%, 95%, and in one case 99.8%** ([Survey on Long-Term Memory Security, arXiv 2604.16548](https://arxiv.org/pdf/2604.16548)). The severity is now formally recognized: OWASP's **2026 Agentic AI Top 10** added **ASI06 — Memory & Context Poisoning** as a distinct category, precisely because the controls that stop prompt injection (input moderation, output filtering, session-bounded monitoring) don't catch a persistent-state attack ([OWASP Top 10 for Agentic Applications, 2026](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)).

**Current mitigations:**
- **Origin-bound, non-malleable authority** — cryptographically tie each memory write to its originating principal so a later read can verify who/what asserted it, with machine-checked guarantees rather than best-effort tagging ([Securing LLM-Agent Long-Term Memory Against Poisoning, arXiv 2606.24322](https://arxiv.org/pdf/2606.24322)).
- **Provenance metadata on every write** plus **tenancy separation** plus **deliberate forgetting/expiry windows** for unverified data ([ASI06 mitigation guidance](https://www.redcaller.com/docs/owasp-agentic-top-10/memory-and-context-poisoning)).
- **Governance frameworks** that treat memory evolution as a controlled process with stability/safety invariants rather than free-form self-editing — e.g., the **Stability and Safety Governed Memory (SSGM)** framework ([arXiv 2603.11768](https://arxiv.org/pdf/2603.11768)).

### 6.2 Staleness, contradiction, and drift

Facts change ("I moved to Seattle") but naive memory stores either never update (stale) or silently overwrite (losing the ability to answer "what did we believe *then*"). Bi-temporal modeling (§3.2) is the most mature answer: invalidate, don't delete, and track ingestion time separately from event time.

### 6.3 Cross-user / cross-session leakage and privacy

Shared memory stores in multi-tenant deployments risk one user's facts surfacing in another's session — a blast-radius concern that compounds the multi-tenancy problem already covered at the platform-services layer ([15 §5](15-platform-services.md)). Information-theoretic approaches to bounding what a sequential multi-agent system can leak are an active research direction ([Information-Theoretic Privacy Control, arXiv 2603.05520](https://arxiv.org/pdf/2603.05520)), and the practical baseline mitigation is unglamorous but effective: **segment memory per tenant/user as a hard boundary**, not a soft filter applied at read time.

### 6.4 Retrieval precision decay at scale

As memory stores grow, naive similarity retrieval increasingly surfaces plausible-but-wrong matches — the same "needle in a haystack" problem RAG has, but compounded because agent memory keeps growing indefinitely rather than being a fixed corpus. Hierarchical/tiered retrieval (Letta's core/recall/archival, §3.1) and graph-constrained retrieval (Zep/A-MEM, §3.2/3.4) both exist specifically to keep the *searched* set small and relevant rather than flat-scanning an ever-larger vector index.

### 6.5 Evaluation is inherently hard

Unlike a static QA benchmark, memory correctness is a moving target: the "right" answer depends on *when* you ask and *what the agent was told and by whom*. This is why memory benchmarks (§7) had to invent their own methodology — sustained multi-session interaction logs with embedded, dated ground truth — rather than reusing standard QA eval harnesses.

## 7. Datasets and benchmarks

| Benchmark | Tests | Scale | Key finding | Source |
|---|---|---|---|---|
| **LoCoMo** | Single-hop, multi-hop, temporal, open-domain QA over very long dialogues | 50 conversations, up to 35 sessions, ~300 turns avg, ~200 QA pairs each | Standard baseline for episodic-memory recall at conversational scale | [ACL 2024](https://aclanthology.org/2024.acl-long.747/), [project page](https://snap-research.github.io/locomo/) |
| **LongMemEval** | Information extraction, multi-session reasoning, temporal reasoning, knowledge updates, **abstention** | 500 questions over ~115K-token chat histories (LongMemEval-S) | Commercial assistants and long-context LLMs show a **~30% accuracy drop** sustaining memory across long interaction | [arXiv 2410.10813](https://arxiv.org/abs/2410.10813), ICLR 2025 |
| **LongMemEval-V2** | Extends toward "experienced colleague" style task-embedded memory, not just QA recall | — | Pushes evaluation toward realistic task assistance, not just fact lookup | [arXiv 2605.12493](https://arxiv.org/html/2605.12493v1) |
| **MemoryCD** | Long-context user memory for lifelong, **cross-domain** personalization | — | Tests whether memory generalizes across task domains, not just within one | [arXiv 2603.25973](https://arxiv.org/pdf/2603.25973) |
| **MemoryRewardBench** | Reward-model quality for judging long-term memory management decisions | — | Targets the *judge*, not just the memory system — evaluating evaluators | [arXiv 2601.11969](https://arxiv.org/pdf/2601.11969) |

**Abstention** — knowing when *not* to claim a memory — is worth calling out specifically: LongMemEval treats it as a scored capability precisely because confidently hallucinating a false memory is worse than admitting uncertainty, mirroring the provenance/groundedness concerns already covered for RAG ([10 §3](10-rag-evaluation.md)).

## 8. Where this fits in the platform blueprint

Memory is not a bolt-on service — it's the persistent half of the Data Plane ([16 §1](16-reference-architecture.md)), sitting alongside the checkpoint/event store and feeding the context manager every turn:

```mermaid
flowchart TB
    Loop["PEV loop controller<br/>(03)"] --> Ctx["Context manager<br/>(assembly · compaction, 01 §3.2)"]
    Ctx <--> Mem["Tiered memory<br/>working · episodic · semantic · procedural"]
    Ctx --> RAG["RAG — corpus retrieval<br/>(02)"]
    Mem <--> Store[("Memory store(s)<br/>vector + graph + KV")]
    Mem -.consolidation.-> Cons["Consolidation/forgetting job<br/>(§5)"]
    Mem -.provenance.-> Gov["Data governance<br/>(15 §10)"]
    Mem -.tenant-scoped.-> Tenant["Multi-tenancy boundary<br/>(15 §5)"]
    Runtime["Agent runtime"] -.MCP memory server.-> MCP["Extension fabric<br/>(06)"]
    MCP --> Mem
```

Build-order placement: memory belongs in **Phase 2 (Scale)** of the roadmap ([16 §5](16-reference-architecture.md)) alongside tiered memory's first mention in orchestration — but the **governance controls** from §6 (provenance tagging, tenant segmentation, forgetting windows) should land no later than **Phase 3**, when the platform first serves multiple tenants, not retrofitted after an incident.

## 9. Design checklist

- [ ] Memory is explicitly **tiered** (working/episodic/semantic/procedural) with distinct read and write paths — not one flat vector store doing every job.
- [ ] Memory and RAG are **architecturally separate** even if they share infrastructure; don't use similarity search over chat history as a substitute for real memory.
- [ ] Every memory write carries **provenance** (who/what asserted it, when) sufficient to support later revocation or audit.
- [ ] Memory is **tenant/user segmented** as a hard boundary, not a query-time filter.
- [ ] **Consolidation and forgetting** are governed, evaluated operations — not silent background deletion.
- [ ] Facts that change over time use **bi-temporal or invalidate-don't-delete** semantics where "what did we believe then" matters.
- [ ] The system is evaluated against **temporal, multi-hop, and abstention** test cases, not just single-turn recall.
- [ ] Memory is exposed through the **same extension fabric** ([06](06-extension-layer.md)) as other capabilities, so backend changes don't require rewriting every calling agent.

→ Continue to [Platform Services](15-platform-services.md) for the production ring, or the capstone: [Reference Architecture](16-reference-architecture.md) · sources indexed in the [Bibliography](18-bibliography.md).
