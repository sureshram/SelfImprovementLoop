# 06 · Guardrails & Reliability — Surviving Failures, Bad Behavior, and Edge Cases

> **Pillar ③.** Long-horizon autonomy means more chances to fail: a tool times out, the model hallucinates a step, a sub-agent goes off-contract, context rots, the process crashes at hour two. Reliability engineering is the discipline of making the *whole task* succeed despite unreliable *parts*. As one practitioner case study reports: disciplined guardrails took an 8B model from **53% to 99%** on agentic workflows — reliability, not raw intelligence, was the bottleneck.

Related: [Orchestration](05-orchestration.md) · [Agent Harness](03-agent-harness.md) · [Evaluation & Observability](09-evaluation-observability.md)

---

## 1. Reliability science for long-horizon agents

### 1.1 Beyond pass@1

The headline metric `pass@1` (does it succeed once?) hides the thing that matters for autonomy: **consistency**. METR's time-horizon work measures the **"50% success horizon"** — the task duration at which a model's success rate drops to 50%, which has roughly doubled every 7 months from 2019–2024. But a 50% rate on a 2-hour task is ambiguous: it could mean a *consistent strategy that fails half the time on genuinely hard instances*, or *inconsistent execution that gets lucky half the time*. These demand opposite fixes ([Beyond pass@1: A Reliability Science Framework for Long-Horizon LLM Agents, arXiv 2603.29231](https://arxiv.org/html/2603.29231v1)).

```mermaid
flowchart LR
    subgraph curve["Success rate falls as task duration grows →"]
        h1["short task: ~95%"] --> h2["medium: ~75%"] --> h3["50% horizon"] --> h4["long: ~20%"]
    end
    h3 -.- note["Two models can share a 50% horizon<br/>for opposite reasons:<br/>• consistent strategy, hard instances<br/>• inconsistent execution, lucky runs"]
```

**Platform implication:** measure *reliability distributions*, not single-shot pass rates — run each eval task multiple times and look at variance ([09](09-evaluation-observability.md)). A high-variance agent needs *recovery and verification* engineering; a low-variance-but-failing agent needs *capability or strategy* work.

### 1.2 Where failures actually come from

Analysis of **1,600+ annotated traces across seven frameworks** found the dominant failure modes are **specification failures (~41.8%)** — under-specified tasks, missing constraints, ambiguous success criteria — and **inter-agent coordination failures (~36.9%)**. Crucially, **~79% of failures are *not* infrastructure problems** (MAST failure taxonomy, [*Why Do Multi-Agent LLM Systems Fail?*, arXiv 2503.13657](https://arxiv.org/abs/2503.13657); popularized in the [guardrails engineering playbook](https://dev.to/monuminu/llm-agent-guardrails-the-engineering-playbook-for-taking-an-8b-local-model-from-53-to-99-on-18c)). You cannot retry your way out of a badly specified task — so guardrails must start at *specification* (clear objectives, success criteria, contracts) and *coordination* ([05 §3](05-orchestration.md)), not just at the output filter.

## 2. Layered guardrails

Guardrails are defense-in-depth: check the **input**, constrain the **runtime**, filter the **output** ([LLM Guardrails 2026](https://futureagi.com/blog/llm-guardrails-safeguarding-ai-2025/)).

```mermaid
flowchart TB
    in["Input"] --> G1
    subgraph G1["① Input guardrails"]
        v["Validate & sanitize<br/>prompt-injection / policy checks<br/>clarify under-specified tasks"]
    end
    G1 --> RT
    subgraph RT["② Runtime guardrails"]
        c["Action allow/deny lists<br/>resource & rate limits<br/>runtime monitoring (ProbGuard)<br/>human-in-loop for high-risk acts"]
    end
    RT --> G3
    subgraph G3["③ Output guardrails"]
        o["Verify claims vs evidence<br/>schema / format checks<br/>provenance attestation"]
    end
    G3 --> out["Output"]
```

| Layer       | Mechanisms                                                                                                                                                                                                                                                                                      |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Input**   | Sanitize/validate; detect prompt injection; **resolve under-specification** before acting (the #1 failure source)                                                                                                                                                                               |
| **Runtime** | Action allow/deny lists; least-privilege tool/scopes ([08](08-extension-layer.md)); rate & resource limits; **probabilistic runtime monitoring** of agent behavior ([ProbGuard, arXiv 2508.00500](https://arxiv.org/pdf/2508.00500)); human-in-the-loop gate for irreversible/high-risk actions |
| **Output**  | Verify claims against retrieved evidence (semantic provenance); check execution followed authorized steps (procedural provenance); schema/format validation                                                                                                                                     |

### 2.1 Provenance: semantic + procedural

Effective guardrails need **two kinds of provenance** ([From Agent Traces to Trust: A Survey of Evidence Tracing and Execution Provenance, arXiv 2606.04990](https://arxiv.org/html/2606.04990)):

- **Semantic provenance** — does the *evidence* actually support the claim the agent made?
- **Procedural provenance** — did the *execution* follow the authorized sequence of steps?

Both require complete, queryable traces — which is exactly what the observability spine provides ([09](09-evaluation-observability.md)). Guardrails and observability are two views of the same trace data.

## 3. Failure recovery

Reliability is recovery, not perfection. The four recovery patterns — **retry with backoff** for transient errors, **journal/checkpoint replay** (resume from durable state, never restart), the **Ralph Loop** (reinject intent into a clean window on context exhaustion, [01 §2.3](01-research-foundations.md)), and **human escalation** via the `ask` primitive ([03 §3](03-agent-harness.md)) — plus the engine machinery that makes them automatic (failure detection, rescheduling, idempotent side effects) are the subject of their own deep dive: see [Durable Execution](07-durable-execution.md).

## 4. Determinism where you can get it

For validated, repeatable workflows, the most reliable agent is **no agent at all at runtime**: once a workflow is proven, *compile it to deterministic code* and run that, reserving the LLM for the genuinely novel parts ([Compiled AI: Deterministic Code Generation for LLM-Based Workflow Automation, arXiv 2604.05150](https://arxiv.org/pdf/2604.05150)). This is the reliability dual of RSI: the system *promotes* a reliable learned procedure into a deterministic artifact (procedural memory → compiled code), shrinking the surface where stochastic behavior can hurt you. Durable-execution journals supply the recording that makes this promotion cheap ([07 §5](07-durable-execution.md)).

## 5. Reliability & guardrails design checklist

- [ ] Evals measure **reliability distributions** (multiple runs, variance), not single-shot pass@1 ([09](09-evaluation-observability.md)).
- [ ] Guardrails start at **specification** (clear objective + success criteria) — the #1 failure source.
- [ ] Three layers in place: **input validation**, **runtime constraints/monitoring**, **output/provenance verification**.
- [ ] High-risk / irreversible actions require **human-in-the-loop**.
- [ ] **Both** semantic and procedural provenance are recorded and checkable.
- [ ] Recovery **resumes from checkpoints**; transient errors retry with backoff; premature exits trigger Ralph-style reinjection ([07](07-durable-execution.md)).
- [ ] Proven workflows are **compiled to deterministic code** where feasible.

→ Continue to [Durable Execution](07-durable-execution.md).
