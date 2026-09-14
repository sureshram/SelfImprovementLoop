# The Self-Improvement Loop — An Agentic Platform Dossier

A durable, well-linked research-and-design dossier for building an **agentic platform**: the harness, orchestration, guardrails, extension layer, and evaluation/observability that turn a raw model into a reliable long-horizon agent. Written through the lens of **recursive self-improvement, loop engineering, and context engineering**.

This is a *knowledge-base artifact* — meant to be read, extended, and revisited, not consumed once. Research is high-signal and capped at **2026**.

---

## How to read this

**Option A — Obsidian / any Markdown viewer (recommended, zero setup).**
Open this folder. Every document is plain Markdown with Mermaid diagram fences and relative cross-links — both render natively in Obsidian. This is the primary KB experience.

**Option B — Browser reader (`index.html`).**
`index.html` is a self-contained single-page reader (sidebar TOC + Mermaid rendering via CDN). Because browsers block `fetch()` of local files under `file://`, serve the folder over HTTP:

```bash
cd "/Users/suresh/tech/A-Architecture/SelfImprovementLoop"
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## Map of contents

| # | Document | What's inside |
|---|----------|---------------|
| 00 | [Overview](00-overview.md) | The reliability thesis, the 5-pillar platform, design tenets, system-context diagram |
| 01 | [Research Foundations](01-research-foundations.md) | Recursive self-improvement · loop engineering · context engineering |
| 02 | [RAG Systems](02-rag-systems.md) | Retrieval-augmented generation: what/why/how, risks & mitigations, tools, industry landscape |
| 03 | [Agent Harness](03-agent-harness.md) | Agent loop, tools, prompt scaffolding, execution env, capability primitives |
| 04 | [Context Engineering](04-context-engineering.md) | The window as a managed resource: cache-aware assembly, write/select/compress/isolate, failure taxonomy, Manus/Cognition/LangChain lessons |
| 05 | [Orchestration](05-orchestration.md) | Memory, state, multi-agent coordination, task decomposition |
| 06 | [Guardrails & Reliability](06-guardrails-reliability.md) | Reliability science, failure modes, layered guardrails, recovery |
| 07 | [Durable Execution](07-durable-execution.md) | State models, journaled replay, idempotency, engines (Temporal/Restate/Inngest/DBOS/LangGraph), time travel, HITL pauses |
| 08 | [Extension Layer](08-extension-layer.md) | MCP, code-execution-with-MCP, capability onboarding, sandboxing |
| 09 | [Evaluation & Observability](09-evaluation-observability.md) | Three-tier evals, OTel tracing, regression detection |
| 10 | [Eval Foundations](10-eval-foundations.md) | Why evals exist: LLM/RAG/agent failure modes, why unit tests don't work, terminology, the four evaluation types |
| 11 | [Eval Metrics](11-eval-metrics.md) | The metrics catalog: correctness, generation quality, embedding similarity, LLM-as-judge, pairwise ranking |
| 12 | [RAG Evaluation](12-rag-evaluation.md) | Per-stage RAG eval: retrieval metrics, context quality, faithfulness, groundedness, frameworks |
| 13 | [Agent Evaluation](13-agent-evaluation.md) | Trajectory, tool-selection, planning, multi-turn evaluation + agent-eval frameworks |
| 14 | [Eval Pipelines & Production](14-eval-pipelines-production.md) | Evals as CI/CD: golden datasets, versioning, regression gates; online eval & observability platforms |
| 15 | [Advanced Eval & Program](15-eval-advanced-and-program.md) | Safety/red-teaming/synthetic-data topics, landmark papers, hands-on projects, 12-week plan, capstone |
| 16 | [AI Memory Architecture](16-ai-memory-architecture.md) | Memory types (working/episodic/semantic/procedural), retrieval-vs-memory, open-source & commercial systems, risks, benchmarks |
| 17 | [Platform Services](17-platform-services.md) | The production ring: model gateway, identity & delegation, secrets, tenancy, sessions/API, agent registry, durable jobs, cost & data governance |
| 18 | [Agent Identity](18-agent-identity.md) | Agents as principals: token exchange & delegation, MCP authorization, confused deputy, SPIFFE/DID/A2A standards, vendor landscape |
| 19 | [Reference Architecture](19-reference-architecture.md) | End-to-end platform blueprint, sequence + deployment views, the flywheel |
| 20 | [Benchmarks Appendix](20-benchmarks-appendix.md) | Benchmark landscape table + how to use each signal |
| 21 | [Bibliography](21-bibliography.md) | All sources, grouped, with annotations |

## The five pillars at a glance

1. **Agent harness** — the runtime control plane: agent loop, tool dispatch, prompt scaffolding, execution environments, capability primitives.
2. **Orchestration** — horizontal scaling: memory, state management, multi-agent coordination, task decomposition.
3. **Guardrails & reliability** — robustness across failures, unexpected model behavior, and edge cases on long-horizon tasks.
4. **Extension layer** — the fast path to bring new tools, APIs, and environments online (MCP + sandboxes).
5. **Evaluation & observability** — measure agent behavior, catch regressions, iterate quickly.

## Tabled research areas

First-class systems identified in review but not yet promoted to their own documents — each currently lives as scattered subsections. Next candidates for the deep-dive treatment:

1. **Sandboxing & Execution Environments** — isolation tech (microVMs, gVisor), resource limits, sandbox pools; today split across [03 §5](03-agent-harness.md) and [08 §4](08-extension-layer.md).
2. **Multi-Agent Coordination & A2A** — topologies, coordination protocols, inter-agent communication standards; today buried in [05 §3](05-orchestration.md).
3. **Agent Security & Threat Model** — prompt injection, memory poisoning, tool supply chain, exfiltration; today thinly scattered across [06](06-guardrails-reliability.md), [15 §1.3–1.4](15-eval-advanced-and-program.md), [16 §6](16-ai-memory-architecture.md), and `additional-research/`.
4. **Human-in-the-Loop & Approval Workflows** — approval UX, escalation policy, oversight ergonomics; only passing mentions today.
5. **Judge & Reward-Model Infrastructure** — LLM-as-judge as a platform service; today split between [11 §4](11-eval-metrics.md) and [15 §1.2](15-eval-advanced-and-program.md).
6. **The Data Engine** — golden datasets & synthetic data generation as an operational asset; today split between [14 §2](14-eval-pipelines-production.md) and [15 §1.1](15-eval-advanced-and-program.md).
7. **The Improvement Engine** — automated prompt/loop optimization (DSPy/GEPA-class) that mechanically closes the flywheel; today only conceptual in [01](01-research-foundations.md) and [19 §3](19-reference-architecture.md).

> **Provenance & scope.** Every non-obvious claim links to a source in the document and in [21-bibliography](21-bibliography.md). Nothing here is sent to external services — it is a local set of files.

## Additional References

 1. [Harness Design](https://lilianweng.github.io/posts/2026-07-04-harness/#workflow-design)
 2. [AI Agents](https://docs.haystack.deepset.ai/docs/intro)
 3. Using company knowledge base document retrieval as an example explain AI trade-offs (cost, latency, accuracy, compliance): https://chatgpt.com/c/6a8dfca2-9f38-83e8-a69e-2992b49ad36c
 4. MCP: https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli