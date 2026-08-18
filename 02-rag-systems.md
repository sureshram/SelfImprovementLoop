# 02 · RAG Systems — Retrieval-Augmented Generation, from First Principles to the 2026 Industry

> **TL;DR.** A RAG system lets a language model **look things up before it answers** — it retrieves relevant documents from an external knowledge store and generates a response *grounded in* what it found. It solves hallucination, stale knowledge, and the "model has never seen my private data" problem far more cheaply than fine-tuning. It works through two pipelines (index the knowledge; retrieve + generate at query time), fails most often at the **retrieval step and the input data**, is fixed with hybrid retrieval, reranking, self-checking loops, and evaluation gates, and is served by a mature 2026 ecosystem: open-source frameworks (LangChain, LlamaIndex, Haystack), vector databases (pgvector, Qdrant, Weaviate, Milvus vs managed Pinecone), and enterprise platforms (Glean, Squirro, hyperscaler RAG stacks).

Related: [Research Foundations](01-research-foundations.md) (context engineering is RAG's sibling discipline) · [Orchestration](05-orchestration.md) (semantic memory *is* internal RAG) · [AI Memory Architecture](16-ai-memory-architecture.md) (why memory and RAG are not the same problem, §2.3 there) · [Extension Layer](08-extension-layer.md) (retrieval as a capability) · [Evaluation & Observability](09-evaluation-observability.md)

---

## 1. What is a RAG system?

**Retrieval-Augmented Generation (RAG)** is an architecture that pairs a language model with a **retriever** over an external knowledge store. Instead of answering only from what's frozen in its weights (*parametric knowledge*), the model first fetches relevant passages (*non-parametric knowledge*) and conditions its answer on them. The idea was introduced by [Lewis et al., 2020 (arXiv 2005.11401)](https://arxiv.org/abs/2005.11401); by 2026 it is the default way to connect LLMs to knowledge they weren't trained on ([Engineering the RAG Stack, arXiv 2601.05264](https://arxiv.org/abs/2601.05264)).

A useful mental model: **the model is the reasoner, the retriever is its library card.** The library (your document store) can be updated any time without touching the model.

RAG has evolved through five recognizable generations ([Agentic RAG survey, arXiv 2501.09136](https://arxiv.org/abs/2501.09136)):

```mermaid
flowchart LR
    N["Naive RAG<br/>retrieve top-k → stuff into<br/>prompt → generate"] --> A["Advanced RAG<br/>+ query rewriting<br/>+ reranking + hybrid search"]
    A --> M["Modular RAG<br/>swappable retrieval/memory/<br/>routing modules"]
    M --> G["GraphRAG<br/>knowledge-graph index;<br/>multi-hop & global questions"]
    G --> AG["Agentic RAG<br/>an agent loop decides when,<br/>what & how to retrieve"]
```

- **Naive RAG** — embed the query, fetch the *k* most similar chunks, paste them into the prompt. Works surprisingly often; fails on anything multi-step.
- **Advanced RAG** — adds pre-retrieval query transformation and post-retrieval reranking/filtering.
- **Modular RAG** — decomposes the pipeline into swappable modules (retrievers, memory, routing, fusion).
- **GraphRAG** — indexes the corpus as a **knowledge graph** (entities + relationships) so the system can answer relationship-heavy and corpus-global questions that similarity search misses ([graph-based RAG survey, arXiv 2504.10499](https://arxiv.org/abs/2504.10499)).
- **Agentic RAG** — embeds retrieval inside an **agent loop** with reflection, planning, and tool use: the agent decides *whether* to retrieve, *what* to query, *which* source to use, and *whether the evidence is sufficient* — iterating until it is ([arXiv 2501.09136](https://arxiv.org/abs/2501.09136)). The 2026 SoK formalizes this loop as a finite-horizon POMDP and gives the field its taxonomy ([SoK: Agentic RAG, arXiv 2603.07379](https://arxiv.org/abs/2603.07379)). This is where RAG meets the harness loop of [03](03-agent-harness.md).

## 2. What problem does it solve?

Four problems, all stemming from the same root — a model's weights are a **frozen, lossy snapshot** of its training data:

1. **Hallucination.** When the model lacks the fact, it generates a plausible-sounding one. Grounding generation in retrieved evidence is the primary mitigation ([RAG for NLP survey, arXiv 2407.13193](https://arxiv.org/abs/2407.13193)).
2. **Staleness.** Training has a cutoff; the world doesn't. A retrieval index can be updated hourly.
3. **Private & domain data.** The model has never seen your contracts, tickets, or protocols. RAG connects them without training on them (an important data-governance property — the data stays in your store).
4. **Verifiability.** Because answers cite retrieved passages, users can check *why* the system said what it said — mandatory in regulated domains ([Squirro, state of RAG 2026](https://squirro.com/squirro-blog/state-of-rag-genai)).

**Why not just fine-tune, or use a huge context window?**

| Approach                                 | Best for                                     | Weakness                                                                                                                    |
| ---------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Fine-tuning**                          | Teaching *style, format, skills*             | Expensive to refresh; bakes data into weights (governance risk); still hallucinates facts                                   |
| **Long context** ("stuff everything in") | Small, stable corpora                        | Cost/latency scale with tokens; **context rot** — recall degrades as the window fills ([01 §3](01-research-foundations.md)) |
| **RAG**                                  | Large, changing, access-controlled knowledge | Adds moving parts (this doc's §4)                                                                                           |

In practice the three combine: fine-tune for behavior, RAG for knowledge, and keep the context window for *working* state. RAG is also not only an app pattern — inside the platform, the **semantic memory tier is internal RAG** over the agent's own accumulated knowledge ([05 §1](05-orchestration.md)).

## 3. Components — and how they work

Every RAG system is two pipelines that share one store ([arXiv 2601.05264](https://arxiv.org/abs/2601.05264)):

```mermaid
flowchart TB
    subgraph IDX["Indexing pipeline (offline / continuous)"]
        Src["Sources<br/>docs · wikis · DBs · tickets"] --> Parse["Parse & clean"]
        Parse --> Chunk["Chunk<br/>(split into retrieval units)"]
        Chunk --> Embed["Embed<br/>(text → vector)"]
        Embed --> Store[("Vector / hybrid store<br/>+ metadata, optionally a graph")]
    end
    subgraph QRY["Query pipeline (online, per request)"]
        Q["User question"] --> XForm["Query transform<br/>rewrite · decompose · route"]
        XForm --> Ret["Retrieve<br/>dense + sparse (hybrid)"]
        Store --> Ret
        Ret --> Rank["Rerank & filter<br/>(cross-encoder)"]
        Rank --> Asm["Context assembly<br/>order · dedupe · budget"]
        Asm --> Gen["Grounded generation<br/>+ citations"]
    end
```

**Indexing pipeline** (build the library):

- **Parsing/cleaning** — extract usable text from PDFs, HTML, tables. Unglamorous, decisive: bad extraction poisons everything downstream.
- **Chunking** — split documents into retrieval units (typically a few hundred tokens). Too small loses context; too large buries the answer in noise. Structure-aware chunking (respect headings, paragraphs) beats fixed-size splits.
- **Embedding** — a model maps each chunk to a vector such that *semantically similar text lands nearby*. This is what lets "How do I reset my password?" match a chunk that never contains the word "reset."
- **Storage** — a vector database indexes those vectors for fast approximate nearest-neighbor search, alongside metadata (source, date, permissions) for filtering. GraphRAG additionally extracts an entity-relationship graph at this stage.

> **Multimodal note.** 2026 pipelines increasingly index more than prose: tables, charts, screenshots, and diagrams get their own extraction path (vision-model captioning or multimodal embeddings) so that "what did Q3 revenue look like?" can retrieve a chart, not just the paragraph next to it. The pipeline shape is unchanged — parse → chunk → embed → store — but each stage grows a per-modality variant.

**Query pipeline** (answer one question):

```mermaid
sequenceDiagram
    actor U as User
    participant R as Retriever
    participant RR as Reranker
    participant L as LLM
    U->>R: "What's our refund policy for EU customers?"
    R->>R: hybrid search (semantic + keyword)
    R-->>RR: top-50 candidate chunks
    RR-->>L: top-5 best chunks (cross-encoder scored)
    L->>L: generate answer grounded in chunks
    L-->>U: answer + citations to source passages
```

- **Query transformation** — rewrite vague questions, decompose multi-part ones, route to the right index.
- **Hybrid retrieval** — **dense** (vector similarity, catches meaning) plus **sparse** (BM25 keyword match, catches exact terms like part numbers and statute names). Hybrid is the 2026 production baseline because each catches what the other misses ([enterprise RAG patterns](https://www.synvestable.com/enterprise-rag.html)).
- **Reranking** — a **cross-encoder** reads query and chunk *together* (more accurate than comparing two precomputed vectors) and reorders candidates. Cheap accuracy win: retrieve wide (top-50), rerank to narrow (top-5).
- **Context assembly** — order, dedupe, and budget the chunks entering the prompt; this is [context engineering](01-research-foundations.md) applied to retrieval.
- **Grounded generation** — the model is instructed to answer *from the provided context* and cite it.

**Agentic RAG** wraps this query pipeline in the same Plan-Execute-Verify loop the harness uses ([03](03-agent-harness.md)): plan what to look up → retrieve → *verify the evidence is sufficient* → retrieve again or answer. A-RAG shows the scaling version: hierarchical retrieval interfaces the agent calls at different granularities ([arXiv 2602.03442](https://arxiv.org/abs/2602.03442)).

## 4. Risks, challenges, limitations

The failure surface is best organized by pipeline stage:

```mermaid
flowchart TB
    subgraph SI["Indexing-stage failures"]
        D1["Bad parsing / dirty data<br/>(practitioner rule of thumb:<br/>~80% of failures start here)"]
        D2["Chunking splits facts<br/>from their context"]
        D3["Stale index — world moved,<br/>embeddings didn't"]
    end
    subgraph SR["Retrieval-stage failures"]
        R1["Missed relevant docs<br/>(vocabulary/semantic gap)"]
        R2["Noisy/irrelevant chunks<br/>retrieved with high confidence"]
        R3["Lost in the middle —<br/>right chunk present, ignored"]
    end
    subgraph SG["Generation-stage failures"]
        G1["Hallucination despite retrieval —<br/>model overrides or extrapolates"]
        G2["Sycophancy — agrees with<br/>wrong retrieved content"]
        G3["GraphRAG linearization —<br/>graph flattened to text, misread"]
    end
    subgraph SS["Security & ops"]
        S1["Prompt injection via<br/>retrieved documents"]
        S2["Data leakage across<br/>permission boundaries"]
        S3["Cost & latency per query"]
    end
```

The load-bearing findings:

- **Retrieval is the most frequent failure point.** Noise in retrieval results or missing relevant content drastically degrades the final answer — the generator can't be better than its evidence ([RAG for NLP survey, arXiv 2407.13193](https://arxiv.org/abs/2407.13193)).
- **Input data quality dominates.** A widely-repeated 2026 practitioner rule of thumb attributes ~80% of RAG failures to input data quality rather than framework choice ([open-source RAG stack review, 2026](https://webscraft.org/blog/naykraschi-opensource-instrumenti-dlya-ragsistem?lang=en)) — treat the number as folklore, but the direction is well supported: chunking and parsing are where accuracy is won or lost.
- **Retrieval ≠ use.** Even with the right chunk in context, models under-attend to the middle of long contexts — the same *lost-in-the-middle* effect behind context rot ([Liu et al., arXiv 2307.03172](https://arxiv.org/abs/2307.03172); [01 §3](01-research-foundations.md)).
- **Grounding is not a guarantee.** Models hallucinate *despite* retrieval — extrapolating past the evidence, or **sycophantically agreeing** with incorrect retrieved content instead of flagging the conflict ([FVA-RAG, arXiv 2512.07015](https://arxiv.org/abs/2512.07015)).
- **GraphRAG has its own failure mode.** Retrieved subgraphs must be *linearized* into text; transformers lack an inductive bias for relational structure, so the model can misread the graph it was handed — a hallucination class detectable via attention patterns and semantic alignment ([arXiv 2512.09148](https://arxiv.org/abs/2512.09148)).
- **Retrieved content is untrusted input.** A poisoned document in the index becomes a **prompt-injection vector**; permission-unaware retrieval becomes a **data-leakage** channel. Treat retrieval output the way the platform treats any external input ([06 §2](06-guardrails-reliability.md)).
- **Embeddings pin you to a model.** Vectors from different embedding models aren't comparable, so upgrading or switching the embedder means **re-embedding the entire corpus** — a real migration cost (time, compute, dual-index cutover) that is the operational sibling of the stale-index problem and worth planning for on day one.

## 5. How the risks are addressed

Each failure class has a matching mitigation — and the discipline that ties them together is **measure, don't assume**:

| Failure | Mitigation |
|---------|------------|
| Missed / noisy retrieval | **Hybrid retrieval + reranking** (semantic *and* exact-match, then cross-encoder scoring) |
| Vague or multi-hop queries | **Query rewriting & decomposition**; route to the right index |
| Chunking information loss | Structure-aware chunking; parent-document retrieval (retrieve small, feed big) |
| Stale index | Continuous/incremental re-indexing keyed to source updates; freshness metadata the retriever can filter and the agent can check (see §8) |
| Model ignores/overrides evidence | **Self-RAG** — reflection tokens that critique retrieval need and answer support ([Asai et al., arXiv 2310.11511](https://arxiv.org/abs/2310.11511)); faithfulness training on counterfactual data ([Faithfulness-QA, arXiv 2604.25313](https://arxiv.org/abs/2604.25313)) |
| Insufficient evidence | **CRAG** — corrective retrieval when evidence is judged weak ([arXiv 2401.15884](https://arxiv.org/abs/2401.15884)); **FAIR-RAG** — iterative refinement until evidence is adjudicated sufficient ([arXiv 2510.22344](https://arxiv.org/abs/2510.22344)) |
| Sycophantic agreement with bad context | **FVA-RAG** — generate a falsification draft and verify against it ([arXiv 2512.07015](https://arxiv.org/abs/2512.07015)) |
| Multi-hop / relational questions | **GraphRAG** with benchmark-validated reasoning ([GraphRAG-Bench, arXiv 2506.02404](https://arxiv.org/abs/2506.02404)); **agentic RAG** for adaptive multi-step retrieval ([arXiv 2603.07379](https://arxiv.org/abs/2603.07379)) |
| Injection / leakage | Sanitize retrieved content as untrusted input; permission-aware (ACL-filtered) retrieval — RAG's instance of the input guardrail layer ([06 §2](06-guardrails-reliability.md)) |
| Cost & latency | Semantic caching of frequent queries; retrieve wide but *feed narrow* (rerank hard, cap the context budget); smaller/distilled rerankers; route easy queries past retrieval entirely |
| "Is it actually better?" | **Evaluation as the gate** — see below |

The evaluation layer deserves emphasis because it's what makes every other mitigation *verifiable*. **Ragas** established the standard metric quartet (introduced in [Es et al., arXiv 2309.15217](https://arxiv.org/abs/2309.15217); the quartet as standardized since: [Ragas metrics guide, 2026](https://qaskills.sh/blog/ragas-rag-evaluation-metrics-complete-guide)):

- **Faithfulness** — is every claim in the answer supported by the retrieved context?
- **Answer relevance** — does the answer address the question?
- **Context precision** — of what was retrieved, how much was needed?
- **Context recall** — of what was needed, how much was retrieved?

The first two score the generator; the last two score the retriever — so a failing metric tells you *which pipeline stage to fix*. Benchmarks stress specific weaknesses: [MultiHop-RAG (arXiv 2401.15391)](https://arxiv.org/abs/2401.15391) for multi-hop queries, the [CRAG benchmark (Meta KDD Cup, arXiv 2406.04744)](https://arxiv.org/abs/2406.04744) for broad factual QA — *not* the same work as the Corrective RAG mitigation above, despite sharing the acronym — and [GraphRAG-Bench](https://arxiv.org/abs/2506.02404) for graph reasoning. This slots directly into the platform's three-tier eval system ([09 §2](09-evaluation-observability.md)):

```mermaid
flowchart LR
    Eval["Evaluate<br/>faithfulness · relevance ·<br/>context precision/recall"] --> Diag["Diagnose the stage<br/>retriever? reranker?<br/>chunker? generator?"]
    Diag --> Fix["Apply the matching mitigation<br/>(table above)"]
    Fix --> Re["Re-evaluate on the<br/>same dataset"]
    Re -->|regression gate| Eval
    Prod["Production traces<br/>+ user feedback"] --> Eval
```

This is the dossier's flywheel ([19 §3](19-reference-architecture.md)) applied to retrieval: production failures become eval cases, mitigations must pass the gate, and the RAG system improves in bounded, verified steps.

## 6. Tools & technologies

**Open-source:**

| Layer | Tools | Notes |
|-------|-------|-------|
| Orchestration frameworks | **LangChain/LangGraph**, **LlamaIndex**, **Haystack** | LlamaIndex leads on retrieval quality & connectors (160+); LangChain/LangGraph on ecosystem & agentic orchestration; Haystack on inspectable modular pipelines ([2026 stack comparison](https://webscraft.org/blog/naykraschi-opensource-instrumenti-dlya-ragsistem?lang=en)) |
| Vector stores | **pgvector**, **Qdrant**, **Weaviate**, **Milvus**, **Chroma** | pgvector: Postgres extension, often the right answer at 1–10M vectors; Qdrant: Rust, strong filtering; Weaviate: best native hybrid search; Milvus: 100M+ scale, Kubernetes-native; Chroma: prototyping |
| Embeddings & rerankers | **BGE** family (open), cross-encoder rerankers | Pair any embedder with a reranker — the reranker is the cheap accuracy win |
| Evaluation | **Ragas**, **TruLens** | Plus the platform's Langfuse/LangSmith/Braintrust tracing from [09 §4](09-evaluation-observability.md) |

**Commercial / managed:**

| Layer | Tools | Notes |
|-------|-------|-------|
| Managed vector DB | **Pinecone**, **Zilliz Cloud**, **Qdrant Cloud**, **Weaviate Cloud** | Serverless, SLA-backed; Pinecone: sub-100ms at scale, SOC 2/HIPAA ([vector-DB tradeoffs 2026](https://www.marktechpost.com/2026/05/10/best-vector-databases-in-2026-pricing-scale-limits-and-architecture-tradeoffs-across-nine-leading-systems/)) |
| Embeddings & rerankers | **Cohere** (Embed/Rerank), **Voyage AI**, provider embeddings | Commercial rerankers remain a differentiator |
| End-to-end managed RAG | **AWS Bedrock Knowledge Bases**, **Azure AI Search**, **Google Vertex AI Search** | Fastest path when you're already on that cloud; less control over retrieval internals |
| Enterprise search platforms | **Glean**, **Squirro**, **Elastic (ESRE)**, **Vespa** | RAG productized: connectors, permissions, UI included |

Choosing the store — the 2026 scale heuristic ([Firecrawl vector-DB guide](https://www.firecrawl.dev/blog/best-vector-databases)):

```mermaid
flowchart TB
    Q1{"Corpus size?"} -->|"≤ 10M vectors"| PG["pgvector or Qdrant<br/>(if already on Postgres → pgvector)"]
    Q1 -->|"10M–100M"| Q2{"Ops appetite?"}
    Q1 -->|"> 100M"| MV["Milvus / Zilliz Cloud"]
    Q2 -->|"self-host"| QD["Qdrant / Weaviate<br/>(Weaviate if hybrid-heavy)"]
    Q2 -->|"managed"| PC["Pinecone / Zilliz Cloud"]
```

## 7. The industry landscape — who's building RAG infrastructure

The 2026 market has stratified into clear layers:

```mermaid
flowchart TB
    Apps["Enterprise knowledge apps<br/>Glean · Squirro · vertical copilots"]
    Managed["Managed RAG platforms<br/>Bedrock KBs · Azure AI Search · Vertex AI Search"]
    Frame["Retrieval / orchestration frameworks<br/>LangChain · LlamaIndex · Haystack"]
    CtxDB["Context & memory layer<br/>Zep · Mem0 · Letta"]
    VDB["Vector / hybrid stores<br/>Pinecone · Qdrant · Weaviate · Milvus · pgvector · Elastic · Vespa"]
    Emb["Embedding & reranking models<br/>OpenAI · Cohere · Voyage · BGE"]
    Apps --> Frame
    Managed --> VDB
    Frame --> VDB
    Frame --> CtxDB
    CtxDB --> VDB
    VDB --> Emb
```

(Arrows read "builds on." Frameworks talk to vector stores directly; the context/memory layer is a sibling specialization built on the same stores, not a layer everything passes through. Enterprise apps like Glean run their own vertically-integrated versions of the whole stack.)

**Vector-DB vendors.** RAG became the workload that made vector databases a category. Positioning as of 2026 ([MarkTechPost](https://www.marktechpost.com/2026/05/10/best-vector-databases-in-2026-pricing-scale-limits-and-architecture-tradeoffs-across-nine-leading-systems/), [vector DBs for agents](https://www.digitalapplied.com/blog/vector-databases-for-ai-agents-pinecone-qdrant-2026)):

| Company | Positioning | Signal |
|---------|-------------|--------|
| **Pinecone** | Fully-managed serverless; enterprise compliance (SOC 2, HIPAA) | $138M+ raised; the "don't run infrastructure" choice |
| **Qdrant** | Rust-native performance + filtering; simple ops | **$50M Series B (Mar 2026)**, ~$88M total — the market still funds this layer |
| **Weaviate** | Hybrid-search champion (BM25 + dense + filters in one query) | The default when exact-terminology domains meet semantic search |
| **Zilliz (Milvus)** | Largest open-source (42k+ GitHub stars); Kubernetes-native, 100M+ vector scale | $100M+ raised; the "big corpus" choice |
| **Chroma** | Developer-first, prototyping | Ubiquitous in tutorials → funnel into production stacks |
| **pgvector** (community) | Vectors inside Postgres | The quiet winner for 1–10M-vector enterprise deployments — no new database to operate |

The strategic tension: standalone vector DBs vs. **incumbents adding vector search** (Postgres/pgvector, Elastic, MongoDB Atlas, Redis). The incumbents' pitch — *your vectors next to your data* — is why pgvector keeps absorbing the mid-market from below.

**Context/memory databases.** A newer layer sits between raw stores and agents: **Zep**, **Mem0**, and **Letta** (MemGPT lineage) manage *conversational and agent memory* — temporal knowledge graphs, fact extraction, session summarization — rather than static document retrieval. This is the productized form of the platform's memory tiers ([05 §1](05-orchestration.md)): what a vector DB is to documents, these aim to be to *agent experience*.

**Semantic-search / enterprise-knowledge platforms.** **Glean** (permission-aware search across all workplace apps), **Squirro** (regulated-industry focus), **Elastic ESRE** (hybrid retrieval on the existing Elastic estate), and **Vespa** (large-scale serving engine) sell RAG as a product, not a stack — connectors, ACLs, and UI included. The hyperscalers bundle the same into their clouds (Bedrock KBs, Azure AI Search, Vertex AI Search).

## 8. Industry use-case strategies

What production deployments actually converge on, by domain ([Evidently AI: real-company RAG examples](https://www.evidentlyai.com/blog/rag-examples); [enterprise RAG patterns 2026](https://www.synvestable.com/enterprise-rag.html); [Squirro](https://squirro.com/squirro-blog/state-of-rag-genai)):

- **Financial services** — earnings transcripts, SEC filings, analyst research Q&A; compliance checking against current regulation. Strategy: **hybrid retrieval is non-negotiable** (tickers, statute numbers, and defined terms demand exact match; intent demands semantic), **source attribution mandatory** for audit. Answers in seconds instead of analyst-hours is the ROI case.
- **Healthcare** — clinical decision support grounded in peer-reviewed literature and institutional protocols. Strategy: **verification-first RAG** (Self-RAG-style support checking before answers reach clinicians); **GraphRAG over structured relationships** — a pharma deployment tying generation to a structured drug-interaction graph reportedly cut hallucinations in reports by ~60% (vendor-reported figure; [enterprise KG-RAG case studies](https://www.newline.co/@Dipen/top-10-enterprise-ai-use-cases-with-rag-and-knowledge-graphs--1cd5f397)). Highest projected RAG adoption growth through 2030.
- **Legal** — case-law and contract retrieval with **clause-level citations**; every answer must point at the exact precedent or clause. Strategy: hybrid + reranking, citation rendering as a first-class UI feature.
- **Enterprise knowledge management** — the broadest deployment class. Henkel × Squirro consolidated **300k+ search results across 45+ data sources** into one grounded knowledge interface ([Squirro case](https://squirro.com/squirro-blog/state-of-rag-genai)). Strategy: connectors + **permission-aware retrieval** (the index respects source ACLs) matter more than retrieval sophistication.

The cross-industry pattern, distilled:

| Situation | Converged strategy |
|-----------|-------------------|
| High cost of wrong answers (finance, health, legal) | Hybrid retrieval + mandatory citations + verification loop before output |
| Relationship-heavy questions (drug interactions, org structures, contract webs) | GraphRAG over a curated knowledge graph |
| Fast-changing corpus (news, regulation, tickets) | Continuous re-indexing + freshness metadata + agentic retrieval that checks dates |
| Many heterogeneous sources | Permission-aware connector platform first; clever retrieval second |
| Multi-hop research questions | Agentic RAG — iterative retrieve-verify loops ([arXiv 2603.07379](https://arxiv.org/abs/2603.07379)) |

Note how the industries with the strongest ROI are exactly those where **the cost of a wrong answer is high and attribution is required** — RAG wins not because it's clever, but because it's *auditable*.

## 9. How RAG connects to this platform

- **Retrieval is a capability** behind the extension layer ([08](08-extension-layer.md)): a search/retrieval MCP server the agent calls like any other tool — sandboxed, typed, and traced.
- **The semantic memory tier is internal RAG** ([05 §1](05-orchestration.md)): the agent retrieving its own accumulated knowledge is the same architecture pointed inward.
- **Agentic RAG is the harness loop specialized for evidence** ([03](03-agent-harness.md)): plan the query, execute retrieval, *verify sufficiency* — PEV with a library card.
- **Ragas-style metrics slot into the three-tier eval system** ([09 §2](09-evaluation-observability.md)) as the retrieval-specific unit evals; retrieved-content sanitization is an instance of the input guardrail layer ([06 §2](06-guardrails-reliability.md)).

→ Continue to [Agent Harness](03-agent-harness.md) · all sources also indexed in the [Bibliography](21-bibliography.md).

---

## A. Appendix — annotated sources

**What RAG is & its evolution (§1)**

- [Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* — arXiv 2005.11401](https://arxiv.org/abs/2005.11401) · The original RAG paper (2020); parametric + non-parametric memory.
- [Singh et al., *Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG* — arXiv 2501.09136](https://arxiv.org/abs/2501.09136) · The Naive→Advanced→Modular→Graph→Agentic evolution; agentic design patterns; domain applications.
- [*SoK: Agentic RAG — Taxonomy, Architectures, Evaluation, and Research Directions* — arXiv 2603.07379](https://arxiv.org/abs/2603.07379) · 2026 systematization; formalizes the agentic retrieve-generate loop as a finite-horizon POMDP.
- [*Engineering the RAG Stack: A Comprehensive Review of Architecture and Trust Frameworks* — arXiv 2601.05264](https://arxiv.org/abs/2601.05264) · 2026 architecture-level review of the full stack and its trust mechanisms.

**The problem it solves (§2)**

- [*Retrieval-Augmented Generation for Natural Language Processing: A Survey* — arXiv 2407.13193](https://arxiv.org/abs/2407.13193) · Hallucination/staleness motivation; retriever-generator component analysis; retrieval as the dominant failure point.
- [Squirro, *RAG in 2026: Bridging Knowledge and Generative AI*](https://squirro.com/squirro-blog/state-of-rag-genai) · Enterprise motivation: verifiability, compliance, the Henkel case.

**Components (§3)**

- [*A-RAG: Scaling Agentic RAG via Hierarchical Retrieval Interfaces* — arXiv 2602.03442](https://arxiv.org/abs/2602.03442) · Multi-granularity retrieval interfaces for agentic loops.
- [*Graph-based Approaches and Functionalities in RAG: A Comprehensive Survey* — arXiv 2504.10499](https://arxiv.org/abs/2504.10499) · GraphRAG: why structure-aware indexing beats flat similarity for multi-hop/global questions.
- [Synvestable, *Enterprise RAG Guide 2026: Modular, GraphRAG & Agentic Patterns*](https://www.synvestable.com/enterprise-rag.html) · Hybrid retrieval as production baseline.

**Risks & limitations (§4)**

- [Liu et al., *Lost in the Middle* — arXiv 2307.03172](https://arxiv.org/abs/2307.03172) · Positional attention decay: retrieved-but-ignored context.
- [*Detecting Hallucinations in GraphRAG via Attention Patterns and Semantic Alignment* — arXiv 2512.09148](https://arxiv.org/abs/2512.09148) · The graph-linearization hallucination class and its detection.
- [Webscraft, *Open-Source RAG Tools 2026*](https://webscraft.org/blog/naykraschi-opensource-instrumenti-dlya-ragsistem?lang=en) · The ~80%-of-failures-are-data-quality practitioner finding; framework comparison.

**Mitigations & evaluation (§5)**

- [Asai et al., *Self-RAG* — arXiv 2310.11511](https://arxiv.org/abs/2310.11511) · Reflection tokens: the model critiques its own retrieval need and answer support.
- [*Corrective Retrieval-Augmented Generation (CRAG)* — arXiv 2401.15884](https://arxiv.org/abs/2401.15884) · Retrieval-quality assessment triggering corrective re-retrieval.
- [*FAIR-RAG: Faithful Adaptive Iterative Refinement for RAG* — arXiv 2510.22344](https://arxiv.org/abs/2510.22344) · Iterate retrieval until evidence is adjudicated sufficient.
- [*FVA-RAG: Falsification-Verification Alignment for Mitigating Sycophantic Hallucinations* — arXiv 2512.07015](https://arxiv.org/abs/2512.07015) · Anti-sycophancy: draft a falsification, verify against it.
- [*Faithfulness-QA: Counterfactual Entity Substitution for Context-Faithful RAG* — arXiv 2604.25313](https://arxiv.org/abs/2604.25313) · Training data that forces models to follow context over priors.
- [Es et al., *Ragas: Automated Evaluation of Retrieval Augmented Generation* — arXiv 2309.15217](https://arxiv.org/abs/2309.15217) · The reference-free RAG evaluation framework; origin of the faithfulness/relevance metric family.
- [Ragas metrics guide, 2026](https://qaskills.sh/blog/ragas-rag-evaluation-metrics-complete-guide) · The four metrics as standardized in the library today: faithfulness / answer relevance / context precision / context recall.
- [*MultiHop-RAG: Benchmarking Retrieval-Augmented Generation for Multi-Hop Queries* — arXiv 2401.15391](https://arxiv.org/abs/2401.15391) · Benchmark for queries requiring evidence from multiple documents.
- [*CRAG — Comprehensive RAG Benchmark* (Meta KDD Cup) — arXiv 2406.04744](https://arxiv.org/abs/2406.04744) · Broad factual-QA benchmark; unrelated to the Corrective RAG method despite the shared acronym.
- [*GraphRAG-Bench* — arXiv 2506.02404](https://arxiv.org/abs/2506.02404) · Domain-specific reasoning benchmark for graph RAG.

**Tools & industry (§6–§8)**

- [MarkTechPost, *Best Vector Databases in 2026: Pricing, Scale Limits, and Architecture Tradeoffs*](https://www.marktechpost.com/2026/05/10/best-vector-databases-in-2026-pricing-scale-limits-and-architecture-tradeoffs-across-nine-leading-systems/) · Nine-system comparison; Pinecone/Qdrant/Zilliz funding & positioning.
- [Firecrawl, *Best Vector Databases in 2026*](https://www.firecrawl.dev/blog/best-vector-databases) · The scale-based selection heuristic (≤10M → pgvector/Qdrant; >100M → Milvus).
- [Digital Applied, *Vector Databases for AI Agents 2026*](https://www.digitalapplied.com/blog/vector-databases-for-ai-agents-pinecone-qdrant-2026) · Agent-workload lens on the vector-DB market.
- [Evidently AI, *10 RAG examples and use cases from real companies*](https://www.evidentlyai.com/blog/rag-examples) · Production case studies across industries.
- [Newline, *Top 10 Enterprise AI Use Cases with RAG and Knowledge Graphs*](https://www.newline.co/@Dipen/top-10-enterprise-ai-use-cases-with-rag-and-knowledge-graphs--1cd5f397) · KG-RAG pharma case (−60% hallucinations).

> Scope note: research capped at **≤ 2026**, consistent with the rest of the dossier. arXiv links verified to resolve at time of writing.
