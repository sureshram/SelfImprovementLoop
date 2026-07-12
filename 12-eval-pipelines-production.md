# 12 · Eval Pipelines & Production — Treating Evals as CI/CD and Production as the Test Set

> **Evals are software artifacts, not research rituals.** A prompt change is a code change: it goes through a PR, runs against a versioned golden dataset, gets compared to a baseline with real statistics, and is blocked or shipped by a regression gate — then production traffic becomes the ongoing test set through implicit signals, A/B tests, and canary rollouts. This doc supplies the operational machinery for the three-tier system and production-to-fix loop defined in [07 §2–3](07-evaluation-observability.md): pipelines, datasets, versioning, statistics, online evaluation, and the 2026 platform landscape.

Related: [Evaluation & Observability](07-evaluation-observability.md) · [Eval Foundations](08-eval-foundations.md) · [Eval Metrics](09-eval-metrics.md) · [RAG Evaluation](10-rag-evaluation.md) · [Agent Evaluation](11-agent-evaluation.md) · [Advanced Eval & Program](13-eval-advanced-and-program.md)

---

## 1. Evals as CI/CD

The core move: treat every change to a prompt, model choice, tool schema, or loop policy exactly like a code change. Both OpenAI and Anthropic now prescribe **eval-driven development** — write the evals that define the capability *before* building it, then iterate until they pass, the TDD loop transplanted to AI ([Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents); [OpenAI: eval-driven system design](https://developers.openai.com/cookbook/examples/partners/eval_driven_system_design/receipt_inspection)). Anthropic's practical bar for getting started is low on purpose: **20–50 tasks drawn from real failures** beats waiting until you have hundreds ([ibid.](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).

The pipeline every mature team converges on:

```mermaid
flowchart LR
    PR["PR opened<br/>(prompt / model / tool / loop change)"] --> Fast["Fast lane<br/>deterministic unit evals<br/>(seconds, every push)"]
    Fast --> Suite["Eval suite<br/>~100s of golden cases<br/>+ LLM-judge scoring"]
    Suite --> Compare["Compare vs baseline run<br/>(same dataset + judge version)"]
    Compare --> Report["Regression report<br/>posted as PR comment"]
    Report --> Gate{"Thresholds met?<br/>no per-case regression<br/>above tolerance?"}
    Gate -->|pass| Merge["Merge → staged rollout (§5)"]
    Gate -->|fail| Block["Block + link failing<br/>cases & traces"]
```

**Concrete wiring — pytest + GitHub Actions.** The dominant pattern is *eval-as-test*: each golden case becomes a parametrized pytest case with an assertion on its score, so the same command runs locally and in CI. DeepEval formalizes this with `assert_test()` inside ordinary pytest files plus a `deepeval test run` wrapper; Braintrust and promptfoo ship GitHub Actions that run the suite and post per-case diffs as PR comments ([DeepEval: unit testing in CI/CD](https://deepeval.com/docs/evaluation-unit-testing-in-ci-cd); [Braintrust: eval tools for CI/CD](https://www.braintrust.dev/articles/best-ai-evals-tools-cicd-2025); [promptfoo regression evals in CI/CD](https://medium.com/@alexrodriguesj/testing-llm-prompts-like-code-regression-evals-in-ci-cd-with-promptfoo-5242b4dcb9be)). The skeleton, framework-agnostic:

```python
# evals/test_support_agent.py — runs locally and in CI with the same command
cases = load_dataset("golden/support_v14.jsonl")   # pinned dataset version (§3)

@pytest.mark.parametrize("case", cases, ids=lambda c: c.id)
def test_case(case, baseline):                     # baseline = last main-branch run
    output = run_agent(case.input, prompt_version="v23", model=PINNED_MODEL)
    scores = score(output, case, judge=PINNED_JUDGE)          # metrics → 09/10/11
    assert scores.faithfulness >= 0.85                        # absolute floor
    assert scores.overall >= baseline.for_case(case.id) - 0.02  # regression tolerance
```

```yaml
# .github/workflows/evals.yml (sketch)
on: pull_request        # paths-filtered to prompts/, evals/, agent code
jobs:
  evals:
    steps:
      - run: pytest evals/ --json-report          # full suite, cached completions (§4)
      - run: python evals/report.py --against main --format pr-comment
      - uses: actions/upload-artifact             # scores + traces + judge rationales
```

The load-bearing details:

- **Thresholds live in code, not heads.** Every metric gets an explicit floor (`faithfulness >= 0.85`) and an explicit *regression tolerance* vs the baseline (`delta >= -0.02`), reviewed like any other config. Absolute floors catch decay; deltas catch the change under review.
- **Reports are PR artifacts.** The action uploads the full run (scores, traces, judge rationales) as a build artifact and posts a summary comment: which cases improved, which regressed, by how much — so review happens on evidence, not vibes ([Kinde: CI/CD for evals in GitHub Actions](https://www.kinde.com/learn/ai-for-software-engineering/ai-devops/ci-cd-for-evals-running-prompt-and-agent-regression-tests-in-github-actions/)).
- **Two lanes.** Deterministic checks (schema validity, tool-call shape, exact-match subsets) run on every push in seconds; the full LLM-judge sweep runs on PR-ready and nightly against the versioned dataset — the judge lane is too slow and costly for every keystroke ([Pragmatic Engineer: a pragmatic guide to LLM evals](https://newsletter.pragmaticengineer.com/p/evals)).
- **The gate is the same gate as [07 §3](07-evaluation-observability.md)** — whether the change came from an engineer or an automated improvement proposer. CI is simply where the gate physically lives.

The market read this as inevitable: eval tooling became central enough that OpenAI acquired promptfoo in early 2026 ([Braintrust, CI/CD eval tools review](https://www.braintrust.dev/articles/best-ai-evals-tools-cicd-2025)).

## 2. Golden datasets as an operational asset

The eval suite is only as good as the dataset behind it — and a golden dataset is an *operated* asset with an owner, a review process, and a refresh cadence, not a JSON file someone made once ([TrustEvals: golden datasets for AI evaluation](https://www.trustevals.ai/resources/golden-datasets-for-ai-evaluation)).

| Dimension | Practice |
|-----------|----------|
| **Sources** | Three, blended: (1) **production traces** — sampled failures and representative successes from [07 §3](07-evaluation-observability.md)'s loop, PII-scrubbed; (2) **expert-written** cases encoding known edge cases and policy requirements; (3) **synthetic expansion** for coverage of rare slices (generation techniques → [13 §1](13-eval-advanced-and-program.md)) ([Maxim: building a golden dataset](https://www.getmaxim.ai/articles/building-a-golden-dataset-for-ai-evaluation-a-step-by-step-guide/)) |
| **Size** | Start 20–50 (per [§1](#1-evals-as-cicd)), grow toward low hundreds per capability surface; past ~500 cases per suite, prefer stratified sampling per run over running everything |
| **Stratification** | Tag every case by intent, difficulty, user segment, and failure mode; report scores *per slice*, not just the aggregate — an aggregate that holds while one slice collapses is the classic silent regression |
| **Refresh cadence** | Quarterly minimum, plus event-triggered refresh on any model swap, prompt overhaul, or production incident ([TrustEvals](https://www.trustevals.ai/resources/golden-datasets-for-ai-evaluation)) |
| **Review** | Dataset changes go through PR review like code: new cases need a rationale and a verified expected output; deletions need a justification. The dataset diff is part of the change history |

**Guarding against overfitting to the golden set.** A static golden set decays two ways: the world drifts away from it, and the team quietly tunes *to* it. Known failure patterns: reusing few-shot examples from the prompt as eval cases, fine-tuning on data that overlaps the golden set, and iterating on a prompt until the eval passes — which optimizes the score, not the capability ([Galileo: beyond golden datasets](https://galileo.ai/blog/beyond-golden-datasets-static-evals-failures)). Countermeasures: keep a **held-out split** that engineers never see per-case results for; rotate a fraction of cases every refresh; and treat the continuous production-sampling tier ([07 §2](07-evaluation-observability.md), mechanics in §5 below) as the drift detector that the frozen set cannot be.

## 3. The versioning trifecta

An eval result is meaningless unless you can say *exactly what was measured*. Three axes move independently, and a run is reproducible only if all three are pinned ([Reproducible AI: versioning models, prompts, and data](https://medium.com/the-modern-scientist/reproducible-ai-versioning-models-prompts-and-data-96dd0337af65)):

1. **Prompt version** — templates in git or a prompt registry (Langfuse/MLflow-style) with immutable version IDs; the deployed prompt is a pinned version, never "latest" ([MLflow: prompt versioning platforms](https://mlflow.org/articles/top-llm-prompt-versioning-platforms-3)).
2. **Model version** — the exact model snapshot ID (plus temperature/params), never an alias like `gpt-x-latest`; provider-side silent upgrades are a top cause of "nothing changed but scores moved."
3. **Dataset version** — content-hashed snapshots of the golden set (DVC-style or platform-native), so last quarter's run can be re-executed against last quarter's cases ([Latitude: dataset version control](https://latitude.so/blog/best-practices-for-dataset-version-control)).

Plus the axis teams forget: **the judge is part of the system under version control.** The judge model snapshot, judge prompt, and judge params must be pinned per run — changing the judge prompt can move scores more than changing the model being evaluated ([Reproducible AI](https://medium.com/the-modern-scientist/reproducible-ai-versioning-models-prompts-and-data-96dd0337af65); judge mechanics → [09](09-eval-metrics.md)).

Operationally: every eval run is an **experiment record** — `(prompt_vN, model_M, dataset_vK, judge_vJ) → scores + traces + config` — stored in an experiment tracker (Braintrust experiments, Langfuse runs, MLflow, W&B). That's what makes three comparisons possible from the same infrastructure: *same prompt across models* (model migration), *same model across prompts* (prompt iteration), and *same system across dataset versions* (drift in the world). Only ever vary one axis per comparison; a run that changes prompt and model together answers no question.

## 4. Statistics of eval runs

LLM systems are non-deterministic even at `temperature=0` — batching and floating-point non-associativity on GPUs produce measurably different outputs across identical calls ([Non-determinism of "deterministic" LLM settings, arXiv 2408.04667](https://arxiv.org/html/2408.04667v5)). And the judge adds its own noise. So a single eval run is a *sample*, not a measurement — the pipeline needs the same statistical hygiene a distributed-systems team applies to latency benchmarks:

- **Run each case multiple times** (3–5 for gating decisions) and score the distribution — the same discipline [07 §2](07-evaluation-observability.md) demands for reliability, applied to the pipeline itself.
- **Put error bars on the aggregate.** Anthropic's statistical treatment shows how to compute standard errors on eval scores, use **paired differences** when comparing two variants on the same cases (dramatically tighter than comparing two independent means), and adjust for clustered cases — clustering alone can understate the true standard error by up to 3× ([Adding Error Bars to Evals, arXiv 2411.00640](https://arxiv.org/html/2411.00640v1)).
- **A delta is real when its confidence interval excludes zero.** On a 200-case suite, a 1–2 point move is usually noise; the PR comment from §1 should render deltas *with* intervals so reviewers can't be fooled by leaderboard-style bolding of the highest number ([ibid.](https://arxiv.org/html/2411.00640v1)).

**Cost and latency budgeting.** An eval suite has a unit economics problem: cases × repetitions × (system tokens + judge tokens). A 300-case suite at 3 repetitions with a frontier judge is thousands of LLM calls per PR. Standard controls: the two-lane split from §1 (cheap deterministic checks on every push, judge sweep on PR-ready/nightly); a **cheaper judge for CI** with the frontier judge reserved for release candidates and calibration; stratified subsets for inner-loop iteration with the full suite at the gate; and a wall-clock budget treated like any other CI SLO — an eval suite slower than ~10–15 minutes stops being run ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/evals)).

**Caching** is the biggest lever: content-addressed caching of completions keyed on `(prompt version, model, params, input)` means unchanged cases cost nothing on re-runs — a PR touching one prompt only re-executes affected cases. Braintrust's proxy and Langfuse-style run comparison both exploit this; provider-side prompt caching cuts the residual cost of long shared prefixes. Never cache across model or prompt versions (that's §3's pinning working for you), and bypass the cache for the repetition runs measuring variance — cached repeats have zero variance by construction.

## 5. Online / production evaluation

Offline suites answer "did this change regress the cases we know about?" Production answers "is the system actually good for real users on real inputs?" — the two disagree often enough that mature teams instrument both and manage the gap explicitly ([Offline vs online LLM evaluation](https://qaskills.sh/blog/offline-vs-online-llm-evaluation-2026)). This section operationalizes tier 3 of [07 §2](07-evaluation-observability.md).

**Explicit feedback is real but scarce.** Thumbs up/down is easy to ship and notoriously sparse — on the order of **1–3% of users** ever click, and the clickers skew toward the annoyed and the delighted, so the signal is both thin and biased ([Implementing feedback loops for LLMs](https://apxml.com/courses/mlops-for-large-models-llmops/chapter-5-llm-monitoring-observability-maintenance/llm-feedback-loops)). Use it for triage (a thumbs-down is a trace worth reading), never as the success-rate denominator.

**Implicit signals carry the volume.** Behavior is a proxy for satisfaction and arrives on every session ([RLUF: Reinforcement Learning from User Feedback, arXiv 2505.14946](https://arxiv.org/html/2505.14946v1); [implicit-feedback alignment, arXiv 2606.20482](https://arxiv.org/html/2606.20482v1)):

| Signal | Reads as |
|--------|----------|
| **Retry / immediate rephrase** | The previous answer failed |
| **Abandonment mid-task** | The session stopped being worth the user's time |
| **Escalation to human** | The agent hit its competence boundary |
| **Edit distance on accepted outputs** | How much of the draft survived contact with the user |
| **Copy events / apply-suggestion clicks** | The output was worth taking |
| **Session depth & return rate** | Longitudinal trust |

Define a **north-star success rate** as a composite over these (e.g., *task sessions with no retry, no escalation, and an acceptance event*), stratified by task type — this is the number the canary gate and the exec dashboard both watch, and the number the offline suite is supposed to predict.

**Shipping a change: shadow → canary → ramp.** The rollout pattern that has settled in for model and prompt changes ([Releasing AI features without breaking production](https://tianpan.co/blog/2026-04-09-llm-gradual-rollout-shadow-canary-ab-testing); [canary deployment for LLM gateways](https://futureagi.com/glossary/canary-deployment/)):

```mermaid
flowchart LR
    Off["Offline gate passed<br/>(§1, with CIs from §4)"] --> Shadow["Shadow: run new variant<br/>on live inputs, serve old output"]
    Shadow --> Canary["Canary: serve 1–5% traffic<br/>watch north-star + guardrail metrics"]
    Canary -->|"deltas inside offline CI"| Ramp["Ramp: 25% → 50% → 100%"]
    Canary -->|"regression"| Rollback["Auto-rollback<br/>+ new golden cases"]
    Ramp --> Full["Full traffic"]
    Full -.->|"sampled traces scored<br/>continuously"| Off
```

For deliberate comparisons, run **A/B tests on prompts and models** via the gateway or prompt-management layer (Langfuse ships this natively): randomize per session, freeze the judge for the test's duration, prefer pairwise judging over absolute scores, and pre-register the metric and sample size like any product experiment ([Langfuse: prompt A/B testing](https://langfuse.com/docs/prompt-management/features/a-b-testing); [A/B testing LLM prompts, 2026](https://futureagi.com/blog/ab-testing-llm-prompts-best-practices-2026/)).

**Closing the offline↔online gap.** The gap has two failure directions — offline-pass/online-fail (golden set doesn't cover reality) and offline-fail/online-fine (golden set is stale or over-strict). The mechanic that fixes both is the sampling pump: continuously sample production traces (uniformly *and* oversampling flagged ones — thumbs-down, retries, guardrail hits), score them asynchronously with the same judges as CI, and promote scored traces into the golden set through §2's review process. Every promoted case makes the offline suite a strictly better predictor of production — this is [07 §3](07-evaluation-observability.md)'s loop with plumbing attached.

## 6. Observability platform landscape 2026 — deeper than 07's table

[07 §4](07-evaluation-observability.md) gave the four-row strategic view; here is the operating comparison a platform leader actually decides with ([Confident AI: top 7 LLM observability tools](https://www.confident-ai.com/knowledge-base/compare/top-7-llm-observability-tools); [Laminar: Langfuse alternatives 2026](https://laminar.sh/article/langfuse-alternatives-2026); [Firecrawl: best LLM observability tools](https://www.firecrawl.dev/blog/best-llm-observability-tools)):

| Platform | Model | Center of gravity | Self-host | Pricing shape | Distinctive strength |
|----------|-------|-------------------|-----------|---------------|---------------------|
| **Langfuse** | Open source (MIT) + cloud | Trace-native, eval harness growing | Yes — all features free self-host; enterprise license ~$500/mo | Cloud from ~$29/mo, unit-based | OTel-native, prompt registry + A/B testing, the default OSS pick |
| **LangSmith** | Proprietary SaaS (+ enterprise self-host) | Trace-native, annotation queues | Enterprise only | ~$39/seat/mo + ~$0.50/1k traces | Deepest LangChain/LangGraph integration |
| **Braintrust** | Proprietary SaaS | **Eval-native**: trace→dataset→experiment loop | Enterprise (hybrid) | Pro ~$249/mo, up-market | Tightest CI/CD eval loop; $80M Series B (Sequoia), ~$121M total; Notion, Stripe, Zapier, Vercel as customers ([funding](https://www.tamradar.com/funding-rounds/braintrust-series-b-80m)) |
| **Helicone** | Open source + cloud | Gateway/proxy-first logging | Yes — free | Usage-based, zero LLM markup | One-line proxy adoption; cost analytics; caching & rate limits at the gateway |
| **Arize Phoenix** | Open source (ELv2) | OTel-native (OpenInference) traces + evals | Yes — free | OSS free; Arize AX is the paid platform | Notebook-friendly; strong RAG/embedding analysis lineage |
| **W&B Weave** | Proprietary (W&B platform) | Experiment-tracking DNA, evals beside training runs | W&B server | W&B platform pricing | Natural if the org already lives in W&B for ML |
| **OpenLLMetry / Traceloop** | Open source SDK (+ Traceloop backend) | Pure instrumentation layer | SDK is vendor-free | n/a (SDK) | Vendor-neutral OTel spans ingestible by Langfuse, Phoenix, LangSmith, Laminar — the portability hedge ([Traceloop/OpenLLMetry](https://www.traceloop.com/docs/openllmetry/integrations/braintrust)) |

**Build-vs-buy for a platform-engineering leader.** The decision decomposes cleanly because the stack has three layers with different economics:

1. **Instrumentation — never build, never buy: standardize.** Emit OTel GenAI / OpenLLMetry spans ([07 §1](07-evaluation-observability.md)); this is the layer where lock-in lives, and the standard makes every backend swappable.
2. **Trace storage & viewing — buy or self-host OSS.** This is commodity infrastructure with real operational weight (ingest, retention, search); Langfuse or Phoenix self-hosted covers data-residency and cost-sensitivity, cloud versions cover everyone else. Building it yourself recreates a Grafana-class product with no differentiation.
3. **Eval workflow — the real decision.** Buy eval-native (Braintrust-style) if shipping AI features is core business and the team will live in the trace→dataset→experiment loop daily — the integration is what you're paying for. Choose OSS (Langfuse/Phoenix + DeepEval/promptfoo in CI) when you need self-host control, have platform engineers to own it, or your eval logic is deeply custom (agent trajectories, [11](11-agent-evaluation.md)). The only layer worth *building* is your domain-specific scorers and the golden-dataset governance of §2 — that's proprietary judgment, not infrastructure.

Decision heuristics: data-residency or regulated workloads → self-host OSS lane; LangChain-committed stack → LangSmith; eval-first culture with budget → Braintrust; gateway needs (cost controls, caching, key management) → Helicone in front of any of the above; and in every case, instrumentation stays OTel so the answer can change later without a rewrite.

## 7. Design checklist

- [ ] Every prompt/model/tool/loop change ships through a **PR-triggered eval pipeline** with an explicit regression gate — eval-as-test, runnable locally and in CI.
- [ ] Metric **floors and regression tolerances live in versioned config**; the regression report is posted to the PR with per-case diffs.
- [ ] **Two lanes**: deterministic unit evals on every push; LLM-judge sweep on PR-ready + nightly.
- [ ] Golden dataset blends **production traces + expert cases + synthetic expansion**, is stratified by slice, and has an owner and a quarterly + event-triggered refresh cadence.
- [ ] A **held-out split** and case rotation guard against overfitting to the golden set; dataset changes go through PR review.
- [ ] Every run pins the **trifecta + judge**: prompt version, model snapshot, dataset version, judge version — recorded as an experiment; comparisons vary one axis at a time.
- [ ] Gating deltas carry **confidence intervals from repeated runs** (paired differences, cluster-adjusted); no ship decision on a single-run point estimate.
- [ ] Eval suites have **cost and wall-clock budgets**; completion caching keyed on the version trifecta keeps re-runs cheap.
- [ ] A **north-star success rate** built on implicit signals (retry, abandonment, escalation, edit distance, accepts) is defined and stratified; thumbs up/down is triage input only.
- [ ] Changes roll out **shadow → canary (1–5%) → ramp**, with auto-rollback tied to the north-star and guardrail metrics.
- [ ] A **sampling pump** continuously scores production traces and promotes them into the golden set — the offline↔online gap is actively managed.
- [ ] Platform stack: **OTel instrumentation (standard) + trace backend (buy/self-host) + eval workflow (the deliberate build-vs-buy call)**; only domain scorers and dataset governance are built in-house.

→ Continue to [Advanced Eval & Program](13-eval-advanced-and-program.md).
