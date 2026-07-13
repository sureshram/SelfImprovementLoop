# 13 · Advanced Evaluation & The Learning Program — Frontier Topics, Landmark Papers, and a 12-Week Path

> **The last mile of evaluation maturity is specialization — then internalization.** Beyond the pipelines of [12](12-eval-pipelines-production.md) lie the frontier disciplines: generating your own test data, training your own judges, attacking your own system, and evaluating the surfaces (safety, bias, long context, code, SQL) where generic metrics fail. This doc covers those topics, distills what the landmark papers teach a platform team, and closes with the hands-on program — four builds, a 12-week plan, and a capstone evaluation platform — that turns the dossier from reading into capability.

Related: [Evaluation & Observability](07-evaluation-observability.md) · [Eval Foundations](08-eval-foundations.md) · [Eval Metrics](09-eval-metrics.md) · [RAG Evaluation](10-rag-evaluation.md) · [Agent Evaluation](11-agent-evaluation.md) · [Eval Pipelines & Production](12-eval-pipelines-production.md) · [Benchmarks Appendix](17-benchmarks-appendix.md)

---

## 1. Advanced topics

*Scope note:* multi-turn, trajectory, and tool-calling evaluation are owned by [11 · Agent Evaluation](11-agent-evaluation.md) — everything below is orthogonal to those.

### 1.1 Synthetic dataset generation

