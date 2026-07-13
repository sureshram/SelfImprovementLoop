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
| 04 | [Orchestration](04-orchestration.md) | Memory, state, multi-agent coordination, task decomposition |
| 05 | [Guardrails & Reliability](05-guardrails-reliability.md) | Reliability science, failure modes, layered guardrails, recovery |
| 06 | [Extension Layer](06-extension-layer.md) | MCP, code-execution-with-MCP, capability onboarding, sandboxing |
| 07 | [Evaluation & Observability](07-evaluation-observability.md) | Three-tier evals, OTel tracing, regression detection |
| 08 | [Eval Foundations](08-eval-foundations.md) | Why evals exist: LLM/RAG/agent failure modes, why unit tests don't work, terminology, the four evaluation types |
| 09 | [Eval Metrics](09-eval-metrics.md) | The metrics catalog: correctness, generation quality, embedding similarity, LLM-as-judge, pairwise ranking |
| 10 | [RAG Evaluation](10-rag-evaluation.md) | Per-stage RAG eval: retrieval metrics, context quality, faithfulness, groundedness, frameworks |
| 11 | [Agent Evaluation](11-agent-evaluation.md) | Trajectory, tool-selection, planning, multi-turn evaluation + agent-eval frameworks |
| 12 | [Eval Pipelines & Production](12-eval-pipelines-production.md) | Evals as CI/CD: golden datasets, versioning, regression gates; online eval & observability platforms |
| 13 | [Advanced Eval & Program](13-eval-advanced-and-program.md) | Safety/red-teaming/synthetic-data topics, landmark papers, hands-on projects, 12-week plan, capstone |
| 14 | [AI Memory Architecture](14-ai-memory-architecture.md) | Memory types (working/episodic/semantic/procedural), retrieval-vs-memory, open-source & commercial systems, risks, benchmarks |
| 15 | [Platform Services](15-platform-services.md) | The production ring: model gateway, identity & delegation, secrets, tenancy, sessions/API, agent registry, durable jobs, cost & data governance |
| 16 | [Reference Architecture](16-reference-architecture.md) | End-to-end platform blueprint, sequence + deployment views, the flywheel |
| 17 | [Benchmarks Appendix](17-benchmarks-appendix.md) | Benchmark landscape table + how to use each signal |
| 18 | [Bibliography](18-bibliography.md) | All sources, grouped, with annotations |

## The five pillars at a glance

1. **Agent harness** — the runtime control plane: agent loop, tool dispatch, prompt scaffolding, execution environments, capability primitives.
2. **Orchestration** — horizontal scaling: memory, state management, multi-agent coordination, task decomposition.
3. **Guardrails & reliability** — robustness across failures, unexpected model behavior, and edge cases on long-horizon tasks.
4. **Extension layer** — the fast path to bring new tools, APIs, and environments online (MCP + sandboxes).
5. **Evaluation & observability** — measure agent behavior, catch regressions, iterate quickly.

> **Provenance & scope.** Every non-obvious claim links to a source in the document and in [18-bibliography](18-bibliography.md). Nothing here is sent to external services — it is a local set of files.
