# 11 · Eval Metrics — The Measurement Catalog, from Exact Match to LLM-as-Judge

> **The metric is the contract.** Every eval ([10](10-eval-foundations.md)) reduces to a scoring function: `score(input, output, reference?) → number`. Pick a scorer that's too rigid and you punish correct answers phrased differently; pick one that's too loose and regressions sail through the gate. This doc is the catalog — four families of metrics ordered by how much judgment they encode (string match → n-gram overlap → embedding similarity → LLM-as-judge → pairwise ranking), what each one actually measures, and a decision guide for assembling the right stack per task.

Related: [Eval Foundations](10-eval-foundations.md) · [RAG Evaluation](12-rag-evaluation.md) · [Evaluation & Observability](09-evaluation-observability.md)

---

## 1. Correctness metrics — when the answer is checkable

The classical metrics apply whenever the output can be projected onto a **discrete label or exact string**: classification (intent routing, sentiment, guardrail verdicts), structured extraction (did the model pull the right invoice number?), and closed-form QA (dates, entities, multiple choice).

| Metric | Definition | Use when |
|---|---|---|
| **Exact Match (EM)** | `output == reference` after normalization (case, whitespace, articles) | Closed-form QA, SQL/code output equality, ID extraction |
| **Accuracy** | correct / total | Balanced classification; multiple-choice benchmarks |
| **Precision** | TP / (TP + FP) — *of what I flagged, how much was right* | Cost of false positives is high (e.g., a guardrail that blocks legitimate requests) |
| **Recall** | TP / (TP + FN) — *of what was there, how much did I find* | Cost of misses is high (e.g., PII detection, extraction completeness) |
| **F1** | Harmonic mean of precision & recall | Imbalanced classes; entity extraction; token-overlap QA (SQuAD-style) |

Two engineering notes. First, **normalization is part of the metric**: raw EM on LLM output fails on trivial formatting drift, so canonicalize (parse the JSON, lower-case, strip punctuation) before comparing — or better, make the task *deterministically checkable by construction* (structured output schemas, code that must pass tests, SQL that must return the right rows). Second, these metrics are per-example **binary or set-based verdicts**, which makes them the cheapest, most trustworthy tier of the eval stack — the "unit evals" of [09 §2](09-evaluation-observability.md).

