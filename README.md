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
| 02 | [Agent Harness](02-agent-harness.md) | Agent loop, tools, prompt scaffolding, execution env, capability primitives |
| 03 | [Orchestration](03-orchestration.md) | Memory, state, multi-agent coordination, task decomposition |
| 04 | [Guardrails & Reliability](04-guardrails-reliability.md) | Reliability science, failure modes, layered guardrails, recovery |
| 05 | [Extension Layer](05-extension-layer.md) | MCP, code-execution-with-MCP, capability onboarding, sandboxing |
| 06 | [Evaluation & Observability](06-evaluation-observability.md) | Three-tier evals, OTel tracing, regression detection |
| 07 | [Reference Architecture](07-reference-architecture.md) | End-to-end platform blueprint, sequence + deployment views, the flywheel |
| 08 | [Benchmarks Appendix](08-benchmarks-appendix.md) | Benchmark landscape table + how to use each signal |
| 09 | [Bibliography](09-bibliography.md) | All sources, grouped, with annotations |

## The five pillars at a glance

1. **Agent harness** — the runtime control plane: agent loop, tool dispatch, prompt scaffolding, execution environments, capability primitives.
2. **Orchestration** — horizontal scaling: memory, state management, multi-agent coordination, task decomposition.
3. **Guardrails & reliability** — robustness across failures, unexpected model behavior, and edge cases on long-horizon tasks.
4. **Extension layer** — the fast path to bring new tools, APIs, and environments online (MCP + sandboxes).
5. **Evaluation & observability** — measure agent behavior, catch regressions, iterate quickly.

> **Provenance & scope.** Every non-obvious claim links to a source in the document and in [09-bibliography](09-bibliography.md). Nothing here is sent to external services — it is a local set of files.
