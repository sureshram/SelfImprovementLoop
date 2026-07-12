# 11 · Agent Evaluation — Judging the Trajectory, Not Just the Answer

> **Deep dive 4 of 6.** A RAG pipeline produces an answer; an agent produces a *trajectory* — a stateful, branching sequence of decisions where many different paths are legitimate and every step multiplies risk. Final-answer grading tells you *whether* the agent succeeded; trajectory grading tells you *why it failed and where* — and a platform needs both, because the second is what makes the first fixable. This document covers evaluating your own agents; the public agent benchmarks live in the [Benchmarks Appendix](16-benchmarks-appendix.md).

Related: [Agent Harness](03-agent-harness.md) · [Eval Metrics](09-eval-metrics.md) · [Evaluation & Observability](07-evaluation-observability.md) · [Benchmarks Appendix](16-benchmarks-appendix.md)

---

## 1. Why agent evaluation is different

Single-shot LLM evaluation grades one input → one output. An agent run breaks every assumption behind that model:

1. **Multi-step and stateful.** The unit of evaluation is an episode — dozens of LLM calls, tool calls, and state mutations — captured as a trace ([07 §1](07-evaluation-observability.md)). Anthropic's eval vocabulary makes the distinction explicit: grade the **transcript** (the path the agent took) and the **outcome** (the final environment state — *not* what the agent claims it did) as separate objects ([Anthropic — Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).
2. **Many valid paths.** Two correct runs can look nothing alike — different tool orders, different intermediate queries, same correct end state. Anthropic explicitly warns against graders that demand "a sequence of tool calls in the right order": over-rigid path matching penalizes valid alternative approaches ([same source](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)). The resolution: **outcome grading decides pass/fail; trajectory grading diagnoses and catches inefficiency** — right answer via 40 flailing steps is a latent production incident.
3. **Compounding per-step error.** End-to-end success is roughly the product of per-step reliabilities: at 95% per-step accuracy, a 10-step task succeeds ~60% of the time and a 20-step task ~36% (0.95²⁰ ≈ 0.358) — and a flawed step-3 output becomes corrupted *context* for every later step ([the math behind multi-step agent failures](https://lenshq.io/blog/ai-agent-compounding-errors-math)). This is why step-level evals exist: a 2-point per-step improvement is invisible at step granularity but decisive over a 20-step horizon.
4. **Non-determinism.** The same task run twice can pass then fail. Score *distributions over repeated trials*, not single runs — pass@k vs pass^k, covered in §5 and [05 §1.1](05-guardrails-reliability.md).

The two grading lenses are complements, not competitors:

| | **Final-answer / outcome eval** | **Trajectory eval** |
|---|---|---|
| Grades | End state of the environment (or final response) | The path: tool calls, arguments, reasoning, recovery |
| Answers | *Did it work?* | *Why did it fail — and was success earned or lucky?* |
| Robust to | Alternative valid paths | Agents that reach right answers wastefully or dangerously |
| Blind to | Flailing, policy violations en route, near-misses | Nothing forces it to agree with the outcome — a "clean" path can still end wrong |
| Cost | Cheap (one check per episode) | Higher (per-step checks or judge over long transcripts) |
| Role in the gate | Pass/fail verdict ([07 §2](07-evaluation-observability.md)) | Diagnosis, partial credit, efficiency & safety regressions |

Partial credit is the underrated payoff of the trajectory lens: an agent that identifies the problem and verifies the customer but fails the final refund step is meaningfully better than one that fails immediately — a binary outcome grade calls both 0 ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).

```mermaid
flowchart LR
    U["User task"] --> P["Plan"]
    P --> T1["tool_call:<br/>search_orders(args)"]
    T1 --> T2["tool_call:<br/>get_refund_policy()"]
    T2 --> R["Reason over results"]
    R --> T3["tool_call:<br/>issue_refund(args)"]
    T3 --> F["Final answer"]

    E1["① step eval:<br/>right tool? valid args?"] -.-> T1
    E2["② step eval:<br/>memory/policy consulted?"] -.-> T2
    E3["③ guarded action:<br/>argument accuracy critical"] -.-> T3
    E4["④ episode eval:<br/>trajectory match / LLM judge<br/>+ outcome check on DB state"] -.-> F
```

## 2. The evaluation dimensions

Each dimension maps to something concretely measurable from the trace — if you can't compute it from spans, it isn't an eval, it's a vibe ([DeepEval agent metrics guide](https://deepeval.com/guides/guides-ai-agent-evaluation-metrics); [Confident AI — agent evaluation metrics 2026](https://www.confident-ai.com/blog/llm-agent-evaluation-complete-guide)):

| Dimension | Question | How to measure from the trace |
|---|---|---|
| **Tool selection** | Right tool for this step? | Compare `tool_call` spans against expected tools (exact/set match), or LLM-judge with the tool registry in context |
| **Tool-argument correctness** | Right parameters? | Schema validation (deterministic) + reference match or referenceless LLM check of args against conversation context ([DeepEval ArgumentCorrectness](https://deepeval.com/docs/metrics-argument-correctness)) |
| **Planning quality** | Was the plan sound and followed? | Judge the plan span against a rubric; measure plan-vs-execution divergence across step spans |
| **Memory use** | Did it use what it already knew? | Detect re-fetches of data already in context/memory; check retrieval spans against session history |
| **Reasoning quality** | Do conclusions follow from tool results? | LLM-judge over reasoning spans with adjacent tool outputs as evidence ([09](09-eval-metrics.md) for judge mechanics) |
| **Error recovery** | Reaction to a failed tool call? | Filter traces for `status=error` tool spans; grade the *next* action (retry, adapt, escalate vs ignore/hallucinate) |
| **Termination** | Stops when done, persists when not? | Loop detection (§6), steps vs budget, premature-give-up rate on solvable tasks, cost ceiling breaches |

Error recovery deserves emphasis: production tools *will* fail, so eval datasets must include tasks with injected tool failures — otherwise the recovery dimension is never exercised and you learn it only in production ([05 §3](05-guardrails-reliability.md)).

## 3. Trajectory evaluation methods

### 3.1 Match-based scoring against a reference trajectory

The cheapest trajectory evals compare the observed tool-call sequence against a labeled reference. Google's Vertex AI Gen AI evaluation service ships this family as first-class metrics ([Vertex agent evaluation](https://cloud.google.com/blog/products/ai-machine-learning/introducing-agent-evaluation-in-vertex-ai-gen-ai-evaluation-service); [metric definitions](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/evaluation-agents)), and LangChain's open-source `agentevals` implements the same ladder as `strict` / `unordered` / `subset` / `superset` match modes ([langchain-ai/agentevals](https://github.com/langchain-ai/agentevals)):

| Method | Passes when… | Use for |
|---|---|---|
| **Exact match** | Identical tool calls, identical order | Fixed workflows where the path *is* the spec (compliance steps) |
| **In-order match** | Reference calls all present, in order; extras allowed | Required milestones with tolerated exploration |
| **Any-order match** | Reference calls all present, any order | Order-independent gather-then-act tasks |
| **Precision** | Fraction of predicted calls that are in the reference | Catches *extra/wasteful* calls |
| **Recall** | Fraction of reference calls that were made | Catches *missing/skipped* steps |
| **Single-tool presence** | A specific critical call occurred | "It must have called `verify_identity` before `issue_refund`" |

Precision/recall are the workhorses: binary match metrics collapse a 12-step trajectory to 0/1, while precision-recall tell you *which direction* it deviated. But all reference-based methods inherit the §1 caveat — they encode one blessed path. Reserve strict modes for genuinely constrained flows; elsewhere prefer recall-of-critical-steps plus outcome grading.

### 3.2 LLM-as-judge over the full trace

For open-ended trajectories, a judge model reads the full transcript and scores it against a rubric — efficiency, logical progression, policy adherence, recovery behavior — optionally with a reference trajectory as anchor ([agentevals trajectory judge](https://github.com/langchain-ai/agentevals); [LangSmith trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals)). OpenAI productized this as **trace grading**: graders score end-to-end traces of model calls, tool calls, guardrails, and handoffs at scale, precisely because black-box output evals can't tell you *why* an agent failed ([OpenAI trace grading](https://developers.openai.com/api/docs/guides/trace-grading); [agent workflow evals](https://developers.openai.com/api/docs/guides/agent-evals)). Databricks ships the same idea as managed judges plus per-trace assessments wired into MLflow ([Mosaic AI Agent Evaluation](https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-evaluation/); [what is agent evaluation](https://www.databricks.com/blog/what-is-agent-evaluation)). Judge mechanics, biases, and calibration are owned by [09](09-eval-metrics.md) — the agent-specific points are just: (a) long traces stress judge context windows, so distill spans (tool name + args + truncated result) before judging; (b) rubric-score *dimensions from §2 separately* rather than one holistic score, or you lose diagnosability.

### 3.3 Step-level vs episode-level, and reference-free critique

LangSmith's taxonomy is the clean framing: **final-response** evals (agent as black box), **single-step** evals (one decision in isolation — fast, pinpoints failures, e.g. "given this state, was this the right tool?"), and **trajectory** evals (the whole path) ([LangSmith evaluation approaches](https://docs.langchain.com/langsmith/evaluation-approaches)). Step-level scoring is your unit-eval tier ([07 §2](07-evaluation-observability.md)): deterministic, cheap, runs in CI on every change. Episode-level scoring is the regression-suite tier. **Reference-free trajectory critique** — a judge scoring coherence, efficiency, and progress with *no* reference — is what you run on sampled production traces, where references don't exist; DeepEval's referenceless `TaskCompletion` and `ArgumentCorrectness` metrics work this way ([DeepEval](https://deepeval.com/guides/guides-ai-agent-evaluation-metrics)). It's noisier than reference-based scoring, so use it to *rank and triage* traces for human review, not as a hard gate.

### 3.4 Where reference trajectories come from

Reference-based methods presuppose labeled trajectories, and hand-authoring them is the bottleneck. Three practical sources, in order of preference: (1) **promote passing production traces** — when an episode passes outcome grading and human review, its distilled tool sequence becomes a reference; this is the same production-to-dataset loop as [07 §3](07-evaluation-observability.md), applied at trajectory granularity ([Braintrust's shared trace/eval data layer](https://www.braintrust.dev/articles/how-to-eval) exists precisely to make this conversion frictionless); (2) **derive from the task spec** — for policy-constrained flows, the required call sequence falls out of the written procedure (verify → check policy → act), and only those *critical* steps go in the reference, graded with recall or single-tool-presence rather than exact match; (3) **record an expert demonstration** — run the task yourself through the same harness and capture the trace. Whatever the source, version reference trajectories alongside the tool registry: renaming or splitting a tool ([06](06-extension-layer.md)) silently invalidates every reference that mentions it, which then reads as a fake regression.

## 4. Tool-calling evaluation

Tool calls are the one part of a trajectory you can grade *almost* deterministically, so build this layer first. The reference methodology is the **Berkeley Function Calling Leaderboard (BFCL)** — useful here not as a leaderboard but as a blueprint for your own tool-call evals ([BFCL](https://gorilla.cs.berkeley.edu/leaderboard.html); [ICML 2025 paper](https://openreview.net/forum?id=2GmDdhBdDk)):

1. **AST-based checking.** Parse the generated call into a syntax tree and compare structure against ground truth: function name, required parameters present, argument types and values match — ignoring argument order and cosmetic variation. This grades *well-formedness and correctness without executing anything*, so it scales to thousands of functions and stays safe for side-effecting tools.
2. **Executable verification.** For read-only functions, actually run the call and compare results — catches calls that parse correctly but behave wrong.
3. **Relevance detection.** The inverse tests: given *irrelevant* functions, the model should abstain; given a relevant one, it shouldn't. This catches over-eager tool use — a failure mode invisible to accuracy-only suites, and the same "test where the behavior should *not* occur" discipline Anthropic recommends for balanced eval sets ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).
4. **Multi-turn, state-based categories.** BFCL v3+ grades function calling across turns with state tracking — earlier calls change what's correct later — which is the regime production agents actually live in.

Practically: layer your own suite the same way — (i) JSON-schema validity (pure code check, catches malformed calls), (ii) function selection vs expected tool (set match), (iii) argument accuracy (AST-style comparison for labeled cases; referenceless LLM check against conversation context for unlabeled ones, per [DeepEval ToolCorrectness](https://deepeval.com/docs/metrics-tool-correctness) / [ArgumentCorrectness](https://deepeval.com/docs/metrics-argument-correctness)), (iv) abstention cases. Since every tool crosses the MCP boundary ([06](06-extension-layer.md)), schema-validity checks can run as guardrails *and* evals off the same trace data.

## 5. Multi-turn and simulated-user evaluation

Single-turn evals miss the defining skill of conversational agents: eliciting missing information, handling corrections, and obeying policy across turns. The scalable pattern is the **simulated user** — a second LLM plays the human from a persona-and-goal script, letting you run thousands of full conversations without human operators. τ-bench established the reference methodology: an LLM user simulator converses with the agent while the agent calls database-backed tools under a written policy, and success is graded by **comparing the final database state against an annotated goal state** — objective, execution-grounded, no judge required ([τ-bench, arXiv 2406.12045](https://arxiv.org/abs/2406.12045); [Sierra's write-up](https://sierra.ai/blog/tau-bench-shaping-development-evaluation-agents); [tau2-bench code](https://github.com/sierra-research/tau2-bench)). The benchmark itself is cataloged in [16 §1](16-benchmarks-appendix.md); what you copy is the *method*: seed a sandboxed environment, script user personas (including awkward ones — vague, contradictory, mid-conversation goal changes), and grade end-state plus a rubric for interaction quality. Anthropic's guidance for conversational agents lands identically: verifiable end-state outcomes combined with rubrics for task completion *and* interaction quality, with a second LLM simulating the user ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)).

Two caveats. First, the simulated user is itself a model with failure modes — audit a sample of simulated conversations for realism, or your eval measures agent-vs-simulator artifacts. Second, report **pass^k** — the probability *all* k independent trials succeed — alongside pass@k: τ-bench's headline finding was agents scoring ~61% pass@1 collapsing to ~25% pass^8 on the same tasks ([τ-bench](https://arxiv.org/abs/2406.12045)). For customer-facing agents, pass^k is the metric that matters; the reliability-distribution rationale is covered in [05 §1.1](05-guardrails-reliability.md) and [07 §2](07-evaluation-observability.md).

```mermaid
flowchart LR
    Persona["Persona + goal script"] --> Sim["Simulated user (LLM)"]
    Sim <-->|"multi-turn dialogue"| Agent["Agent under test"]
    Agent -->|"tool calls"| Env["Sandboxed environment<br/>(seeded DB / APIs)"]
    Env --> State["Final environment state"]
    State --> Grade{"state == goal state?"}
    Trace["Full transcript"] --> Rubric["LLM-judge rubric:<br/>interaction quality, policy"]
    Grade --> Score["pass^k over repeated trials"]
    Rubric --> Score
```

## 6. Operational metrics per trajectory

Cheap, deterministic, computable from every trace — offline and in production. Each one is a tripwire for a specific failure mode ([Confident AI](https://www.confident-ai.com/blog/llm-agent-evaluation-complete-guide); [loop-failure taxonomy](https://futureagi.com/glossary/infinite-loop-agent/)):

| Metric | Definition | Failure it catches |
|---|---|---|
| **Task success rate** | Outcome-graded pass rate (distribution, not single run) | Baseline capability regression |
| **Tool calls per task** | Count of tool spans per episode | Flailing, over-exploration; drift after prompt/model change |
| **Wrong-tool rate** | Steps failing tool-selection eval ÷ total steps | Confusing tool registry, poor tool descriptions ([06](06-extension-layer.md)) |
| **Tool error rate** | Tool spans with `status=error` ÷ tool calls | Broken integrations, malformed args, schema drift |
| **Loop/repetition score** | Repeated (action, args) hashes in a sliding window; semantic near-duplicates of consecutive steps | Infinite loops, stuck-state thrash — shows up as repeated step spans, rising cost, p99 spikes ([loop detection strategies](https://futureagi.com/glossary/infinite-loop-agent/)) |
| **Steps-to-completion / step efficiency** | Steps used vs known-optimal for the task class | Inefficiency invisible to pass/fail; redundant and failed actions |
| **Premature-termination rate** | Give-ups on tasks known solvable | Under-persistence (the mirror image of looping) |
| **Latency per task (p50/p95)** | Wall-clock episode duration | UX regressions; serialized calls that should parallelize |
| **Token cost per task** | Sum of LLM-span token costs | Runaway-cost trajectories; context bloat ([03 §6](03-agent-harness.md)) |

Track these as *distributions per task class* with alert thresholds. A model upgrade that raises success 2% while doubling tool calls and cost per task is not obviously a win — this is the multi-dimensional verdict of [07 §5](07-evaluation-observability.md), computed at trajectory granularity. Where these run continuously against production traffic is [12](12-eval-pipelines-production.md)'s territory.

## 7. Framework landscape for agent evals

What each platform gives you *for agent-specific evaluation* (observability/monitoring capability is compared in [12](12-eval-pipelines-production.md); general tooling in [07 §4](07-evaluation-observability.md)):

| Framework | Agent-eval capability | Pick when |
|---|---|---|
| **OpenAI Evals / trace grading** ([docs](https://developers.openai.com/api/docs/guides/trace-grading)) | Graders over end-to-end traces (model calls, tool calls, handoffs); tight Agents-SDK integration; agent-improvement-loop cookbook | You're on the OpenAI/Agents-SDK stack and want managed trace-level grading |
| **LangSmith + agentevals** ([approaches](https://docs.langchain.com/langsmith/evaluation-approaches); [repo](https://github.com/langchain-ai/agentevals)) | The full taxonomy: final-response / single-step / trajectory evals; open-source match evaluators (strict/unordered/subset/superset) + trajectory LLM-judge usable standalone | LangChain/LangGraph stack; or you want the OSS `agentevals` primitives with any harness |
| **Braintrust** ([how to eval](https://www.braintrust.dev/articles/how-to-eval)) | Eval-native platform: code scorers + LLM judges over both end-to-end and per-step; production traces and offline evals share one data layer, so failed traces become eval cases without export | You prioritize the production-to-fix loop and rigorous regression gates ([07 §4](07-evaluation-observability.md)) |
| **DeepEval** ([agent metrics](https://deepeval.com/guides/guides-ai-agent-evaluation-metrics)) | OSS, pytest-style; richest off-the-shelf agent metric set (TaskCompletion, ToolCorrectness, ArgumentCorrectness, plan/reasoning metrics), applied directly to traces; several referenceless | You want code-first agent evals in CI without a platform commitment |
| **Vertex AI Gen AI evaluation** ([agent eval](https://cloud.google.com/blog/products/ai-machine-learning/introducing-agent-evaluation-in-vertex-ai-gen-ai-evaluation-service)) | First-class trajectory metrics (§3.1: exact/in-order/any-order match, precision, recall, single-tool use) + judge metrics; native ADK/Agent-Engine hooks | GCP shop; you want managed reference-trajectory scoring |
| **Databricks Mosaic AI Agent Evaluation** ([docs](https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-evaluation/)) | Managed judges calibrated with SME feedback; per-trace root-cause assessments; human Review App feeding evaluation tables; MLflow-integrated | Databricks lakehouse shop; SME-in-the-loop judge calibration matters |
| **Humanloop** | Was an enterprise eval platform (rubric evals, human review); acqui-hired by Anthropic and the standalone platform sunset September 2025 ([Humanloop](https://humanloop.com/); [sunset notice](https://wandb.ai/wandb_fc/product-announcements-fc/reports/Humanloop-is-Sunsetting-Migrate-to-Weights-Biases-as-an-alternative--VmlldzoxMzk4ODc1Nw)) | Don't — migrate; its DNA now surfaces via Anthropic's tooling |
| **Langfuse** | OSS/self-hostable tracing with evaluator hooks (judge + custom) over agent traces ([agent-eval cookbook](https://langfuse.com/guides/cookbook/example_pydantic_ai_mcp_agent_evaluation)) | On-prem constraint; you assemble metrics yourself (e.g., DeepEval on Langfuse traces) |

The platform-shaped conclusion: the *methods* (§3–§6) are portable — reference-trajectory matching, trace judges, simulated users, operational tripwires. Keep task datasets and graders in your own repo, instrument via OTel ([07 §1](07-evaluation-observability.md)), and treat the framework as a swappable execution-and-reporting layer.

## 8. Design checklist

- [ ] Every agent eval grades **outcome (environment end-state) and trajectory separately** — outcome gates, trajectory diagnoses.
- [ ] Reference-trajectory matching uses the **loosest mode that still catches the failure** (recall of critical steps > strict order match); strict modes only where the path is the spec.
- [ ] **Step-level unit evals** (tool selection, schema-valid args) run deterministically in CI; **episode-level suites** (trajectory judge + outcome) gate merges ([07 §2](07-evaluation-observability.md)).
- [ ] Tool-calling suite follows the **BFCL ladder**: schema validity → AST-style function/argument checking → executable verification for read-only tools → **abstention/relevance cases**.
- [ ] Eval dataset includes **injected tool failures** so error recovery is actually exercised.
- [ ] Multi-turn agents are evaluated with **simulated users** against a seeded sandbox, graded on end-state + interaction rubric; simulator transcripts are periodically audited for realism.
- [ ] Reliability reported as **pass^k over repeated trials**, not pass@1 ([05 §1.1](05-guardrails-reliability.md)).
- [ ] Every trace computes the **operational tripwires** (§6): tool calls, wrong-tool rate, loop score, steps, latency, cost — tracked as distributions per task class.
- [ ] Termination behavior is tested in **both directions**: loop/runaway-cost detection *and* premature-give-up rate on solvable tasks.
- [ ] Start small and real: **20–50 tasks drawn from real failures**, each unambiguous enough that two domain experts reach the same verdict ([Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)); watch for saturation and rotate in production-derived cases.
- [ ] Judge-based trajectory scores are **dimension-scored** (§2), never one holistic number; judge mechanics per [09](09-eval-metrics.md).
- [ ] Task datasets and graders live in **your repo**, framework-agnostic; the eval platform is swappable.

→ Continue to [Eval Pipelines & Production](12-eval-pipelines-production.md).