The catch: **they cover only a sliver of LLM behavior.** Most production outputs — summaries, explanations, plans, drafted emails, multi-step agent transcripts — have no single correct string. There are thousands of valid summaries of the same document; EM scores all but one of them zero. Everything below exists because of this gap ([Confident AI — LLM evaluation metrics guide](https://www.confident-ai.com/blog/llm-evaluation-metrics-everything-you-need-for-llm-evaluation)).

## 2. Generation-quality metrics — the n-gram era and its learned successors

These metrics compare generated text against one or more **reference texts**, born in machine translation and summarization where references exist by construction.

| Metric | Mechanism | Pros | Cons |
|---|---|---|---|
| **BLEU** ([Papineni et al., 2002](https://aclanthology.org/P02-1040/)) | Modified n-gram **precision** (1–4 grams) × brevity penalty, corpus-level | Fast, deterministic, decades of MT baselines | Zero credit for valid paraphrase; unstable per-sentence; gameable by copying reference n-grams |
| **ROUGE-1/-2/-L** ([Lin, 2004](https://aclanthology.org/W04-1013/)) | N-gram **recall** (unigram / bigram); ROUGE-L uses longest common subsequence | Standard for summarization; recall focus suits "did it cover the content" | Rewards lexical overlap, not meaning; a summary in different words scores near zero |
| **METEOR** ([Banerjee & Lavie, 2005](https://aclanthology.org/W05-0909/)) | Unigram alignment with stemming + synonym matching; recall-weighted harmonic mean; fragmentation penalty | Handles morphology/synonyms; better sentence-level correlation than BLEU | Still surface-level; WordNet-bound; slower; rarely decisive today |
| **BERTScore** ([Zhang et al., arXiv 1904.09675](https://arxiv.org/abs/1904.09675)) | Greedy cosine matching of **contextual token embeddings** between candidate and reference; P/R/F1 variants | Credits paraphrase; robust to word order; correlates better with humans | Blind to negation and factual flips ("increased"/"decreased" score nearly alike); scores compressed near the top of the range |
| **BLEURT** ([Sellam et al., arXiv 2004.04696](https://arxiv.org/abs/2004.04696)) | BERT fine-tuned on synthetic perturbations, then on human quality ratings (WMT) — a **learned metric** | Best human correlation of the reference-based family | Inherits training-domain bias; a model checkpoint, not a formula; still needs references |

**When NOT to use them — the consensus.** The evidence that n-gram overlap correlates poorly with human judgment outside narrow MT/summarization settings is old and repeatedly confirmed: for dialogue, BLEU/ROUGE correlate weakly or not at all with human ratings ([Liu et al., "How NOT To Evaluate Your Dialogue System", arXiv 1603.08023](https://arxiv.org/abs/1603.08023)); across NLG tasks, word-overlap metrics only weakly reflect human judgments of quality ([Novikova et al., "Why We Need New Evaluation Metrics for NLG", arXiv 1707.06875](https://arxiv.org/abs/1707.06875)); and a structured review of 284 correlation points concludes BLEU should not be used as the primary evaluation outside MT system-level comparison ([Reiter, 2018](https://aclanthology.org/J18-3002/)). Industry guides say the same thing in production terms: overlap metrics reward verbose, lexically similar outputs and miss semantic correctness entirely, so they "fall apart for open-ended generation" ([Eugene Yan — QA evals](https://eugeneyan.com/writing/qa-evals/); [Future AGI — BLEU vs ROUGE vs BERTScore, 2026](https://futureagi.com/blog/what-is-bleu-rouge-bertscore-2026/); [W&B — LLM evaluation metrics guide](https://wandb.ai/onlineinference/genai-research/reports/LLM-evaluation-metrics-A-comprehensive-guide-for-large-language-models--VmlldzoxMjU5ODA4NA)).

**A worked example of the divergence.** Reference: *"The board approved the merger; closing is expected in Q3."*

| Candidate | ROUGE/BLEU | BERTScore | Human |
|---|---|---|---|
| "Directors greenlit the acquisition, with completion anticipated third quarter." | **Low** (near-zero n-gram overlap) | High | Correct |
| "The board approved the merger; closing is expected in Q4." | **Very high** (one token differs) | Very high | **Wrong** — factual error |
| "The board the merger approved closing is Q3 expected the in." | High (ROUGE-1 ≈ 1.0) | Moderate | Garbage |

One metric family scores the correct paraphrase worst and the factual error best. This asymmetry — overlap metrics punish valid rephrasing and can't see meaning-inverting single-token changes — is the whole case for the metric families in §3 and §4.

**Rule of thumb:** use these only when (a) high-quality references exist, (b) the output space is *constrained* (translation, headline generation, tightly-templated summaries), and (c) you treat them as **cheap regression tripwires**, never as the final quality authority. A BLEU drop of 10 points on a fixed suite means *something changed*; a BLEU of 34 vs 36 between two prompts means nothing.

## 3. Embedding & semantic-similarity metrics

The next rung replaces token overlap with **meaning proximity**: embed the candidate and the reference (typically with a SentenceTransformers bi-encoder — [Reimers & Gurevych, SBERT, arXiv 1908.10084](https://arxiv.org/abs/1908.10084)) and score their **cosine similarity**. Variants: *semantic answer similarity* between generated and gold answer (e.g., [SemScore, arXiv 2401.17072](https://arxiv.org/abs/2401.17072)), and cross-encoder rerankers used as scorers for higher fidelity at higher cost.

**Where they earn their keep:** paraphrase-tolerant answer matching ("Paris is the capital" vs "The capital city is Paris"), deduplication and clustering of outputs and failure modes, drift detection ("are today's answers semantically far from last week's on the same inputs"), and as a cheap pre-filter before an expensive judge. They're fast (millisecond, local), deterministic given the embedding model, and give a continuous score where EM gives a cliff.

**Failure modes to respect:**

- **High similarity ≠ factual correctness.** "Revenue grew 12%" and "Revenue fell 12%" embed almost identically; embedding methods have been shown to rate semantic *opposites* as highly similar in a large fraction of adversarial cases, because negation and antonymy barely move the vector ([How Small Transformations Expose the Weakness of Semantic Similarity Measures, arXiv 2509.09714](https://arxiv.org/html/2509.09714)).
- **Cosine similarity itself is not a semantics oracle.** For some embedding models, cosine similarities are artifacts of the training objective and regularization, and can be arbitrary or misleading ([Steck et al., "Is Cosine-Similarity of Embeddings Really About Similarity?", arXiv 2403.05440](https://arxiv.org/abs/2403.05440)).
- **Threshold arbitrariness.** Is 0.83 a pass? The threshold must be calibrated per embedding model and per task against labeled examples, and silently shifts when you upgrade the embedding model — version-pin it like any dependency.

Treat semantic similarity as a **soft EM**: great for "did it say roughly the right thing," useless for "is it *true*" — factuality belongs to groundedness/faithfulness checks ([12](12-rag-evaluation.md)) or an LLM judge (§4).

## 4. LLM-as-a-judge — the deep dive

The industry-standard answer to open-ended quality: use a strong LLM, given a rubric, to score another model's output. The foundational result is **MT-Bench** ([Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena", arXiv 2306.05685](https://arxiv.org/abs/2306.05685)): GPT-4-as-judge agreed with human experts ~85% of the time — *higher* than humans agreed with each other (~81%). That single finding is why judges became the default second tier of every eval stack ([09 §2](09-evaluation-observability.md)): the ceiling on judge quality is roughly the ceiling on human-rater consistency, at a fraction of the cost and latency.

### 4.1 Three judging modes

| Mode | Setup | Best for | Watch out |
|---|---|---|---|
| **Direct (reference-free) scoring** | Judge sees input + output + criteria, emits a score | Production traces (no reference exists); tone, coherence, helpfulness | Highest variance; most bias-exposed |
| **Reference-guided scoring** | Judge also sees a gold/reference answer and scores agreement | Offline suites with golden datasets; correctness with paraphrase tolerance | Quality capped by reference quality |
| **Rubric-based scoring** | Criteria decomposed into explicit, example-anchored rubric items (often one judge call per criterion) | Anything you'll run repeatedly; regression gates | Rubric writing is real work — but it *is* the spec of "good" |

**G-Eval** ([Liu et al., arXiv 2303.16634](https://arxiv.org/abs/2303.16634)) is the canonical rubric-based recipe: give the judge the criteria, have it auto-generate chain-of-thought evaluation steps, then score via form-filling — optionally weighting the score by output-token probabilities to get a continuous value. It substantially outperformed prior metrics on summarization correlation and is now the workhorse "custom criteria" metric in eval frameworks ([Confident AI — metrics guide](https://www.confident-ai.com/blog/llm-evaluation-metrics-everything-you-need-for-llm-evaluation)).

### 4.2 Prompt design for judges

- **One criterion per judge call.** A single "rate overall quality 1–10" prompt smuggles five unstated criteria into one noisy number. Split correctness, completeness, tone, and format into separate judgments ([Hamel Husain — LLM-as-a-judge guide](https://hamel.dev/blog/posts/llm-judge/index.html)).
- **Low-precision scales beat high-precision ones.** Judges can't reliably distinguish a 6 from a 7; on 1–10 scales scores cluster in the 6–7 band, adding variance without signal. Empirically, human–LLM alignment is highest on ~0–5 scales with **explicitly labeled score points**, and binary pass/fail is the most reproducible of all ([Grading Scale Impact on LLM-as-a-Judge, arXiv 2601.03444](https://arxiv.org/pdf/2601.03444); [Evidently — LLM judges FAQ](https://www.evidentlyai.com/blog/llm-judges-faq)). Default: **binary per criterion**; use 1–5 only when triage needs "partial credit" and you have labeled data proving the judge can use the resolution.
- **Chain-of-thought before verdict.** Require reasoning first, score last, in a strict structured output format — it improves agreement and, crucially, makes judge failures debuggable (you can read *why* it scored 2).
- **Anchor the scale with few-shot examples**, including threshold cases (a 3-vs-4 boundary example does more work than three more rubric sentences) ([Galtea — judge prompts and rubrics](https://galtea.ai/blog/llm-as-a-judge-prompts-templates-rubrics-and-best-practices)).
- **Pin everything**: judge model version, temperature 0, prompt version. A judge is production code — an unpinned judge upgrade is an invisible rewrite of your quality bar.

### 4.3 Known judge biases

All documented in MT-Bench and quantified/extended by follow-up work ([Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge, arXiv 2410.02736](https://arxiv.org/pdf/2410.02736); [A Survey on LLM-as-a-Judge, arXiv 2411.15594](https://arxiv.org/abs/2411.15594)):

| Bias | Behavior | Mitigation |
|---|---|---|
| **Position bias** | In pairwise mode, the judge favors the first (or last) answer; verdicts can flip just by swapping order ([Wang et al., "LLMs are not Fair Evaluators", arXiv 2305.17926](https://arxiv.org/abs/2305.17926)) | Judge both orders; keep only consistent verdicts, count flips as ties |
| **Verbosity bias** | Longer answers score higher independent of quality; weaker judges are fooled by padded, repetitive answers ([arXiv 2306.05685](https://arxiv.org/abs/2306.05685)) | Length-controlled scoring or a length penalty; check score-vs-length correlation in your own data |
| **Self-preference / self-enhancement** | Judges rate their own (or same-family) outputs higher; linked to favoring low-perplexity, "familiar" text, and to the judge recognizing its own generations ([arXiv 2410.21819](https://arxiv.org/html/2410.21819v2); [Panickssery et al., arXiv 2404.13076](https://arxiv.org/abs/2404.13076)) | Never judge a model with itself or its sibling; use a different model family (or a judge ensemble) |
| **Style over substance** | Confident tone, good formatting, and fluent prose outscore correct-but-plain answers; authority/citation cues inflate scores even when fake | Separate criteria: judge factual correctness *reference-guided*, style *reference-free*; never one blended score |

The meta-lesson: a judge is a **model with failure modes**, not an oracle. You don't eliminate the biases; you measure and engineer around them.

### 4.4 Calibrating judges against human labels

An uncalibrated judge is an unvalidated metric. The standard loop:

```mermaid
flowchart LR
    A["Sample 50–200 outputs"] --> B["Humans label them<br/>(pass/fail per criterion)"]
    B --> C["Run judge on same set"]
    C --> D{"Agreement vs humans<br/>(TPR / TNR, Cohen's kappa)"}
    D -->|"too low"| E["Fix rubric wording,<br/>add threshold few-shots,<br/>or swap judge model"]
    E --> C
    D -->|"acceptable (e.g. >90%)"| F["Freeze judge version;<br/>re-audit on drift"]
```

Measure **agreement on a held-out labeled set** — and look at true-positive and true-negative rates separately, because a judge that passes everything has great recall of good outputs and zero value as a gate ([Hamel Husain — judge guide](https://hamel.dev/blog/posts/llm-judge/index.html); [Evidently — aligning a judge with human labels](https://www.evidentlyai.com/blog/how-to-align-llm-judge-with-human-labels)). Expect **criteria drift**: the act of grading outputs changes your definition of "good," so rubrics need versioned re-alignment, not one-time setup ([Shankar et al., "Who Validates the Validators?", arXiv 2404.12272](https://arxiv.org/abs/2404.12272)). Practitioners report reaching >90% human-judge agreement in a handful of iterations once criteria are split and anchored — the loop converges fast when each criterion is binary and specific.

### 4.5 Judge model selection & cost

Use the **strongest affordable model from a different family** than the system under test (§4.3). In practice teams run a two-speed setup:

| Tier | Judge | Volume | Optimize for |
|---|---|---|---|
| Pre-merge regression suite | Frontier model, different family, temperature 0 | Hundreds of cases per change | Agreement with human labels; auditability of CoT |
| Production trace sampling | Smaller/cheaper judge, often distilled or fine-tuned on the frontier judge's calibrated verdicts | Thousands of traces/day | Cost per verdict; throughput; drift alarms → [14](14-eval-pipelines-production.md) |

Judge cost is real but bounded: a 500-case suite at ~1K judge tokens/case is on the order of one engineer-minute of salary per run, and it replaces hours of human review — the economics, plus the MT-Bench agreement result, are *why* LLM-as-judge became the industry standard ([Comet — LLM-as-a-judge in practice](https://www.comet.com/site/blog/llm-as-a-judge/)).

## 5. Pairwise ranking — when "which is better?" beats "how good is it?"

Absolute scoring asks raters (human or LLM) to hold a stable internal scale; pairwise comparison only asks *"A or B?"* — a far easier, more reliable judgment with higher inter-rater agreement, which is exactly why MT-Bench used it and why arena-style evals scaled ([arXiv 2306.05685](https://arxiv.org/abs/2306.05685)).

The protocol: show the same prompt's two responses (anonymized, order-randomized to kill position bias), collect win/lose/tie verdicts, then aggregate many comparisons into a global ranking with the **Bradley–Terry model** — each system gets a latent strength θ, with `P(A beats B) = e^θA / (e^θA + e^θB)`, fit by maximum likelihood over all comparisons. BT is the batch, order-insensitive cousin of chess **Elo**; **Chatbot Arena** (LMSYS) runs exactly this over millions of crowdsourced human votes, with bootstrap confidence intervals on the ratings ([Chiang et al., arXiv 2403.04132](https://arxiv.org/abs/2403.04132)). Inside a platform, the same machinery answers *"prompt v2 vs v3"* or *"model A vs model B on our tasks"*: run pairwise LLM-judge comparisons across the suite and read off the BT ranking with error bars — far more sensitive to small quality deltas than comparing two noisy absolute-score averages. The costs: comparisons scale O(n²) in candidates (mitigated by active sampling), and a ranking is **relative** — pairwise tells you v3 beats v2, never whether either clears the ship bar, so pair it with calibrated absolute gates (§4.4).

One connection worth naming, then leaving: pairwise preference verdicts are the *same data structure* RLHF reward models are trained on — InstructGPT chose ranked comparisons over Likert scores precisely because annotators are more consistent at relative judgments ([Ouyang et al., arXiv 2203.02155](https://arxiv.org/abs/2203.02155)). Your eval infrastructure and your preference-data pipeline are siblings; reward-model training itself is covered in [15](15-eval-advanced-and-program.md).

## 6. Metric-selection decision guide

```mermaid
flowchart TB
    Q{"Is the output<br/>deterministically checkable?"} -->|"yes: label, ID,<br/>code+tests, SQL"| EM["Exact Match / Accuracy /<br/>P·R·F1 (+ normalization)"]
    Q -->|"no: free text"| REF{"Do gold references exist?"}
    REF -->|"yes, constrained output<br/>(translation, template)"| NG["BLEU / ROUGE as regression<br/>tripwire + BERTScore"]
    REF -->|"yes, open-ended"| SEM["Semantic similarity pre-filter<br/>+ reference-guided LLM judge"]
    REF -->|"no reference"| J["Rubric-based LLM judge<br/>(binary per criterion, calibrated)"]
    CMP{"Comparing variants?<br/>(prompts, models)"} --> PW["Pairwise judge +<br/>Bradley–Terry ranking"]
    J -.->|"and always"| CAL["Calibrate vs human labels;<br/>pin judge + prompt versions"]
    SEM -.-> CAL
```

| Task type | Recommended stack |
|---|---|
| Classification / routing / guardrail verdicts | Accuracy + per-class P/R/F1 on a labeled set |
| Structured extraction | Field-level EM (normalized) + set-level P/R/F1 |
| Closed-form QA | EM + token-F1; semantic similarity as tie-breaker |
| Translation / constrained generation | BLEU or chrF as tripwire + BERTScore + spot-check judge |
| Summarization | Reference-guided judge (coverage, faithfulness → [12](12-rag-evaluation.md)) + ROUGE only as a drift alarm |
| Open-ended generation (chat, drafting, explanation) | Rubric-based binary judges per criterion, calibrated (§4.4) |
| RAG answers | Stage-specific metrics — retrieval + faithfulness + relevancy → [12](12-rag-evaluation.md) |
| Agent runs (trajectories, tool use) | Trajectory & tool-selection metrics → [13](13-agent-evaluation.md) |
| Choosing between two prompts/models | Pairwise judge + Bradley–Terry, then absolute gates before ship |

Two composition rules. **Cheap before expensive:** deterministic checks filter first, similarity second, judges last — most regressions are caught before a judge token is spent. **Never a single number:** every task gets a small *portfolio* (a correctness signal, a quality signal, and cost/latency from the trace, per [09 §5](09-evaluation-observability.md)); one blended score is where regressions hide.

## 7. Design checklist

- [ ] Every eval task declares its metric family explicitly: checkable → classical; referenced → similarity; open-ended → judge.
- [ ] Deterministic metrics include a **normalization spec**; outputs are made checkable by construction (schemas, tests) where possible.
- [ ] BLEU/ROUGE/BERTScore appear only as **regression tripwires** on constrained tasks — never as the quality authority for open-ended generation.
- [ ] Embedding-similarity thresholds are **calibrated per task** and the embedding model is version-pinned; similarity is never used as a factuality check.
- [ ] Judges score **one criterion per call**, binary or labeled 1–5, chain-of-thought first, strict output schema.
- [ ] Judge model is a **different family** than the system under test; judge + prompt + temperature are version-pinned.
- [ ] Pairwise judging runs **both orders**; inconsistent verdicts count as ties.
- [ ] Every judge is **calibrated against human labels** (TPR/TNR on a held-out set) before it gates anything, and re-audited on rubric or model change.
- [ ] Variant comparisons (prompts, models) use **pairwise + Bradley–Terry**, backed by absolute pass/fail gates before shipping.
- [ ] Score-vs-length correlation is monitored to catch **verbosity bias** in your own judges.

→ Continue to [RAG Evaluation](12-rag-evaluation.md).
