# 10 · Bibliography

> All sources, grouped by theme, with one-line annotations. Research is capped at **2026**. arXiv IDs in the 2510–2606 range correspond to Oct 2025–Jun 2026.

Related: [Overview](00-overview.md) · back to any pillar [03](03-agent-harness.md)–[07](07-evaluation-observability.md).

---

## Recursive self-improvement & loop engineering

- **Gödel Agent: A Self-Referential Agent Framework for Recursive Self-Improvement** — [arXiv 2410.04444](https://arxiv.org/abs/2410.04444) (ACL 2025). Agent dynamically modifies its own logic via an LLM, no predefined optimizer; surpasses hand-crafted agents.
- **Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents** — [arXiv 2505.22954](https://arxiv.org/abs/2505.22954). Empirical evaluation replaces formal proof; open-ended archive avoids local optima. The core RSI pattern.
- **Agentic Context Engineering (ACE): Evolving Contexts for Self-Improving Language Models** — [arXiv 2510.04618](https://arxiv.org/abs/2510.04618). Self-improvement without fine-tuning via Generator/Reflector/Curator delta-updates; avoids brevity bias & context collapse.
- **Self-Improvement of LLMs: A Technical Overview and Future Outlook** — [arXiv 2603.25681](https://arxiv.org/pdf/2603.25681). Survey of the self-improvement design space.
- **DARWIN: Dynamic Agentically Rewriting Self-Improving Network** — [arXiv 2602.05848](https://arxiv.org/pdf/2602.05848). Agents that rewrite their own scaffolding.
- **From Language Models to Practical Self-Improving Computer Agents** — [arXiv 2404.11964](https://arxiv.org/pdf/2404.11964). Practical self-improving computer agents.
- **FLEX: Continuous Agent Evolution via Forward Learning from Experience** — [arXiv 2511.06449](https://arxiv.org/pdf/2511.06449). Experience-driven evolution.
- **Loop Engineering: A Complete Guide from Prompt to Harness Engineering** — [tosea.ai, 2026](https://tosea.ai/blog/loop-engineering-ai-agents-complete-guide-2026). PEV loop, "design the loop, not the prompt."

## Agent harness & loop architecture

- **Architectural Design Decisions in AI Agent Harnesses** — [arXiv 2604.18071](https://arxiv.org/html/2604.18071v1). Taxonomy of harness design decisions.
- **Natural-Language Agent Harnesses** — [arXiv 2603.25723](https://arxiv.org/pdf/2603.25723). NL-driven harness design.
- **Agent Harness Engineering — The Rise of the AI Control Plane** — [Medium, Adnan Masood, 2026](https://medium.com/@adnanmasood/agent-harness-engineering-the-rise-of-the-ai-control-plane-938ead884b1d). Harness defects = ~65% of enterprise AI failures.
- **What Is Harness Engineering? Complete Guide (2026)** — [NxCode](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026).
- **Harness Engineering for AI Coding Agents** — [Augment Code](https://www.augmentcode.com/guides/harness-engineering-ai-coding-agents).
- **Agentic Harness Engineering: LLMs as the New OS** — [Decoding AI](https://www.decodingai.com/p/agentic-harness-engineering).
- **awesome-harness-engineering** — [GitHub](https://github.com/ai-boost/awesome-harness-engineering). Curated list: patterns, evals, memory, MCP, permissions, observability.

## Context engineering

- **Effective context engineering for AI agents** — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents). Compaction, structured note-taking, sub-agent isolation; quality > size.
- **Automatic context compaction** — [Claude cookbook](https://platform.claude.com/cookbook/tool-use-automatic-context-compaction). Production compaction API (`compact-2026-01-12`).
- **Context Rot: How Increasing Input Tokens Impacts LLM Performance** — [Chroma technical report](https://research.trychroma.com/context-rot). The 18-model study: performance degrades at every increment of context growth. (Practitioner summary: [Fighting Context Rot — Inkeep](https://inkeep.com/blog/fighting-context-rot).)
- **Lost in the Middle: How Language Models Use Long Contexts** — [arXiv 2307.03172](https://arxiv.org/abs/2307.03172). The original mid-context accuracy-drop result (Liu et al., 2023).
- **LOCA-bench: Benchmarking Language Agents Under Controllable and Extreme Context Growth** — [arXiv 2602.07962](https://arxiv.org/pdf/2602.07962).
- **AgentSwing: Adaptive Parallel Context Management Routing for Long-Horizon Web Agents** — [arXiv 2603.27490](https://arxiv.org/pdf/2603.27490).
- **Tokalator: A Context Engineering Toolkit for AI Coding Assistants** — [arXiv 2604.08290](https://arxiv.org/pdf/2604.08290).

## Orchestration, memory & state

- **How we built our multi-agent research system** — [Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system). Orchestrator-worker; 90%+ over single-agent; tokens explain ~80% of variance; ~15× cost; sub-agent contracts.
- **Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management** — [arXiv 2601.01885](https://arxiv.org/pdf/2601.01885). Unifying STM/LTM management.
- **BMAM: Brain-inspired Multi-Agent Memory Framework** — [arXiv 2601.20465](https://arxiv.org/pdf/2601.20465).
- **KLong: Training LLM Agent for Extremely Long-horizon Tasks** — [arXiv 2602.17547](https://arxiv.org/abs/2602.17547).
- **AOrchestra: Automating Sub-Agent Creation for Agentic Orchestration** — [arXiv 2602.03786](https://arxiv.org/pdf/2602.03786).
- **LangGraph Multi-Agent Orchestration: Framework Guide & Architecture** — [Latenode, 2025](https://latenode.com/blog/ai-frameworks-technical-infrastructure/langgraph-multi-agent-orchestration/langgraph-multi-agent-orchestration-complete-framework-guide-architecture-analysis-2025).
- **Multi-Agent AI Systems in 2026: Frameworks, Patterns, Production** — [Future AGI](https://futureagi.com/blog/multi-agent-systems-2025/).
- **Best Multi-agent Orchestration Frameworks in 2026** — [TrueFoundry](https://www.truefoundry.com/blog/multi-agent-orchestration-frameworks). Checkpointed vs event-sourced vs ephemeral.

## Guardrails & reliability

- **Why Do Multi-Agent LLM Systems Fail? (MAST)** — [arXiv 2503.13657](https://arxiv.org/abs/2503.13657). Failure taxonomy from 1,600+ annotated traces across seven frameworks; specification (~42%) and inter-agent coordination (~37%) failures dominate — ~79% are not infrastructure problems.
- **Beyond pass@1: A Reliability Science Framework for Long-Horizon LLM Agents** — [arXiv 2603.29231](https://arxiv.org/html/2603.29231v1). 50% success horizon; consistent-strategy vs lucky-execution.
- **From Agent Traces to Trust: A Survey of Evidence Tracing and Execution Provenance** — [arXiv 2606.04990](https://arxiv.org/html/2606.04990). Semantic + procedural provenance.
- **ProbGuard: Probabilistic Runtime Monitoring for LLM Agent Safety** — [arXiv 2508.00500](https://arxiv.org/pdf/2508.00500).
- **Compiled AI: Deterministic Code Generation for LLM-Based Workflow Automation** — [arXiv 2604.05150](https://arxiv.org/pdf/2604.05150). Promote stable workflows to deterministic code.
- **LLM Agent Guardrails: Taking an 8B Model from 53% to 99%** — [DEV](https://dev.to/monuminu/llm-agent-guardrails-the-engineering-playbook-for-taking-an-8b-local-model-from-53-to-99-on-18c). Reliability playbook; Ralph Loop; failure-mode stats.
- **LLM Guardrails in 2026: Implementation Guide** — [Future AGI](https://futureagi.com/blog/llm-guardrails-safeguarding-ai-2025/). Layered input/runtime/output.

## Extension layer & MCP

- **Code execution with MCP: building more efficient AI agents** — [Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp). Servers-as-code-APIs; token/latency savings.
- **The 2026-07-28 MCP Specification Release Candidate** — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/). Stateless core, Extensions, Tasks, MCP Apps, auth hardening.
- **Complete Guide to MCP in 2026 — Architecture, Implementation, Enterprise Roadmap** — [DEV](https://dev.to/x4nent/complete-guide-to-mcp-model-context-protocol-in-2026-architecture-implementation-and-4a11).
- **MCP 2026: The Complete Developer's Guide** — [Essa Mamdani](https://essamamdani.com/blog/complete-guide-model-context-protocol-mcp-2026). 97M+ downloads; sandboxing guidance.

## Evaluation, observability & benchmarks

- **AI Agent Observability with OpenTelemetry and LangSmith** — [CallSphere](https://callsphere.ai/blog/ai-agent-observability-opentelemetry-langsmith-tracing). OTel GenAI semantic conventions.
- **Agent Observability 2026: Evals, Traces, Cost Guide** — [Digital Applied](https://www.digitalapplied.com/blog/agent-observability-2026-evals-traces-cost-guide). Three-tier evals.
- **Best AI Agent Observability Tools 2026** — [Confident AI](https://www.confident-ai.com/knowledge-base/compare/best-ai-agent-observability-tools-2026). Langfuse / LangSmith / Braintrust.
- **Beyond Accuracy: A Multi-Dimensional Framework for Evaluating Enterprise Agentic AI Systems** — [arXiv 2511.14136](https://arxiv.org/pdf/2511.14136).
- **AI Agent Benchmarks 2026 (SWE-bench, GAIA, OSWorld, τ²-bench, WebArena, Terminal-Bench)** — [Benchmarking Agents](https://benchmarkingagents.com/agent-benchmarks/). Includes reward-hacking caveat (Apr 12, 2026).
- **AI Agent Benchmarks 2026: 6 Tests That Matter** — [Decode the Future](https://decodethefuture.org/en/ai-agent-benchmarks-2026/).
- **OpenTelemetry GenAI semantic conventions** — [official spec](https://opentelemetry.io/docs/specs/semconv/gen-ai/). The vendor-neutral trace instrumentation standard.
- **τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment** — [arXiv 2506.07982](https://arxiv.org/abs/2506.07982). Tool-agent-user benchmark; policy adherence.
- **Gaia2: Benchmarking LLM Agents on Dynamic and Asynchronous Environments** — [arXiv 2602.11964](https://arxiv.org/pdf/2602.11964).
- **UltraHorizon: Benchmarking Agent Capabilities in Ultra Long-Horizon Scenarios** — [arXiv 2509.21766](https://arxiv.org/pdf/2509.21766).

## RAG systems

> Full annotated appendix (including tools & industry sources) lives inside [02 · RAG Systems §A](02-rag-systems.md). Key research anchors:

- **Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** — [arXiv 2005.11401](https://arxiv.org/abs/2005.11401). The original RAG paper (Lewis et al., 2020).
- **Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG** — [arXiv 2501.09136](https://arxiv.org/abs/2501.09136). Naive→Advanced→Modular→Graph→Agentic evolution; agentic design patterns.
- **SoK: Agentic RAG — Taxonomy, Architectures, Evaluation, and Research Directions** — [arXiv 2603.07379](https://arxiv.org/abs/2603.07379). 2026 systematization; agentic loop as finite-horizon POMDP.
- **Engineering the RAG Stack: Architecture and Trust Frameworks** — [arXiv 2601.05264](https://arxiv.org/abs/2601.05264). Full-stack architecture review.
- **A-RAG: Scaling Agentic RAG via Hierarchical Retrieval Interfaces** — [arXiv 2602.03442](https://arxiv.org/abs/2602.03442).
- **Graph-based Approaches and Functionalities in RAG: A Comprehensive Survey** — [arXiv 2504.10499](https://arxiv.org/abs/2504.10499). GraphRAG foundations.
- **Detecting Hallucinations in GraphRAG via Attention Patterns and Semantic Alignment** — [arXiv 2512.09148](https://arxiv.org/abs/2512.09148). Graph-linearization hallucination class.
- **Self-RAG** — [arXiv 2310.11511](https://arxiv.org/abs/2310.11511) · **CRAG** — [arXiv 2401.15884](https://arxiv.org/abs/2401.15884) · **FAIR-RAG** — [arXiv 2510.22344](https://arxiv.org/abs/2510.22344) · **FVA-RAG** — [arXiv 2512.07015](https://arxiv.org/abs/2512.07015). The self-checking / corrective retrieval lineage.
- **Faithfulness-QA: Counterfactual Entity Substitution for Context-Faithful RAG** — [arXiv 2604.25313](https://arxiv.org/abs/2604.25313). Training models to follow context over priors.
- **GraphRAG-Bench** — [arXiv 2506.02404](https://arxiv.org/abs/2506.02404). Domain-specific reasoning benchmark for graph RAG.

---

> **A note on link durability.** Some 2026 arXiv identifiers and vendor blog URLs are recent; if a link rots, search the exact title — these are stable enough to relocate. The *ideas* are what the KB is preserving.