When production traces and expert hours run out ([12 §2](12-eval-pipelines-production.md)), an LLM generates the cases. The lineage: **Self-Instruct** showed a model can bootstrap from ~175 human seed tasks into tens of thousands of instruction–response pairs ([arXiv 2212.10560](https://arxiv.org/abs/2212.10560)); **Evol-Instruct** (WizardLM) then evolved seeds along explicit axes — deepen constraints, add reasoning steps, widen breadth — to escape the "easy average case" bias of naive generation ([arXiv 2304.12244](https://arxiv.org/abs/2304.12244)). The same machinery generates *eval* cases: prompt a frontier model with your task schema, seed examples, and a target slice ("multi-constraint queries where the answer is *not* in the corpus"), then filter. The 2026 production pattern adds a verification stage — generate, auto-check (answer consistency, execution, dedup against the golden set), then human-review a sample before promotion ([synthetic data methods & stack, 2026](https://futureagi.com/blog/synthetic-data-fine-tuning-llms/); [CoT-Self-Instruct, arXiv 2507.23751](https://arxiv.org/pdf/2507.23751)). Two standing risks: synthetic cases inherit the generator's blind spots (a model won't invent the failure modes it shares with your system-under-test), and unreviewed synthetic data drifts easy — which is why [12 §2](12-eval-pipelines-production.md) requires human-in-the-loop promotion. For RAG specifically, Ragas ships knowledge-graph-based testset generation that synthesizes single- and multi-hop questions directly from your corpus ([10](10-rag-evaluation.md); [Ragas testset generation](https://docs.ragas.io/en/stable/concepts/test_data_generation/)).

### 1.2 Specialized judge models and reward models as evaluation infrastructure

A frontier API judge ([09](09-eval-metrics.md) for mechanics and biases) is expensive, rate-limited, and un-versionable when the provider silently upgrades. The alternative is an **evaluator you own**: **Prometheus 2** is the exemplar — an open-weights model fine-tuned specifically for evaluation, handling both direct assessment and pairwise ranking against user-defined rubrics, with the highest human/GPT-4 agreement among open evaluators ([arXiv 2405.01535](https://arxiv.org/abs/2405.01535)). For a platform team the appeal is operational: pinned weights (perfect [12 §3](12-eval-pipelines-production.md) versioning), self-hosted throughput for scoring millions of production traces, no data egress.

The adjacent asset is the **reward model** — RLHF's learned scorer of human preference ([InstructGPT, arXiv 2203.02155](https://arxiv.org/abs/2203.02155)) — which is evaluation infrastructure in its own right: a trained RM scores any output stream cheaply, powering trace ranking, canary comparison, and best-of-n selection. **DPO** removed the explicit RM from *training* by optimizing directly on preference pairs ([arXiv 2305.18290](https://arxiv.org/abs/2305.18290)), but the preference *dataset* remains — and it is exactly the pairwise-comparison data your eval pipeline already collects from A/B tests and annotation queues. The flywheel insight: **eval data and alignment data are the same asset.** Judge quality itself is measurable — RewardBench benchmarks reward models and judges across chat, reasoning, and safety ([arXiv 2403.13787](https://arxiv.org/abs/2403.13787)) — so "who evaluates the evaluator" has a concrete answer.

### 1.3 Adversarial testing & red teaming

Everything so far measures cooperation with honest users; red teaming measures resistance to hostile ones. **Manual** red teaming — experts probing for jailbreaks, prompt injection, data exfiltration through tool calls — finds the creative attacks but doesn't scale or regression-test. **Automated** red teaming turns attacks into a suite: Microsoft's **PyRIT** orchestrates multi-turn attack strategies (Crescendo-style gradual escalation over 5–20 turns, TAP, Skeleton Key) against a target endpoint ([Azure/PyRIT](https://github.com/Azure/PyRIT); [arXiv 2410.02828](https://arxiv.org/abs/2410.02828)); NVIDIA's **garak** runs breadth-first with dozens of probe modules spanning injection, leakage, toxicity, and hallucination ([NVIDIA/garak](https://github.com/NVIDIA/garak); [arXiv 2406.11036](https://arxiv.org/abs/2406.11036)); promptfoo's red-team mode covers 50+ vulnerability classes CI-natively ([LLM red teaming guide 2026](https://appsecsanta.com/ai-security-tools/llm-red-teaming)). The practitioner split: garak for breadth, PyRIT for multi-turn depth, promptfoo for pipeline regression ([PyRIT & garak guide](https://aminrj.com/posts/attack-patterns-red-teaming/)). Platform integration: red-team suites run as a *third lane* in the [12 §1](12-eval-pipelines-production.md) pipeline — pre-launch, after any model or guardrail change, and on a monthly/quarterly cadence because attack techniques evolve independently of your release schedule; findings become permanent regression cases exactly like production failures. Multi-turn escalation attacks matter most for agents: they defeat guardrails that score messages in isolation ([05](05-guardrails-reliability.md)).

### 1.4 Safety evaluations

Distinct from security red teaming: safety evals measure *harm in cooperative use* — dangerous advice, self-harm content, harassment enablement, CBRN uplift. The emerging shared yardstick is MLCommons' **AILuminate**, an industry-standard benchmark scoring systems across 12 hazard categories with graded (not binary) ratings ([MLCommons AILuminate](https://mlcommons.org/ailuminate/)); **HarmBench** standardizes automated-red-teaming evaluation with a fixed harness so attack and refusal results are comparable across papers ([arXiv 2402.04249](https://arxiv.org/abs/2402.04249)). A platform team needs both directions measured: harmful-compliance rate (said yes when it should have refused) *and* over-refusal rate (said no to benign requests) — the second is a product regression the safety team won't catch for you. Safety scores gate releases like any other metric, but with an asymmetric threshold: safety regressions block at deltas that quality regressions would tolerate.

### 1.5 Bias & fairness evaluation

**BBQ** (Bias Benchmark for QA) is the template: hand-built question sets across nine social-bias dimensions where each question can be answered from context (disambiguated) or forces the model to fall back on priors (ambiguous) — bias is measured as the systematic direction of those fallbacks ([arXiv 2110.08193](https://arxiv.org/abs/2110.08193)). The design lesson transfers directly to domain evals: measure behavior *under ambiguity*, because that's where the model's priors — and your liability — live. For enterprise systems, complement benchmark scores with **counterfactual slice testing** on your own golden set: swap names, dialects, and demographic markers in otherwise-identical cases and alarm on output deltas, reported per-slice like every other [12 §2](12-eval-pipelines-production.md) stratification. For customer-facing regulated surfaces (lending, hiring, insurance) this stops being optional and becomes compliance evidence.

### 1.6 Long-context evaluation

**Needle-in-a-haystack** (plant a fact at varying depths in a long context, ask for it back) is the famous demo and a weak measurement: it tests recall of one planted literal, and near-perfect NIAH scores routinely coexist with collapse on anything harder — single-needle scores overstate production capability substantially because real workloads are multi-needle and aggregative ([NIAH and beyond, 2026](https://www.digitalapplied.com/blog/long-context-retrieval-needle-in-haystack-2026)). **RULER** is the sharper instrument: 13 synthetic tasks (multi-key/multi-value retrieval, variable tracking, aggregation, QA) at configurable lengths, yielding an **effective context length** — the length where performance actually holds. RULER found only about half of models claiming 32K+ maintained performance at that length ([arXiv 2404.06654](https://arxiv.org/abs/2404.06654)); HELMET extends the same idea across realistic application categories ([arXiv 2410.02694](https://arxiv.org/abs/2410.02694)). Platform relevance: effective-vs-claimed context is exactly the "context rot" the harness engineers around ([01 §3](01-research-foundations.md)) — run RULER-style probes at *your* deployed context lengths before trusting a model's advertised window, and re-run on every model swap.

### 1.7 Code-generation evaluation

Code is the lucky modality: outputs are **executable**, so evaluation can be objective. **HumanEval** established the pattern — 164 hand-written problems, generated code judged by hidden unit tests — and defined **pass@k**: the probability that at least one of k samples passes, estimated with the paper's unbiased estimator rather than naive resampling ([Codex paper, arXiv 2107.03374](https://arxiv.org/abs/2107.03374)). pass@1 measures deployment reality (one shot must work); pass@k with k>1 measures capability given selection — the gap between them is what verifiers and best-of-n buy you. Caveat: execution-based eval is only as strong as its tests — EvalPlus showed HumanEval's tests were weak enough that scores dropped sharply under 80× test augmentation ([arXiv 2305.01210](https://arxiv.org/abs/2305.01210)). For your own code-agent evals, the recipe is sandboxed execution ([06](06-extension-layer.md)) + rigorous test suites + repo-realistic tasks; the public repo-scale benchmark, SWE-bench, lives in [17](17-benchmarks-appendix.md).

### 1.8 SQL / text-to-SQL evaluation

The metric that matters is **execution accuracy** — run predicted and gold SQL against the live database and compare result sets — because string-matching SQL fails on the many syntactically different, semantically identical queries. **Spider** established cross-domain generalization (10K+ questions over 200 databases, unseen schemas at test time — [arXiv 1809.08887](https://arxiv.org/abs/1809.08887)); **BIRD** made it enterprise-realistic with 95 large, *dirty* databases, external-knowledge requirements, and efficiency scoring — where human experts hit ~93% while early GPT-4 managed ~52% ([arXiv 2305.03111](https://arxiv.org/abs/2305.03111)), with 2025 SOTA around ~72% ([Snowflake Arctic-Text2SQL-R1](https://www.snowflake.com/en/blog/engineering/arctic-text2sql-r1-sql-generation-benchmark/)). Then the trust caveat, rhyming with [17 §3](17-benchmarks-appendix.md): a VLDB 2026 audit found pervasive annotation errors — ~53% of sampled BIRD tasks affected, and binary execution-match agreeing with human experts only ~62% of the time ([arXiv 2601.08778](https://arxiv.org/html/2601.08778v3)). Lesson for your NL→SQL surface: build execution-based evals on *your* schemas with hand-verified gold results, score result-set equivalence (not exact match), and audit the gold answers — the benchmark's biggest failure mode was wrong answer keys, and yours will be too.

## 2. Landmark papers — what each teaches a platform team

| Paper | Problem | Method | Limits | Production lesson |
|-------|---------|--------|--------|-------------------|
| **HELM** ([arXiv 2211.09110](https://arxiv.org/abs/2211.09110)) | Single-number benchmarks hide trade-offs | Evaluate every model on every scenario × 7 metrics (accuracy, calibration, robustness, fairness, bias, toxicity, efficiency) | Enormous compute; scenarios age | Evaluation is a **matrix, not a number** — [07 §5](07-evaluation-observability.md)'s multi-dimensionality has a canonical ancestor |
| **Judging LLM-as-a-Judge / MT-Bench & Chatbot Arena** ([arXiv 2306.05685](https://arxiv.org/abs/2306.05685)) | Human eval doesn't scale for open-ended chat | GPT-4 judges multi-turn answers; validated ~80%+ agreement with humans; named position/verbosity/self-enhancement biases | Bias mitigations are partial; judge ceiling effects | LLM judges are **usable but must be calibrated against humans** and bias-controlled — mechanics in [09](09-eval-metrics.md) |
| **Chatbot Arena** ([arXiv 2403.04132](https://arxiv.org/abs/2403.04132)) | Static test sets leak and saturate | Live crowdsourced pairwise battles → Elo-style ranking | Voter population skews; style over substance | Preference under real usage is the ultimate metric — but *whose* preference defines your product; pairwise > absolute ([09](09-eval-metrics.md)) |
| **Arena-Hard** ([arXiv 2406.11939](https://arxiv.org/abs/2406.11939)) | Arena is slow and public; MT-Bench saturated | Auto-pipeline (BenchBuilder) distills hard Arena prompts into a 500-prompt judge-scored benchmark; measures its own **separability** & agreement | Inherits judge biases; English-centric | You can **manufacture a hard internal benchmark from your own traffic** — and should measure your eval's ability to separate systems, not just score them |
| **TruthfulQA** ([arXiv 2109.07958](https://arxiv.org/abs/2109.07958)) | Models repeat human misconceptions fluently | 817 questions targeting imitative falsehoods; larger models were initially *less* truthful | Adversarial-by-construction; partly saturated | Fluency ≠ truth, and **scaling doesn't automatically fix learned falsehoods** — you must measure truthfulness directly |
| **MMLU** ([arXiv 2009.03300](https://arxiv.org/abs/2009.03300)) | No broad knowledge yardstick | 57-subject multiple-choice exam corpus | Contamination, flawed keys, saturated at frontier; multiple-choice ≠ generation | The lifecycle warning: every static benchmark **saturates and contaminates** — plan your internal suites' retirement the day you adopt them ([12 §2](12-eval-pipelines-production.md) refresh cadence) |
| **SimpleQA** ([OpenAI](https://openai.com/index/introducing-simpleqa/); [arXiv 2411.04368](https://arxiv.org/abs/2411.04368)) | Factuality + calibration in short answers | 4,326 adversarially-collected questions; graded correct / incorrect / **not attempted** | Short-form, parametric knowledge only | The three-way grading is the keeper: **rewarding abstention** measures whether the model knows what it knows — adopt it in your rubrics ([09](09-eval-metrics.md)); even the gold keys needed fixing later ([SimpleQA Verified, arXiv 2509.07968](https://huggingface.co/papers/2509.07968)) |

One-line pointers: the **Ragas** paper and RAG metric suite are covered in [10](10-rag-evaluation.md); **GAIA** and **SWE-bench** as agent benchmarks are covered in [17](17-benchmarks-appendix.md).

## 3. Recommended tooling stack

Reconciled with the platform picks in [07 §4](07-evaluation-observability.md) and [12 §6](12-eval-pipelines-production.md) — this is the category map, not a new opinion:

| Category | Tools | Notes |
|----------|-------|-------|
| Evaluation framework (offline + CI) | DeepEval, promptfoo, OpenAI Evals, Braintrust `autoevals` | Eval-as-test in pytest/CI ([12 §1](12-eval-pipelines-production.md)) |
| Experiment tracking & run comparison | Braintrust, Langfuse runs, MLflow, W&B Weave | Trifecta-pinned runs ([12 §3](12-eval-pipelines-production.md)) |
| Observability / tracing | OTel GenAI + Langfuse / LangSmith / Phoenix / Helicone | Full landscape in [12 §6](12-eval-pipelines-production.md) |
| RAG evaluation | Ragas, ARES, TruLens | Metrics and mechanics in [10](10-rag-evaluation.md) |
| Agent evaluation | Framework table in [11](11-agent-evaluation.md) | Trajectory, tool-choice, multi-turn |
| Red teaming / safety | PyRIT, garak, promptfoo red-team, HarmBench harness | §1.3–1.4 above |
| Benchmark datasets | HELM scenarios, MMLU, TruthfulQA, SimpleQA, RULER, BIRD, HumanEval(+)  | Directional signal only — the gate is your own suite ([17 §3](17-benchmarks-appendix.md)) |
| Labeling & annotation | **Label Studio** ([labelstud.io](https://labelstud.io/)), **Argilla** ([argilla.io](https://argilla.io/), HF-acquired) | Human review queues for golden-set promotion and judge calibration |
| Judge models (self-hosted) | Prometheus 2, tuned open-weights + RewardBench for judge QA | §1.2 above |
| Visualization / dashboards | Platform-native dashboards; Grafana on OTel metrics for ops overlays | Trend lines per slice, per version |

## 4. Hands-on projects

Four progressive builds; each produces a running artifact and exercises a specific band of the dossier.

1. **Chatbot eval harness** *(exercises [08](08-eval-foundations.md)–[09](09-eval-metrics.md)).* Assemble 100 questions with ground-truth answers for a chatbot domain; implement auto-scoring (exact/semantic match + an LLM judge with a written rubric); run a human-review pass on 25 cases and compute human–judge agreement; ship a regression dashboard comparing two prompt versions. **Deliverables:** dataset file (versioned), scorer module, agreement report, dashboard. The agreement number is the point — it tells you whether your judge can be trusted before anything is built on it.
2. **RAG evaluation** *(exercises [10](10-rag-evaluation.md)).* Index a real corpus (e.g., your own docs); generate a testset (Ragas, §1.1); measure retrieval quality (recall/precision@k) separately from generation (faithfulness, answer relevancy); then swap embedding models and re-run. **Deliverables:** per-stage metric report, embedding-model comparison table, three promoted hard cases. The lesson: per-stage attribution — knowing *which* stage lost the points.
3. **Agent evaluation** *(exercises [11](11-agent-evaluation.md)).* Build a small agent with three tools (web search, database query, calculator); write 30 tasks with known-correct tool paths; score tool selection, task completion, latency, and cost per task; add three adversarial tasks where the right answer is "refuse or ask." **Deliverables:** trajectory scorer, per-task cost/latency table, failure taxonomy. The lesson: agent quality is a property of the *path*, not just the answer.
4. **CI/CD for AI** *(exercises [12](12-eval-pipelines-production.md)).* Wire project 1's or 3's suite into GitHub Actions: PR-triggered runs, baseline comparison with thresholds, regression report posted as a PR comment, artifacts uploaded, merge blocked on failure. **Deliverables:** the workflow YAML, a demonstrably-blocked PR, a passing one. The lesson: the gate only exists when it can actually say no.

## 5. The 12-week learning plan, and the capstone

| Weeks | Focus | Dossier docs | Output |
|-------|-------|--------------|--------|
| 1–2 | Foundations: why evals, terminology, the four types | [08](08-eval-foundations.md) | Written eval charter for one real use case |
| 3–4 | Metrics & LLM-as-judge: rubrics, biases, pairwise/Elo | [09](09-eval-metrics.md) | Calibrated judge + agreement study (project 1) |
| 5–6 | RAG evaluation: per-stage metrics, testset generation | [10](10-rag-evaluation.md) | Project 2 complete |
| 7–8 | Agent evaluation: trajectories, tools, multi-turn | [11](11-agent-evaluation.md) | Project 3 complete |
| 9 | Pipelines & production: CI/CD, versioning, online signals | [12](12-eval-pipelines-production.md) | Project 4 complete |
| 10 | Advanced topics: synthetic data, red teaming, safety, long-context, code/SQL | [13 §1](13-eval-advanced-and-program.md) | Red-team run + synthetic-data expansion of project 1's dataset |
| 11 | Integration: pipeline build hardening | [12](12-eval-pipelines-production.md), [16](16-reference-architecture.md) | Capstone skeleton running end-to-end |
| 12 | Papers week: read §2's landmarks; **replicate one published eval** (e.g., MT-Bench judging on 20 prompts, or a RULER length-sweep on one model) | [13 §2](13-eval-advanced-and-program.md), [17](17-benchmarks-appendix.md) | Replication memo: where your numbers diverged and why |

**Capstone — an AI Evaluation Platform.** The platform-engineering-leader's capstone: not another chatbot, but the *system that judges them* — a working miniature of pillar ⑤ and the flywheel's gate ([16 §3](16-reference-architecture.md)).

```mermaid
flowchart TB
    subgraph Data["Dataset layer"]
        DS["Golden datasets<br/>versioned + sliced"]
        Syn["Synthetic generator<br/>+ review queue"]
    end
    subgraph Engine["Eval engine"]
        Batch["Offline batch runner<br/>(pinned prompt/model/dataset/judge)"]
        Judge["LLM-judge scoring"]
        RAGm["RAG metrics"]
        Traj["Agent trajectory eval"]
    end
    subgraph Verdict["Verdict layer"]
        Reg["Regression detection<br/>across prompt & model versions"]
        CostT["Cost / latency / token tracking"]
        Dash["Trend dashboards<br/>per slice, per version"]
    end
    GH["GitHub Actions<br/>PR gate"]
    Syn --> DS --> Batch
    Batch --> Judge & RAGm & Traj --> Reg
    Batch --> CostT
    Reg --> Dash
    CostT --> Dash
    Reg --> GH
```

Required capabilities, each mapped to where the dossier specifies it: dataset management & versioning ([12 §2–3](12-eval-pipelines-production.md)); offline batch eval runs with full trifecta pinning ([12 §3](12-eval-pipelines-production.md)); LLM-judge scoring with a calibration record ([09](09-eval-metrics.md)); RAG metrics ([10](10-rag-evaluation.md)); agent trajectory eval ([11](11-agent-evaluation.md)); regression detection across prompt and model versions with confidence intervals ([12 §4](12-eval-pipelines-production.md)); cost/latency/token tracking per run; GitHub Actions integration as the gate ([12 §1](12-eval-pipelines-production.md)); and trend dashboards per slice and version. Build it on the OTel + OSS stack from §3 rather than from scratch — the exercise is *integration and judgment*, which is precisely the part [12 §6](12-eval-pipelines-production.md) said you can't buy.

## 6. Design checklist

- [ ] Synthetic eval cases go through **generate → auto-verify → human-review** before entering the golden set; generator blind spots are assumed, not debated.
- [ ] Judge infrastructure is **owned or ownable**: a pinned self-hosted evaluator (Prometheus-class) or a version-pinned API judge, with judge quality itself measured (RewardBench-style).
- [ ] Preference data from A/B tests and annotation queues is **retained as a dual-use asset** (evaluation + future DPO/RLHF).
- [ ] Automated **red teaming (garak breadth + PyRIT depth) runs as a third CI lane** — pre-launch, on model/guardrail change, and on a calendar cadence; findings become permanent regression cases.
- [ ] Safety evals score **both harmful-compliance and over-refusal**, with asymmetric (stricter) gating thresholds.
- [ ] Bias is tested **under ambiguity** (BBQ-style) plus counterfactual slice swaps on your own golden set.
- [ ] Long-context claims are verified with **RULER-style effective-length probes at your deployed context sizes**, re-run on every model swap.
- [ ] Code and SQL surfaces use **execution-based eval** (sandboxed tests; result-set equivalence) with audited gold answers — the benchmark literature's top failure mode is wrong answer keys.
- [ ] Every landmark-paper lesson has a local instantiation: multi-dimensional matrices (HELM), calibrated judges (MT-Bench), separability-measured internal benchmarks (Arena-Hard), abstention-aware grading (SimpleQA), and planned benchmark retirement (MMLU).
- [ ] The team has **built, not just read**: the four projects shipped, and the capstone eval platform gates a real change end-to-end.

→ Continue to [Reference Architecture](16-reference-architecture.md).
