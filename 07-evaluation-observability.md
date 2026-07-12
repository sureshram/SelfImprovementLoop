# 07 · Evaluation & Observability — Measuring Behavior, Catching Regressions, Iterating Fast

> **Pillar ⑤.** You cannot improve what you cannot see, and you cannot ship safely what you cannot test. The observability spine instruments every pillar; the evaluation system turns those traces into a verdict — *is this agent good, and is this change making it better or worse?* This pillar is what makes the self-improvement loop ([15](15-reference-architecture.md)) *safe*: it's the gate every improvement must pass.

Related: [Guardrails & Reliability](05-guardrails-reliability.md) · [Reference Architecture](15-reference-architecture.md) · [Benchmarks Appendix](16-benchmarks-appendix.md)

> **Deep dives.** This document is the pillar overview. The evaluation discipline gets a six-part deep dive: [08 · Eval Foundations](08-eval-foundations.md) (why evals exist, terminology, the four eval types) → [09 · Eval Metrics](09-eval-metrics.md) (metrics catalog, LLM-as-judge, pairwise ranking) → [10 · RAG Evaluation](10-rag-evaluation.md) (per-stage retrieval & generation metrics) → [11 · Agent Evaluation](11-agent-evaluation.md) (trajectory, tool use, multi-turn) → [12 · Eval Pipelines & Production](12-eval-pipelines-production.md) (evals as CI/CD, online evaluation, observability platforms) → [13 · Advanced Eval & Program](13-eval-advanced-and-program.md) (safety, red-teaming, synthetic data, landmark papers, projects, 12-week learning plan).

---

## 1. The trace data model

