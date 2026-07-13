# 12 · RAG Evaluation — Scoring Every Stage of the Retrieval Pipeline

> **A RAG system is a pipeline, so its evaluation must be a pipeline too.** A single end-to-end answer score tells you *that* something is wrong but never *where* — the retriever, the reranker, the chunker, and the generator each need their own metrics so a failing score points at the stage to fix. This doc owns the RAG-specific metric stack: rank-aware retrieval metrics with ground-truth labels, reference-free context and generation metrics judged by LLMs, the frameworks that package them, and the comparative-eval discipline for choosing embedders, chunkers, and rerankers.

Related: [RAG Systems](02-rag-systems.md) · [Eval Metrics](11-eval-metrics.md) · [Evaluation & Observability](09-evaluation-observability.md)

---

## 1. The stage-wise evaluation principle

The RAG architecture and its per-stage failure modes are covered in [02 §3–4](02-rag-systems.md) — this doc assumes them. The evaluation consequence of that architecture is simple: **errors compound left to right, so scores must localize left to right.** If the retriever misses the relevant document, the most faithful generator in the world produces a confidently wrong answer; if retrieval is perfect but the generator extrapolates, better embeddings won't save you. An end-to-end "answer quality: 6/10" cannot distinguish these cases — and they have opposite fixes ([Qdrant, RAG evaluation best practices](https://qdrant.tech/blog/rag-evaluation-guide/); [Braintrust, what is RAG evaluation](https://www.braintrust.dev/articles/what-is-rag-evaluation)).

Every stage boundary is therefore a measurement point:

```mermaid
flowchart LR
    Q["User query"] --> RET["Retriever"]
    RET --> CTX["Retrieved context"]
    CTX --> GEN["Generator"]
    GEN --> ANS["Answer"]
    RET -.-> M1["Recall@k · Precision@k<br/>MRR · NDCG · Hit Rate<br/>(needs ground-truth labels)"]
    CTX -.-> M2["Context precision<br/>Context recall<br/>context relevance · noise"]
    GEN -.-> M3["Faithfulness /<br/>groundedness ·<br/>citation quality"]
    ANS -.-> M4["Answer relevance ·<br/>answer correctness<br/>(vs ground truth)"]
```

The two halves have different data requirements, which drives everything in §2–§4: **retrieval metrics are classical IR metrics** — deterministic, cheap, computed against labeled query→relevant-document pairs; **context and generation metrics are mostly LLM-judged** — reference-free or reference-light, probabilistic, and subject to all the judge biases catalogued in [11](11-eval-metrics.md). Run the cheap deterministic half on every change; run the judged half on curated suites and sampled production traces, per the three-tier system of [09 §2](09-evaluation-observability.md).

