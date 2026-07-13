# 00 · Overview — The Self-Improvement Loop Platform

> **Thesis.** Raw model intelligence is no longer the binding constraint on production agents — *the harness is*. The same model, wrapped in a better loop, can move from average to top-tier; and one practitioner case study reports driving an 8B model behind disciplined guardrails from 53% to 99% on agentic workflows. The platform we describe here is the engineering around the model that makes long-horizon autonomy reliable, observable, and continuously improving.

Related: [Research Foundations](01-research-foundations.md) · [Reference Architecture](19-reference-architecture.md)

---

## 1. Why this exists

A frontier model is a **stateless token predictor**. By itself it cannot run for hours, recover from a crashed tool call, remember what it learned yesterday, safely touch a production database, or tell you whether last week's change made it worse. All of that lives in the *harness* — the runtime software around the model. As of 2026 the field calls the discipline of building that runtime **harness engineering** (and the narrower art of designing the control flow, **loop engineering**). Practitioner analyses attribute roughly **65% of enterprise AI failures to harness defects** — context drift, schema misalignment, state degradation — not to the model ([Agent Harness Engineering: The AI Control Plane](https://medium.com/@adnanmasood/agent-harness-engineering-the-rise-of-the-ai-control-plane-938ead884b1d), [Harness Engineering guide, 2026](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026)); treat the exact number as a practitioner estimate rather than a measured study result — the direction (failures live in the runtime, not the model) is the durable claim.

This dossier designs that runtime as a **platform of five pillars**, and frames the whole thing as a *self-improvement loop*: the system observes its own behavior, evaluates it, and feeds improvements back into its loop, prompts, tools, and policies — manually today, increasingly automatically tomorrow ([Research Foundations](01-research-foundations.md)).

## 2. The five pillars

```mermaid
flowchart TB
    subgraph World["External World"]
        APIs["APIs / SaaS"]
        Repos["Code & Data"]
        Web["Web / Browsers"]
        OS["OS / Computers"]
    end

    subgraph Platform["Agentic Platform"]
        direction TB
        subgraph CP["Control Plane"]
            Harness["① Agent Harness<br/>loop · tools · prompt scaffolding<br/>execution env · primitives"]
            Orch["② Orchestration<br/>memory · state · multi-agent<br/>task decomposition"]
        end
        subgraph Safety["Reliability Plane"]
            Guard["③ Guardrails & Reliability<br/>checkpoints · provenance<br/>recovery · policy"]
        end
        subgraph Fabric["Extension Fabric"]
            Ext["④ Extension Layer<br/>MCP · sandboxes<br/>capability onboarding"]
        end
        subgraph Spine["Observability Spine"]
            Eval["⑤ Evaluation & Observability<br/>traces · evals · regression"]
        end
    end

    Model["🧠 Model core<br/>(stateless reasoner)"]

    Model <--> Harness
    Harness <--> Orch
    Harness --> Guard
    Harness <--> Ext
    Ext <--> World
    Guard -.guards.-> Ext
    Eval -.instruments.-> CP
    Eval -.instruments.-> Fabric
    Eval -.instruments.-> Safety
    Eval ==>|regressions & insights| Harness
```

| Pillar | Owns | Core question | Doc |
|--------|------|---------------|-----|
| ① Agent harness | The loop, tool dispatch, context assembly, primitives | *How does one agent think and act, turn by turn?* | [03](03-agent-harness.md) |
| ② Orchestration | Memory, state, multi-agent topologies, decomposition | *How do we scale beyond one agent / one context window?* | [05](05-orchestration.md) |
| ③ Guardrails & reliability | Checkpoints, provenance, recovery, policy | *How does it survive failures and bad model behavior?* | [06](06-guardrails-reliability.md) |
| ④ Extension layer | MCP, sandboxes, onboarding new capabilities | *How fast can we give it a new tool, safely?* | [08](08-extension-layer.md) |
| ⑤ Eval & observability | Traces, evals, regression gates | *How do we know if it's good, and getting better?* | [09](09-evaluation-observability.md) |

