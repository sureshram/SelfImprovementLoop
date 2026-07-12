# 08 · Eval Foundations — Why AI Systems Can't Be Unit-Tested, and What Replaces Testing

> **Thesis.** Traditional testing assumes a deterministic function, a single correct output, and a failure that reproduces. LLM systems violate all three, so the unit-test contract — `assertEqual(f(x), y)` — is unenforceable against them. The replacement is not "no testing" but a stronger discipline: **evaluation**, which trades boolean assertions on exact outputs for *scored judgments over distributions of outputs*. This doc builds that discipline from first principles: why it's necessary, the vocabulary, the four evaluation types, and the deterministic-vs-subjective spectrum every mature eval suite spans.

Related: [Evaluation & Observability (pillar overview)](07-evaluation-observability.md) · [Eval Metrics](09-eval-metrics.md) · [Guardrails & Reliability](05-guardrails-reliability.md)

---

## 1. Six properties that break traditional testing

A conventional test suite works because software is a *function*: same input, same output, forever, until someone changes the code. Every property below breaks one load-bearing assumption of that model. Together they explain why teams that ship LLM features with only unit tests end up "catching issues only in production, where fixing one failure creates others" ([Anthropic — Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).

**1.1 Non-determinism — even at temperature 0.** Setting `temperature=0` makes token *selection* greedy, but it does not make the *logits* reproducible. Thinking Machines showed the dominant cause is not GPU floating-point noise per se but **batch-variance**: inference servers dynamically batch concurrent requests, the reduction kernels change shape with batch size, and floating-point non-associativity then yields numerically different logits for the identical prompt — your output depends on who else is hitting the API at that moment ([Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)). Batch-invariant kernels exist but cost ~34–61% throughput, so no commercial API offers bit-exact replies. Engineering consequence: **a "flaky test" is the steady state, not a bug to fix**. Any check you write must be robust to the answer being differently worded — or differently *reasoned* — on every run, and single-shot pass/fail must give way to pass-rates over repeated trials ([Anthropic — statistical approach to model evals](https://www.anthropic.com/research/statistical-approach-to-model-evals); reliability distributions in [07 §2](07-evaluation-observability.md)).

**1.2 No single correct output.** "Summarize this incident report" has thousands of acceptable outputs and infinitely many wrong ones, and the acceptable set can't be enumerated in advance. Correctness becomes *semantic equivalence to an intent*, not string equality — which is precisely what `assertEqual` cannot express. This is why exact-match graders only cover the narrow slice of tasks with closed-form answers, and everything else needs a scoring function — code heuristics, human judgment, or a judge model ([Anthropic — Create strong empirical evaluations](https://docs.claude.com/en/docs/test-and-evaluate/develop-tests)).

**1.3 Hallucination is structural, not a bug to patch.** Models produce fluent, confident falsehoods because standard training and benchmark grading *reward guessing over abstaining* — a model that says "I don't know" scores worse on accuracy leaderboards than one that guesses plausibly ([Kalai et al., Why Language Models Hallucinate, arXiv 2509.04664](https://arxiv.org/abs/2509.04664)). You cannot regression-test away a behavior the optimization pressure keeps reintroducing; you can only *measure its rate* on your task distribution and gate deployments on that rate.

**1.4 Context windows degrade before they overflow.** Chroma's "context rot" study found all 18 frontier models tested degrade non-uniformly as input length grows — accuracy can drop 30%+ well inside the advertised window, worst when relevant material sits mid-context or is semantically close to distractors ([Chroma Research — Context Rot](https://research.trychroma.com/context-rot); design tenet 2 in [00 §3](00-overview.md)). So a pipeline that passes tests at 5K tokens of context is *unverified* at 80K: behavior is a function of context *size and composition*, an input dimension traditional tests never varied.

**1.5 Prompt engineering is not a quality lever without measurement.** Prompts are the code you edit most and the code with the least-local effects: a phrase added to fix one failure silently shifts behavior on inputs you never looked at. Anthropic's own guidance is blunt that prompt engineering is *empirical* — you need evals in place before iterating on prompts, or you are doing whack-a-mole by vibes ([Anthropic prompt/eval docs](https://docs.claude.com/en/docs/test-and-evaluate/develop-tests)). Hamel Husain's field observation from dozens of AI products: teams stuck endlessly tweaking prompts without an evaluation system are the ones that never get past the demo ([Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)).

**1.6 Compound systems multiply the failure surface.** Production LLM systems are pipelines, and each stage adds failure modes that are *semantic*, not exceptional — nothing throws; the system just quietly does the wrong thing:

- **Tool calling** — wrong function selected, hallucinated parameters, type mismatches, calling a tool that was never provided; the Berkeley Function-Calling Leaderboard exists precisely because these must be measured, and it dedicates a whole category to *relevance detection*: does the model refrain when no tool fits? ([BFCL, Gorilla team](https://gorilla.cs.berkeley.edu/leaderboard.html))
- **RAG** — missing content in the corpus, correct document ranked too low, right context retrieved but ignored in generation: the canonical "seven failure points," each needing its own per-stage metric ([Barnett et al., arXiv 2401.05856](https://arxiv.org/abs/2401.05856)). Full treatment in [10 · RAG Evaluation](10-rag-evaluation.md).
- **Agents** — the Berkeley MAST taxonomy of 14 multi-agent failure modes found the majority stem from specification and coordination breakdowns (ignoring task constraints, losing state, premature termination), not model incapacity ([Why Do Multi-Agent LLM Systems Fail?, arXiv 2503.13657](https://arxiv.org/abs/2503.13657)). Full treatment in [11 · Agent Evaluation](11-agent-evaluation.md).

### 1.7 The argument, compressed: evals are the new tests

A unit test is a *point assertion on a deterministic function*. An eval is a *statistical measurement of a stochastic system against an intent*. The engineering role is identical — encode the spec, catch regressions, enable fearless refactoring — but every element of the contract generalizes:

```mermaid
flowchart LR
    subgraph UT["Unit test (deterministic software)"]
        direction TB
        A1["one input"] --> A2["f(x)"] --> A3["assertEqual(output, expected)"] --> A4["boolean: pass / fail"]
    end
    subgraph EV["Eval (LLM system)"]
        direction TB
        B1["dataset of cases<br/>(real + edge-case inputs)"] --> B2["system under test<br/>(n trials per case)"] --> B3["grader: code / judge / human<br/>scores vs. intent"] --> B4["score distribution<br/>vs. threshold gate"]
    end
    UT -. "generalizes to" .- EV
```

The mapping is exact: the *test case* becomes a **dataset**, the *assertion* becomes a **grader** (an eval is "input + execution + grading logic" — [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)), the *boolean* becomes a **score with a threshold**, and the *green build* becomes a **regression gate** ([07 §2–3](07-evaluation-observability.md)). Your test-pyramid instincts survive the transfer — cheap deterministic checks at the base, expensive judgment at the tip — but the judges and the cost curve swap out ([Pragmatic Engineer — a pragmatic guide to LLM evals](https://newsletter.pragmaticengineer.com/p/evals); [Langfuse — LLM testing guide](https://langfuse.com/blog/2025-10-21-testing-llm-applications)). And exactly as with tests, the payoff is iteration speed: OpenAI frames evals as the thing that makes an application "resilient to code and model changes" ([evals guide](https://developers.openai.com/api/docs/guides/evals)), and its production case studies show teams designing the eval *before* the feature — eval-driven development as the LLM analogue of TDD ([Eval-Driven System Design cookbook](https://developers.openai.com/cookbook/examples/partners/eval_driven_system_design/receipt_inspection)). Hamel Husain's summary stands as the field's consensus: the difference between a demo and a product is the evaluation system, not the model ([Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)).

## 2. Terminology — a working vocabulary

The words get used loosely; the platform should not. Precise definitions, with the relationships that matter:

| Term | Definition | Relationship / gotcha |
|------|------------|----------------------|
| **Benchmark** | A *public, standardized* dataset + scoring protocol for comparing **models** (MMLU, SWE-bench, BFCL) | Measures the model in general, not your system on your task. Subject to contamination and gaming — see [15 §3](15-benchmarks-appendix.md). Never your deploy gate. |
| **Evaluation (eval)** | A *task-specific* measurement of **your system**: dataset → execution → grader → score ([OpenAI](https://developers.openai.com/api/docs/guides/evals); [HF Evaluation Guidebook](https://huggingface.co/spaces/OpenEvals/evaluation-guidebook)) | The private, task-grounded counterpart of a benchmark. What this six-doc arc is about. |
| **Regression test** | An eval case pinned from a *previously fixed failure*, re-run on every change | The production-to-fix loop of [07 §3](07-evaluation-observability.md): every bug becomes a dataset row. |
| **Ground truth** | The verified-correct answer (or verified-correct *label*) for an input | Exists for extraction/classification; often *doesn't exist* for generation — then you grade against criteria, not a reference. |
| **Human preference** | Which of two-or-more outputs a person prefers, without asserting either is "correct" | The signal of last resort when ground truth is undefined; also what judge models are calibrated against. |
| **Judge model (LLM-as-a-judge)** | An LLM prompted with a rubric to score another LLM's output | Scalable proxy for human judgment; must itself be validated against human labels ([Zheng et al., arXiv 2306.05685](https://arxiv.org/abs/2306.05685)). §4.4 below; biases and calibration in [09](09-eval-metrics.md). |
| **Pairwise comparison** | Grading by choosing the better of two outputs rather than scoring one absolutely | Humans and judge models are both more consistent at relative than absolute judgment. Ranking mechanics (Elo, Bradley–Terry) in [09](09-eval-metrics.md). |
| **Golden dataset** | A curated, versioned set of inputs (+ ground truth or grading criteria) that defines "good" for your task — the executable spec | Built from real traffic and failures, not synthetic guesses ([Hamel Husain](https://hamel.dev/blog/posts/evals/)). Curation, sizing, and versioning practice in [12](12-eval-pipelines-production.md). |

One distinction is worth flagging because it's the most common confusion: **a benchmark tells you which model to start with; an eval tells you whether your system works.** A model at the top of BFCL can still fail your tool-calling flow, because your tools, schemas, and users are not in its test set ([07 §5](07-evaluation-observability.md)).

### 2.1 Anatomy of a single eval

Inside one eval, Anthropic's agent-eval vocabulary is worth adopting verbatim, because it separates concerns that teams habitually blur ([Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)):

- **Task** — one test: defined input, environment, and success criteria.
- **Trial** — one attempt at a task. Because of §1.1, a task is run as *n trials*, and the unit of reporting is the per-task pass rate. (Whether you need pass@k — "at least one of k succeeds" — or the far stricter pass^k — "all k succeed" — is a product decision; the metrics diverge sharply as k grows. Formal treatment in [09](09-eval-metrics.md).)
- **Grader** — the scoring logic, typically several assertions per task, each independently code-, judge-, or human-scored.
- **Transcript** — the full record of one trial: outputs, tool calls, reasoning. This is exactly the trace of [07 §1](07-evaluation-observability.md) — evaluation and observability share one data model.
- **Outcome** — the final *state of the environment*, as distinct from what the model *said*. For agents, grade the outcome: an agent that claims it filed the ticket did not necessarily file the ticket.

## 3. The four evaluation types

Every evaluation you will ever run is one of four types, distinguished by *where the data comes from* and *who does the judging* ([Anthropic grader taxonomy](https://docs.claude.com/en/docs/test-and-evaluate/develop-tests); [Google — Agents Companion whitepaper](https://www.kaggle.com/whitepaper-agent-companion); [Evidently — how 7 companies evaluate LLM systems](https://www.evidentlyai.com/blog/llm-evaluation-examples)).

**3.1 Offline batch evaluation** — run a fixed dataset through the system, score every output, compare against the last run. This is the workhorse: deterministic in *procedure* (same data, same graders) even though the system under test is not, which is what makes before/after comparison meaningful. It answers "did this change make the system better or worse on the cases we care about?" — the pre-merge gate of [07 §2](07-evaluation-observability.md). Its blind spot: it only measures what's in the dataset, and production traffic drifts away from any fixed dataset.

**3.2 Online evaluation** — measuring the live system on real users. The signals are largely *behavioral by-products* rather than explicit scores: task success and completion rate, user retries and rephrasings (the strongest cheap proxy for "the answer was bad"), abandonment mid-flow, thumbs-up/down, escalation to a human, plus latency and cost per interaction. Hamel Husain calls this Level 3 — A/B testing — and notes most teams need it *after* they have offline evals working, not instead ([Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)). Online evaluation is the only type that measures what users actually experience; it is also slow, noisy, and runs on your customers. Mechanics — sampling, guardrail metrics, feedback capture — live in [12](12-eval-pipelines-production.md).

**3.3 Human evaluation** — people scoring outputs for correctness, usefulness, tone, and safety. It is the gold standard and the calibration source for everything else, and it is mandatory in three situations: when the judgment requires domain expertise (legal, medical, financial), when you are *bootstrapping* — you cannot write a grader for a quality bar you haven't articulated, and reviewing ~50–100 real transcripts is how you discover your actual failure modes ([Hamel Husain](https://hamel.dev/blog/posts/evals/); [Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)) — and when validating that a judge model agrees with humans at all. Doing it credibly is an engineering discipline of its own: written annotation guidelines with worked examples, calibration rounds, and **inter-annotator agreement** (Cohen's κ for two raters, Krippendorff's α at scale) tracked continuously — if your humans agree at κ ≈ 0.4, your "ground truth" is mush and no automated grader can be validated against it ([IAA guide for LLM evaluation](https://datavlab.ai/post/inter-annotator-agreement-llm-evaluation-guide)). Human review does not scale; its job is to *mint the standard* the scalable methods are held to.

**3.4 LLM-as-a-judge** — a strong model prompted with a rubric to grade another model's output; the scaling bridge between code graders (cheap, rigid) and humans (nuanced, unscalable). The pattern was legitimized by Zheng et al., who showed GPT-4 agreeing with crowdsourced human preferences over 80% of the time — the same rate humans agree with each other ([MT-Bench / Chatbot Arena, arXiv 2306.05685](https://arxiv.org/abs/2306.05685)). Concretely: to eval a support bot, a judge prompt takes `(user question, retrieved policy, bot answer)` and returns `{grounded: yes/no, resolves_question: yes/no, tone: 1–5}` with a required reasoning field — Anthropic's docs note that making the judge reason before scoring measurably improves grading on complex judgments ([Create strong empirical evaluations](https://docs.claude.com/en/docs/test-and-evaluate/develop-tests)). Judges are graders, not oracles: they carry position, verbosity, and self-preference biases and must be calibrated against human labels before you trust them — the full mechanics are [09](09-eval-metrics.md)'s subject.

When to reach for which:

```mermaid
flowchart TD
    Q{"Is there a single<br/>verifiable answer?"} -->|yes| Code["Code-based grading<br/>(exact match, schema, execution)<br/>→ offline batch, run everywhere"]
    Q -->|no| Q2{"Can the quality bar<br/>be written as a rubric?"}
    Q2 -->|"not yet"| Human["Human evaluation<br/>read transcripts, write guidelines,<br/>measure agreement (κ)"]
    Q2 -->|yes| Judge["LLM-as-a-judge<br/>rubric grading at scale,<br/>calibrated vs. human labels"]
    Human -->|"rubric emerges"| Judge
    Judge -->|"spot-check sample"| Human
    Code & Judge --> Off["Offline suite = pre-merge gate"]
    Off -->|"ship"| On["Online evaluation<br/>success · retries · abandonment ·<br/>latency · cost"]
    On -->|"new failures → dataset"| Off
```

Side by side:

| | **Offline batch** | **Online** | **Human** | **LLM-as-a-judge** |
|---|---|---|---|---|
| Data source | Curated dataset | Live traffic | Sampled transcripts | Either |
| Who judges | Code graders (+ judges) | User behavior | Domain experts / annotators | A calibrated model |
| Speed / cost | Minutes; cheap | Days–weeks; runs on customers | Slow; expensive | Fast; per-call LLM cost |
| Best at | Regression gating pre-merge | What users actually experience; drift | Minting the quality standard; expert domains | Applying a rubric at scale |
| Blind spot | Only what's in the dataset | Noisy, confounded, lagging | Doesn't scale; fatigue and drift | Judge bias; needs calibration |
| Deep dive | this doc + [12](12-eval-pipelines-production.md) | [12](12-eval-pipelines-production.md) | this doc | [09](09-eval-metrics.md) |

The types compose rather than compete: offline suites gate changes, online signals find the failures your dataset missed, humans define the standard, and judges apply that standard at machine speed. A team using only one type is either blind (offline-only: no drift detection) or slow (human-only: no iteration speed). Note also what the four types share: all of them consume **transcripts/traces** and produce **scores attached to a system version** — which is why the observability spine ([07 §1](07-evaluation-observability.md)) is a prerequisite for all four, not a fifth thing.

## 4. Deterministic vs. subjective metrics — the spectrum

Metrics live on a spectrum from *deterministic* (a program computes the score; same output, same score, forever) to *subjective* (the score is a judgment):

- **Fully deterministic** — exact match against ground truth; JSON schema validity; the code compiles / tests pass; the tool call names a real function with well-typed arguments; regex/contains checks; latency and cost. Cheap, perfectly reliable, uncheatable — and blind to meaning.
- **Deterministic proxies for meaning** — string-overlap and embedding-similarity scores. Reproducible but only loosely correlated with quality; Eugene Yan's survey of task-specific evals catalogs where these proxies work and where they mislead ([Task-Specific LLM Evals that Do & Don't Work](https://eugeneyan.com/writing/evals/)).
- **Subjective, automated** — LLM-judge rubric scores for faithfulness, helpfulness, tone. Semantically aware, but now the *grader* has a variance and a bias budget of its own.
- **Subjective, human** — expert ratings and preferences. The most valid signal and the least scalable; validity itself is only as good as measured inter-annotator agreement.

The maturity pattern is not "graduate from deterministic to subjective" — it's **push every criterion as far toward the deterministic end as it can go without losing validity, and spend judgment only on what's left**. Anthropic's guidance is explicit: prefer the fastest, most reliable, most scalable grading method available, and prefer many questions with slightly-lower-signal automated grading over few questions with hand-grading ([Create strong empirical evaluations](https://docs.claude.com/en/docs/test-and-evaluate/develop-tests)). Two structural tricks do most of the work. First, **decompose**: "is this a good support reply?" is subjective, but it factors into schema-valid (deterministic) + cites a real policy doc (deterministic) + no forbidden phrases (deterministic) + grounded and empathetic (judge) — and mature teams' suites are mostly the deterministic majority with a thin judged layer on top, mirroring Hamel's Level 1 → Level 2 progression ([hamel.dev](https://hamel.dev/blog/posts/evals/)). Second, **design for gradability**: restructure the task so more of it is deterministically checkable — force structured output, make the agent produce a verifiable artifact (a diff, a query, a citation) rather than free prose. If a behavior can't be evaluated even in principle, treat that as a product-spec smell, not an eval-tooling gap ([Hamel Husain — "It's hard to eval" is a product smell](https://hamelhusain.substack.com/p/its-hard-to-eval-is-a-product-smell)).

The deterministic end also never stops paying rent: it runs on every trial of every case at near-zero cost, it's immune to judge drift, and it anchors the subjective layer — when the judge says quality improved but schema-validity dropped, you investigate the judge.

## 5. Design checklist

- [ ] No one on the team expects `assertEqual` semantics from the system; every quality claim is a **rate over repeated trials**, not a single-shot pass.
- [ ] Every LLM-touching feature has an **offline eval dataset before it ships** — built from real inputs and observed failures, not invented cases.
- [ ] **Benchmarks pick the model; evals gate the system** — no public leaderboard number appears in a deploy decision ([15 §4](15-benchmarks-appendix.md)).
- [ ] The team vocabulary distinguishes benchmark / eval / regression test / ground truth / preference — and the golden dataset is treated as the **executable spec**.
- [ ] All four eval types are deliberately placed: offline gates changes, online detects drift, humans mint the standard, judges scale it.
- [ ] Human evaluation has **written guidelines and measured inter-annotator agreement** (κ/α) — no agreement number, no "ground truth."
- [ ] Every judge model is **calibrated against human labels** before its scores gate anything ([09](09-eval-metrics.md)).
- [ ] Each quality criterion is **decomposed** so deterministic checks carry the bulk and judgment covers only the irreducibly subjective residue.
- [ ] Outputs are **designed for gradability** (structured formats, verifiable artifacts); "we can't eval this" triggers a product-spec review, not resignation.
- [ ] Failures found by online signals or human review **flow back into the offline dataset** — the regression loop of [07 §3](07-evaluation-observability.md).

→ Continue to [Eval Metrics](09-eval-metrics.md).