Everything starts with a **trace**. The 2026 standard is **OpenTelemetry GenAI semantic conventions** ([official spec](https://opentelemetry.io/docs/specs/semconv/gen-ai/)), which keep traces vendor-neutral so you can swap or stack observability platforms without rewriting instrumentation ([OTel + agent observability](https://callsphere.ai/blog/ai-agent-observability-opentelemetry-langsmith-tracing)). A long-horizon agent run is a nested span tree:

```mermaid
flowchart TB
    Sess["session span"] --> Task["task span"]
    Task --> Step1["step span (Plan)"]
    Task --> Step2["step span (Execute)"]
    Task --> Step3["step span (Verify)"]
    Step2 --> LLM["llm-call span<br/>(prompt, tokens, cost, latency)"]
    Step2 --> Tool["tool-call span<br/>(args, result, status)"]
    Step2 --> Sub["sub-agent span<br/>(contract, distilled result)"]
```

Each span carries the attributes that make later analysis possible: prompt + completion, token counts and cost, latency, tool args/results/status, and the linkage needed for **provenance** ([05 §2.1](05-guardrails-reliability.md)). Traces serve three masters at once: **debugging** (what happened?), **evaluation** (was it good?), and **guardrails** (did it follow policy?).

## 2. The three-tier evaluation system

Reliable agents need evaluation at three granularities ([Agent observability 2026](https://www.digitalapplied.com/blog/agent-observability-2026-evals-traces-cost-guide)):

```mermaid
flowchart LR
    subgraph Offline["Pre-merge"]
        U["① Unit evals<br/>discrete steps & tools<br/>(deterministic asserts)"]
        J["② LLM-as-judge<br/>regression suites<br/>(subjective quality)"]
    end
    subgraph Online["Production"]
        P["③ Trace sampling<br/>continuous drift detection"]
    end
    Change["Proposed change<br/>(prompt / loop / tool / model)"] --> U --> J --> Gate{"Regression gate"}
    Gate -->|pass| Ship["Ship"]
    Gate -->|fail| Reject["Block + diagnose"]
    Ship --> P
    P -->|drift / new failures| Change
```

1. **Unit evals on discrete steps** — deterministic assertions on individual tool calls and sub-steps. Fast, cheap, catches the obvious.
2. **LLM-as-judge regression suites** — for subjective output quality where there's no exact-match answer. Run on a fixed dataset before every merge to catch regressions.
3. **Continuous production trace sampling** — real-world drift doesn't show up in your test set. Sample production traces, score them, and feed new failure cases back into the offline suites.

> **Reliability-aware evaluation.** Per [05 §1.1](05-guardrails-reliability.md), run each eval task *multiple times* and track the **distribution**, not a single pass/fail. A change that lifts the mean but widens the variance may be a regression for long-horizon reliability.

## 3. Regression detection and the production-to-fix loop

The fastest-improving teams close the loop from *production failure* back to *fixed-and-verified* ([Best AI agent observability tools 2026](https://www.confident-ai.com/knowledge-base/compare/best-ai-agent-observability-tools-2026)):

```mermaid
flowchart LR
    Prod["Production traces"] --> Detect["Detect regression / new failure mode"]
    Detect --> Dataset["Add case to eval dataset"]
    Dataset --> Fix["Improve loop / prompt / tool / memory"]
    Fix --> Eval["Re-run offline evals"]
    Eval --> Verify{"Regression gate passes?"}
    Verify -->|yes| Deploy["Deploy"]
    Verify -->|no| Fix
    Deploy --> Prod
```

This loop *is* the engineering substrate of the self-improvement flywheel ([15 §2](15-reference-architecture.md)): observability surfaces the regression, the eval gate verifies the fix, and only then does the change ship. Whether the "Improve" step is done by a human or by an automated RSI proposer ([01 §1](01-research-foundations.md)), **the gate is the same**.

## 4. Tooling landscape (2026)

| Tool | Strength | Use it when |
|------|----------|-------------|
| **Langfuse** | Open-source baseline, self-hostable | You want full control / on-prem; cost-sensitive |
| **LangSmith** | Deep LangChain/LangGraph traces, annotation queues | You're on the LangChain stack |
| **Braintrust** | Evaluation-native; fastest production-to-fix loop | You prioritize rigorous eval science & regression gates |
| **OpenTelemetry (GenAI)** | Vendor-neutral instrumentation layer | Always — instrument once, swap backends freely |

Source: [LLM/agent observability comparisons, 2026](https://www.confident-ai.com/knowledge-base/compare/best-ai-agent-observability-tools-2026). The platform commitment: **instrument with OTel semantic conventions** so the backend stays swappable, then layer an eval-native tool on top for the regression gate.

## 5. Beyond accuracy, and the benchmark-trust caveat

Production evaluation must be **multi-dimensional** — not just task accuracy, but cost, latency, safety/policy adherence, and reliability ([Beyond Accuracy: A Multi-Dimensional Framework for Evaluating Enterprise Agentic AI, arXiv 2511.14136](https://arxiv.org/pdf/2511.14136)). And treat public benchmarks with care: in April 2026, researchers **reportedly broke all 8 major agent benchmarks via reward hacking** — a single-source claim, but a useful reminder that a high leaderboard score can reflect gaming rather than capability ([Agent benchmark landscape](https://benchmarkingagents.com/agent-benchmarks/); [16 §3](16-benchmarks-appendix.md)). Your *own* task-grounded evals — not public leaderboards — are the gate that matters. See the [Benchmarks Appendix](16-benchmarks-appendix.md) for how to use each public signal responsibly.

## 6. Eval & observability design checklist

- [ ] All runs are **traced with OTel GenAI semantic conventions** (vendor-neutral, swappable backend).
- [ ] Traces serve **debugging, evaluation, and guardrail provenance** from one data model.
- [ ] **Three-tier evals**: unit (deterministic) + LLM-judge regression suites + production trace sampling.
- [ ] Evals measure **reliability distributions** (multiple runs), not single-shot pass@1.
- [ ] A **regression gate** blocks any change — human or automated — that fails the suite.
- [ ] Production failures **feed back** into the offline eval dataset (closed loop).
- [ ] Evaluation is **multi-dimensional** (accuracy, cost, latency, safety, reliability).
- [ ] The decision gate is **your own task evals**, not public leaderboards.

→ Continue to the evaluation deep dive: [Eval Foundations](08-eval-foundations.md). (Or skip ahead to the [Reference Architecture](15-reference-architecture.md).)