The debugging payoff is a decision procedure instead of a guessing game ([Confident AI, RAG evaluation metrics](https://www.confident-ai.com/blog/rag-evaluation-metrics-answer-relevancy-faithfulness-and-more)):

| Symptom | Localized diagnosis | Fix lives in |
|---------|--------------------|--------------|
| Low context recall, low answer correctness | Retriever misses the evidence | Embeddings, hybrid search, chunking ([02 §5](02-rag-systems.md)) |
| High recall@50, low precision@5 | Candidates found but ranked badly | Reranker |
| Good retrieval metrics, low faithfulness | Generator ignores or overrides evidence | Prompt, model, grounding instructions |
| High faithfulness, low answer relevance | Grounded but answering the wrong question | Query understanding / transformation |
| Everything high offline, users unhappy | Test set doesn't match production queries | Eval dataset (feed traces back, [14](14-eval-pipelines-production.md)) |

## 2. Retrieval metrics — the deterministic half

Given a query, a ranked list of *k* retrieved chunks, and labels saying which chunks (or source documents) are relevant, the classical IR metrics are ([LangCopilot, RAG evaluation 101](https://langcopilot.com/posts/2025-09-17-rag-evaluation-101-from-recall-k-to-answer-faithfulness); [Label Your Data, RAG evaluation 2026](https://labelyourdata.com/articles/llm-fine-tuning/rag-evaluation)):

| Metric | Definition | Intuition |
|--------|-----------|-----------|
| **Recall@k** | relevant items in top-k ÷ all relevant items | "Did I fetch the evidence at all?" The ceiling on answer quality — the generator can't use what wasn't retrieved |
| **Precision@k** | relevant items in top-k ÷ k | "How much of what I fetched is signal?" Governs context-window noise |
| **Hit Rate@k** | 1 if ≥1 relevant item in top-k, else 0 (averaged over queries) | The bluntest instrument: "did at least one right chunk make it in?" |
| **MRR** | mean over queries of 1 ÷ rank of *first* relevant item | "How early does the first good chunk appear?" Position-sensitive, only cares about the first hit |
| **NDCG@k** | DCG@k ÷ ideal DCG@k, where DCG discounts each relevant item by log₂(rank+1); supports graded (not just binary) relevance | "Are the *most* relevant items ranked *highest*?" The full ranking-quality metric |

**Worked example.** A query has 3 relevant chunks in the corpus. The retriever's top-5, in order: ✗ ✓ ✓ ✗ ✗ (relevant at ranks 2 and 3). Then:

| Metric | Computation | Score |
|--------|------------|-------|
| Recall@5 | 2 relevant retrieved ÷ 3 relevant total | 0.67 |
| Precision@5 | 2 relevant retrieved ÷ 5 retrieved | 0.40 |
| Hit Rate@5 | at least one hit in top-5 | 1.0 |
| Reciprocal rank | first hit at rank 2 → 1/2 | 0.50 |
| NDCG@5 | DCG = 1/log₂3 + 1/log₂4 ≈ 1.13; ideal DCG (hits at ranks 1–3) ≈ 2.13 | 0.53 |

Five metrics, one retrieval, five different stories — which is why you pick the metric to match the *consumer of the ranking*:

| Retrieval setup | Primary metric | Why |
|----------------|---------------|-----|
| **Top-k stuffed straight into the context window** (no reranker) | **Recall@k**, with Precision@k as the noise gauge | The generator sees all k chunks regardless of order, so what matters is that the evidence is *present*; precision tracks how much noise rides along. Position still matters for attention (§3), so keep NDCG as a secondary signal ([Deconvolute, retrieval metrics for RAG](https://deconvoluteai.com/blog/rag/metrics-retrieval)) |
| **Two-stage retrieve-wide-then-rerank** ([02 §3](02-rag-systems.md)) | **Recall@50** for the candidate retriever, **NDCG@5 / Precision@5** for the reranker | Evaluate each stage against its own contract: the wide stage's only job is to not lose the evidence; the reranker's job is ordering. A reranker can't recover a document the retriever never surfaced, so bad Recall@50 caps everything downstream |
| **Single-answer lookup UX** (one chunk expected to carry the answer) | **MRR / Hit Rate** | NDCG's graded relevance adds little when there is exactly one right answer; "how early is the hit" is the honest question |

One labeling decision underlies all of these: **binary vs. graded relevance**. Binary labels (relevant / not) are cheaper to produce and sufficient for Recall/Precision/MRR; only NDCG exploits graded labels (perfect / partial / marginal). Start binary — upgrade to graded only if reranker tuning becomes your bottleneck, because grading multiplies labeling cost and disagreement.

**Building the ground truth.** These metrics need query→relevant-chunk labels, and that dataset is the real engineering cost. The 2026 playbook, in increasing rigor ([Red Hat, synthetic data for RAG evaluation](https://developers.redhat.com/articles/2026/02/23/synthetic-data-rag-evaluation-why-your-rag-system-needs-better-testing); [Quipoin, building RAG ground truth](https://www.quipoin.com/tutorial/rag/building-ground-truth)):

1. **Invert the corpus (the standard shortcut).** Sample chunks, have an LLM write a question each chunk answers — the sampled chunk *is* the relevance label by construction. This yields hundreds of labeled pairs in an afternoon and is exactly how Chroma's chunking research and most framework test-set generators work. Bias to manage: generated questions echo the chunk's vocabulary, flattering dense retrieval — paraphrase or "evolve" the questions to restore realistic vocabulary gap ([Know Your RAG, arXiv 2411.19710](https://arxiv.org/abs/2411.19710)). Ragas ships this as its testset-generation module; synthetic data generation as a general technique is covered in [15](15-eval-advanced-and-program.md).
2. **Mine production.** Take real user queries from traces ([09 §1](09-evaluation-observability.md)), label the retrieved chunks relevant/irrelevant — an LLM judge does the first pass, humans audit a sample. Real queries expose the vocabulary mismatch synthetic ones hide.
3. **Gold via review.** Promote a few hundred silver (synthetic/LLM-labeled) pairs to gold with SME review; keep this small set as the stable regression anchor while the silver set grows ([Statsig, golden datasets](https://www.statsig.com/perspectives/golden-datasets-evaluation-standards)).

Fifty to a hundred labeled queries is already enough to compare two retrieval configurations with confidence; teams routinely gate reranker and embedding changes on sets of that size ([Nirant Kasliwal, RAG metrics for technical leaders](https://nirantk.com/writing/rag-metrics-for-technical-leaders/)). Two maintenance rules keep the set honest over time:

- **Labels reference documents, not chunk IDs.** Chunk IDs churn on every re-chunking and re-indexing; anchor relevance labels to stable document/passage identifiers and resolve them to chunks per configuration at eval time (this is also what makes chunking comparisons in §6 possible).
- **The set must grow with the traffic.** A golden set frozen at launch measures the launch-day query distribution; fold in newly mined production failures on a cadence so the eval tracks what users actually ask ([09 §3](09-evaluation-observability.md) production-to-fix loop).

## 3. Context quality — scoring what enters the window

Between "the retriever returned a ranked list" and "the generator answered" sits the assembled context, and it has its own quality axes. The Ragas formulation is the industry-standard pair ([Es et al., Ragas, arXiv 2309.15217](https://arxiv.org/abs/2309.15217); [Ragas metrics docs](https://docs.ragas.io/en/v0.1.21/concepts/metrics/)):

- **Context precision** — of what was retrieved, how much was actually needed? Judged per chunk ("is this chunk relevant to the question/answer?") and weighted by rank, so relevant-chunks-ranked-first scores higher. Low context precision means the window is full of plausible-looking noise — which doesn't just waste tokens: irrelevant retrieved content is raw material for hallucination, since the generator weaves it in ([TruLens, RAG triad](https://www.trulens.org/getting_started/core_concepts/rag_triad/)).
- **Context recall** — of what was needed to produce the (reference) answer, how much was retrieved? Computed by decomposing the ground-truth answer into claims and checking which are attributable to the retrieved context. Low context recall is a retriever/chunker problem, full stop.

The rank weighting in context precision matters more than it looks. Suppose 5 chunks are retrieved and the judge marks them (top to bottom) ✓ ✗ ✓ ✗ ✗. Ragas computes precision@each relevant rank, averaged over relevant items: precision@1 = 1/1, precision@3 = 2/3, so context precision = (1.0 + 0.67)/2 ≈ 0.83. Flip the order to ✗ ✗ ✗ ✓ ✓ and the same two relevant chunks score (1/4 + 2/5)/2 ≈ 0.33 — identical *set* of evidence, radically different score. That is intentional: it makes context precision a reranker metric in disguise, an LLM-judged cousin of NDCG that needs no pre-labeled relevance ([Ragas metrics docs](https://docs.ragas.io/en/v0.1.21/concepts/metrics/); [Saulius, what Ragas metrics actually compute](https://saulius.io/blog/ragas-rag-evaluation-metrics-llm-judge)).

How context precision/recall relate to §2: they answer the *same questions* as Precision@k/Recall@k but swap ground-truth chunk labels for an LLM judge (and, for recall, a reference answer). Use the deterministic §2 metrics where you have labels — they're cheaper, stabler, and CI-friendly; use the judged versions to extend coverage to unlabeled production traffic.

Two further context pathologies deserve explicit checks:

- **Redundancy.** Near-duplicate chunks (common when overlapping chunking meets similar documents) consume budget without adding evidence — dedupe at assembly time and track unique-information density, not just relevance ([02 §3](02-rag-systems.md) context assembly).
- **Placement.** Retrieval metrics stop at "the right chunk is in the window," but models attend unevenly: accuracy is highest when relevant content sits at the beginning or end of the context and degrades when it's buried in the middle — the *lost-in-the-middle* effect ([Liu et al., arXiv 2307.03172](https://arxiv.org/abs/2307.03172)). Evaluation consequence: a config change that improves NDCG can still hurt answers if assembly pushes the best chunk mid-window. Cheap probe: re-run a fixed eval set with gold chunks placed first vs. middle vs. last, and diff faithfulness/correctness; if the diff is large, ordering in context assembly is a lever worth tuning.

## 4. Generation-side metrics — did the model honor the evidence?

With context fixed, four questions remain, and all four are typically implemented as LLM judges — see [11](11-eval-metrics.md) for judge mechanics, biases, and calibration; here we define only the RAG-specific content ([Ragas, arXiv 2309.15217](https://arxiv.org/abs/2309.15217); [Confident AI](https://www.confident-ai.com/blog/rag-evaluation-metrics-answer-relevancy-faithfulness-and-more)):

- **Faithfulness** — is every claim in the answer supported by the retrieved context? The reference implementation is **claim-level decomposition**: an LLM splits the answer into atomic claims, then verifies each claim against the context ("can this be inferred from the passages?"); the score is supported claims ÷ total claims. Example: the answer *"The refund window is 30 days for EU customers, 14 for UK, and refunds process within 5 business days"* decomposes into three claims; if the retrieved context supports the first two but says nothing about processing time, faithfulness = 2/3 — and the eval output names the unsupported claim. That's what makes the metric actionable: it points at the *specific sentence* that went beyond the evidence, which matters given that models hallucinate despite retrieval and even sycophantically agree with wrong context ([02 §4](02-rag-systems.md)).
- **Groundedness / citation quality** — the attribution twin of faithfulness: does the answer *cite* the retrieved documents, and do the cited passages actually support the sentences citing them? In regulated deployments (finance, legal, health — [02 §8](02-rag-systems.md)) citation quality is a product requirement, so evaluate it directly: per citation, judge "does the referenced chunk support this sentence?" ([TruLens groundedness](https://www.trulens.org/getting_started/core_concepts/rag_triad/); [LangSmith groundedness evaluator](https://docs.langchain.com/langsmith/evaluate-rag-tutorial)).
- **Answer relevance** — does the answer address the user's question? Ragas' clever reference-free trick: generate questions *from the answer* and measure their embedding similarity to the original question — an evasive or off-topic answer regenerates different questions ([Ragas docs](https://docs.ragas.io/en/v0.1.21/concepts/metrics/)).
- **Answer correctness** — is the answer *right*, judged against a ground-truth reference? The only generation metric here that requires labeled answers; it's the end-to-end scoreboard, while the previous three localize *why* it moved ([LangSmith RAG evaluators](https://docs.langchain.com/langsmith/evaluate-rag-tutorial)).

**The RAG triad.** TruLens packages the reference-free core as three feedback functions forming a triangle over (query, context, answer): **context relevance** (query↔context), **groundedness** (context↔answer), **answer relevance** (query↔answer). The claim: score high on all three edges and the pipeline is verifiably hallucination-free *up to judge accuracy* — no ground truth required, which is why the triad became the default production monitor where labels don't exist ([TruLens, RAG triad](https://www.trulens.org/getting_started/core_concepts/rag_triad/)). That "up to judge accuracy" caveat is real: Snowflake benchmarks LLM judges *on the triad metrics themselves* against human labels and finds material variance across judge models and prompts — calibrate the judge before trusting the triad ([Snowflake engineering, benchmarking LLM-as-judge for the RAG triad](https://www.snowflake.com/en/blog/engineering/benchmarking-LLM-as-a-judge-RAG-triad-metrics/); judge calibration in [11](11-eval-metrics.md)).

```mermaid
flowchart TB
    Q["Query"] ---|"answer relevance"| A["Answer"]
    Q ---|"context relevance"| C["Retrieved context"]
    C ---|"groundedness /<br/>faithfulness"| A
```

## 5. Frameworks — who computes what

| Framework | Approach | RAG metrics covered | Ground truth needed? | Pick it when |
|-----------|----------|--------------------|--------------------|--------------|
| **Ragas** ([arXiv 2309.15217](https://arxiv.org/abs/2309.15217); [docs](https://docs.ragas.io/en/v0.1.21/concepts/metrics/)) | Reference-free LLM-judged suite; the paper that named the metric quartet | Faithfulness, answer relevance, context precision/recall (+ correctness, testset generation) | Mostly no (context recall & correctness want references) | Default open-source choice; framework-agnostic Python; you want the standard quartet fast |
| **ARES** ([Saad-Falcon et al., arXiv 2311.09476](https://arxiv.org/abs/2311.09476)) | *Trained* lightweight LM judges on synthetic in-domain data + **prediction-powered inference (PPI)** using ~150 human labels to put statistical confidence intervals on scores | Context relevance, answer faithfulness, answer relevance | ~150+ human-annotated points for PPI; rest synthetic | You need cheap repeated evaluation at scale with confidence intervals, and prompted-judge cost/variance is the bottleneck |
| **TruLens** ([RAG triad](https://www.trulens.org/getting_started/core_concepts/rag_triad/)) | Feedback functions attached to app traces; triad as the organizing frame | Context relevance, groundedness, answer relevance | No | Reference-free production monitoring; you think in the triad; Snowflake ecosystem |
| **DeepEval** ([RAG guide](https://deepeval.com/guides/guides-rag-evaluation); [contextual precision](https://deepeval.com/docs/metrics-contextual-precision)) | Pytest-style unit tests for LLM apps; 50+ metrics with explanations per score | Contextual precision/recall/relevancy (retriever), faithfulness + answer relevancy (generator) | Contextual recall wants expected output; triad subset is reference-free | You want RAG evals *as CI tests* with pass/fail thresholds ([14](14-eval-pipelines-production.md)) |
| **LangSmith** ([RAG eval tutorial](https://docs.langchain.com/langsmith/evaluate-rag-tutorial)) | Trace-coupled evaluators over datasets: correctness, relevance, groundedness, retrieval relevance; Ragas integration | The four above + anything custom | Correctness needs references; other three don't | You're on the LangChain/LangGraph stack ([09 §4](09-evaluation-observability.md)) |
| **Arize Phoenix** ([evaluate RAG cookbook](https://arize.com/docs/phoenix/cookbook/evaluation/evaluate-rag); [retrieval relevance eval](https://arize.com/docs/phoenix/evaluation/running-pre-tested-evals/retrieval-rag-relevance)) | Open-source, OTel-native observability with pre-tested eval prompts benchmarked against public datasets | Retrieval relevance (per-chunk), hallucination, QA correctness; also computes NDCG/precision@k over traces | Mostly no | You want evals fused with OTel tracing ([09 §1](09-evaluation-observability.md)), self-hosted, framework-agnostic |

Two structural notes. First, **Ragas and ARES represent the two judge philosophies**: Ragas prompts a frontier model per sample (flexible, expensive, inherits prompted-judge variance), ARES fine-tunes small dedicated judges and spends human labels on statistical correction instead of per-sample scoring — the right trade-off flips as eval volume grows. Second, everything in this table except classical IR metrics ultimately rests on an LLM judge, so the bias and calibration discipline of [11](11-eval-metrics.md) applies to your *metrics layer*, not just your app.

## 6. Comparative evaluation — choosing components with evals

The point of the per-stage metric stack is that component choices become experiments, not opinions. The recurring pattern: **public benchmark to shortlist, own-corpus eval to decide.**

**Embedding models.** MTEB (Massive Text Embedding Benchmark) is the public signal — dozens of models across retrieval/classification/clustering tasks, with the retrieval tasks (largely the BEIR suite folded into MTEB) scored by NDCG@10 ([Muennighoff et al., arXiv 2210.07316](https://arxiv.org/abs/2210.07316); [Modal, MTEB leaderboard guide](https://modal.com/blog/mteb-leaderboard-article)). But leaderboard rank does not transfer automatically: MTEB corpora aren't your corpus, top models are increasingly tuned toward the benchmark (the [09 §5](09-evaluation-observability.md) benchmark-trust caveat applies), and your constraints include dimensionality, latency, and license. So: shortlist 2–4 models from MTEB, embed *your* corpus with each, and run your labeled query set (§2) — Recall@k and NDCG@k on your own data are the gate ([Modal](https://modal.com/blog/mteb-leaderboard-article)). Remember from [02 §4](02-rag-systems.md) that switching embedders means re-embedding everything, so this eval is worth doing *before* the corpus is large.

**Chunking strategies.** Chunking is evaluated the same way — fix the embedder, vary the chunker, measure retrieval metrics on the labeled set. Chroma's study is the reference methodology and result set: chunking choice swings retrieval recall by up to ~9 points between reasonable strategies, and the popular defaults are not the winners ([Chroma, evaluating chunking strategies](https://www.trychroma.com/research/evaluating-chunking)). Academic follow-ups confirm the interaction effects: optimal chunk size is corpus-dependent (small 64–128-token chunks win on fact-lookup corpora, 512–1024 on discursive technical text) ([arXiv 2505.21700](https://arxiv.org/abs/2505.21700)), and chunking and embedding choices interact enough that they must be evaluated jointly, not tuned independently ([arXiv 2603.06976](https://arxiv.org/abs/2603.06976)). One subtlety: when chunk boundaries change, chunk-level labels break — label relevance at the *document or passage* level and map to chunks per configuration, or use token-level overlap scoring as Chroma does.

**Rerankers.** Evaluate the reranker on a frozen candidate set (same top-50 in, so the only variable is ordering) and diff NDCG@k/Precision@k before vs. after, plus the latency it adds ([BigDataBoutique, cross-encoder reranking](https://bigdataboutique.com/blog/rag-reranking-improving-retrieval-quality-with-cross-encoders)). The eval also tells you when a reranker *isn't* worth it: if Recall@5 ≈ Recall@50, ordering was never your problem.

**What production practice reports.** Concrete numbers from teams running exactly this discipline, useful as calibration for what "a real improvement" looks like:

- A production reranker deployment reports **NDCG@10 going 0.71 → 0.88** by adding cross-encoder reranking + reciprocal-rank fusion on top of hybrid search, at **+240 ms p95** — measured on a ~100-query labeled set of the §2 shape, with the quality lift judged worth the latency ([production reranker case study](https://dev.to/velsof/production-reranker-layer-for-rag-in-python-cross-encoder-cohere-fallback-and-reciprocal-rank-1a29)). Typical reranker lifts cluster at 5–15 NDCG points, larger on lexically hard corpora ([Local AI Master, reranking guide](https://localaimaster.com/blog/reranking-cross-encoders-guide)).
- Snowflake, running the RAG triad as its production RAG quality frame, found off-the-shelf LLM judges disagreed with human annotators enough on triad metrics that it built an **eval-guided judge-optimization loop** — benchmark judges against human-labeled sets, iterate the judge prompt, re-benchmark — before letting the triad gate anything ([Snowflake, eval-guided optimization of LLM judges](https://www.snowflake.com/en/engineering-blog/eval-guided-optimization-llm-judges-rag-triad/)). The lesson generalizes: in production RAG eval, the *judges* are components under evaluation too.
- Qdrant's production guidance converges on the same operating shape this doc describes: a small versioned golden set for regression gating, reference-free triad-style monitors on live traffic, and per-stage metrics for diagnosis — with the explicit warning that end-to-end scores alone leave you "flying blind" on which component regressed ([Qdrant, RAG evaluation best practices](https://qdrant.tech/blog/rag-evaluation-guide/)).
- Retrieval quality also decays silently as the corpus and query mix drift, so before/after component evals are not one-time: re-run the labeled-set metrics on a schedule, not just at launch ([Local AI Master](https://localaimaster.com/blog/reranking-cross-encoders-guide)). The mechanics of scheduled eval runs and drift alerts belong to [14](14-eval-pipelines-production.md).

The meta-pattern is [02 §5](02-rag-systems.md)'s "measure, don't assume" turned into procedure: every component swap runs the same labeled set through the same per-stage metrics, and ships only through the regression gate of [09 §3](09-evaluation-observability.md). How these evals become CI jobs and production monitors is [14](14-eval-pipelines-production.md)'s territory.

**Minimum viable RAG eval stack** — the assembled version of everything above, in build order:

1. Generate ~200 synthetic query→chunk pairs by corpus inversion (§2); SME-review ~50 into a gold subset.
2. Wire deterministic retrieval metrics (Recall@k, NDCG@k) over that set; this is the cheap gate that runs on every chunker/embedder/reranker/index change.
3. Add the Ragas quartet (or DeepEval equivalents) on a curated end-to-end suite with reference answers; gate prompt and model changes on it.
4. Run the reference-free triad on sampled production traces; calibrate the judge against ~100 human labels first (§4).
5. Route every production failure into step 1's dataset — the flywheel of [09 §3](09-evaluation-observability.md).

Steps 1–2 are typically a week of work and catch the majority of retrieval regressions; steps 3–5 are what make generation quality and drift visible. Skipping straight to step 3 — the most common failure pattern — leaves you with scores that move without telling you which knob to turn.

## 7. Design checklist

- [ ] Every RAG eval reports **per-stage scores** (retrieval, context, generation), never only an end-to-end answer score.
- [ ] A **labeled query→relevant-doc set** exists (synthetic-inverted + production-mined, gold subset SME-reviewed) and is version-controlled.
- [ ] Retrieval metrics **match the consumer**: Recall@k for stuff-the-window, Recall@wide + NDCG@narrow for retrieve-then-rerank, MRR for single-answer lookup.
- [ ] **Context precision and context recall** are tracked so retriever noise and retriever misses are distinguishable.
- [ ] **Lost-in-the-middle** is probed: gold-chunk placement (first/middle/last) is diffed against generation quality before trusting assembly order.
- [ ] **Faithfulness is claim-level**, and citation quality is evaluated directly where attribution is a product requirement.
- [ ] The **RAG triad** (context relevance, groundedness, answer relevance) runs reference-free on sampled production traffic.
- [ ] LLM-judge-based RAG metrics are themselves **calibrated against human labels** ([11](11-eval-metrics.md)) before gating anything.
- [ ] Embedder, chunker, and reranker choices are **decided by own-corpus evals** (MTEB and vendor claims are shortlists, not gates).
- [ ] Component swaps are evaluated on **frozen inputs** (same corpus, same candidate set) so one variable moves at a time.

→ Continue to [Agent Evaluation](13-agent-evaluation.md).