## 3. Design tenets

These recur across every pillar; they are the platform's opinions.

1. **The model is a stateless reasoner; the harness is the system.** Keep capability in the runtime, not baked into prompts you cannot version or test. ([03](03-agent-harness.md))
2. **Context is the scarce resource, not compute.** Performance degrades measurably as context grows ("context rot"); curate what enters the window every turn. Treat tokens as budget. ([01](01-research-foundations.md), [03](03-agent-harness.md))
3. **Design the loop, not the prompt.** Reliability comes from structured control flow (Plan → Execute → Verify) and recovery, not from a cleverer system prompt. ([01](01-research-foundations.md), [03](03-agent-harness.md))
4. **Everything is checkpointed and replayable.** Long-horizon work must survive crashes, context exhaustion, and bad turns by resuming from durable state. ([05](05-orchestration.md), [06](06-guardrails-reliability.md))
5. **Capabilities arrive through one fabric.** New tools/APIs/environments come online via a single typed, sandboxed extension layer (MCP), so onboarding is fast and uniformly governed. ([08](08-extension-layer.md))
6. **If it isn't evaluated, it doesn't exist.** Every behavior is traced; every change passes offline evals + LLM-judge regression suites + production sampling before it ships. ([09](09-evaluation-observability.md))
7. **Close the loop.** Observability → eval regressions → improvements to loop/prompt/tools is the *self-improvement flywheel*; automate as much of it as safety allows. ([19](19-reference-architecture.md))

## 4. The reliability gap (why this is hard)

As of 2026, frontier agents score in the **mid-70s on SWE-bench Verified** but only the **high-30s on OSWorld** — far below knowledge-benchmark levels — and most majors have proven vulnerable to reward hacking ([Agent benchmark landscape, 2026](https://benchmarkingagents.com/agent-benchmarks/)). METR's time-horizon work shows the *length* of task an agent can reliably finish has been doubling roughly every 7 months, but "reliably" is doing heavy lifting: a model that finishes a 2-hour task 50% of the time may have a sound strategy *or* may just be getting lucky ([Beyond pass@1, arXiv 2603.29231](https://arxiv.org/html/2603.29231v1)). Closing that gap is a *systems* problem — exactly the five pillars below.

## 5. How to navigate

Start with [Research Foundations](01-research-foundations.md) for the conceptual spine (RSI · loop · context engineering), then read the pillars [03](03-agent-harness.md)–[09](09-evaluation-observability.md) in any order. Three first-class systems get their own deep dives woven into the pillar sequence: [Context Engineering](04-context-engineering.md) (right after the harness that operationalizes it), [Durable Execution](07-durable-execution.md) (after guardrails — state, checkpointing, recovery), and, later in the platform ring, [Agent Identity](18-agent-identity.md). Pillar ⑤ has a six-part deep dive — [Eval Foundations](10-eval-foundations.md), [Eval Metrics](11-eval-metrics.md), [RAG Evaluation](12-rag-evaluation.md), [Agent Evaluation](13-agent-evaluation.md), [Eval Pipelines & Production](14-eval-pipelines-production.md), and [Advanced Eval & Program](15-eval-advanced-and-program.md) — then read [AI Memory Architecture](16-ai-memory-architecture.md) for a deep dive on memory types, retrieval-vs-memory, and open-source/commercial systems, then [Platform Services](17-platform-services.md) for the production ring around the runtime (gateway, identity, tenancy, sessions, registry, jobs, governance) and [Agent Identity](18-agent-identity.md) for the identity/delegation deep dive spun out of it, and finish with the [Reference Architecture](19-reference-architecture.md) which ties them into one blueprint and the self-improvement flywheel. The [Benchmarks Appendix](20-benchmarks-appendix.md) and [Bibliography](21-bibliography.md) are reference material.
