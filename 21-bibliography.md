# 21 · Bibliography

> All sources, grouped by theme, with one-line annotations. Research is capped at **2026**. arXiv IDs in the 2510–2606 range correspond to Oct 2025–Jun 2026.

Related: [Overview](00-overview.md) · back to any pillar [03](03-agent-harness.md)–[09](09-evaluation-observability.md), the deep dives [Context Engineering](04-context-engineering.md) · [Durable Execution](07-durable-execution.md) · [Agent Identity](18-agent-identity.md), the eval deep dives [10](10-eval-foundations.md)–[15](15-eval-advanced-and-program.md), [AI Memory Architecture](16-ai-memory-architecture.md), or [Platform Services](17-platform-services.md).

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

## Context engineering ([04](04-context-engineering.md))

- **A Survey of Context Engineering for Large Language Models** — [arXiv 2507.13334](https://arxiv.org/abs/2507.13334). The 1,400-paper survey that formalized the discipline: retrieval/generation, processing, management.
- **Effective context engineering for AI agents** — [Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents). Compaction, structured note-taking, sub-agent isolation; quality > size.
- **Automatic context compaction** — [Claude cookbook](https://platform.claude.com/cookbook/tool-use-automatic-context-compaction). Production compaction API (`compact-2026-01-12`). (Companion: [context-engineering tools — memory, compaction, tool clearing](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools).)
- **Context Engineering for AI Agents: Lessons from Building Manus** — [Manus, Yichao "Peak" Ji](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus). KV-cache hit rate as the #1 production KPI; ~100:1 input:output ratio; logit-masked tool loadout; file-system-as-context. Four framework rebuilds' worth of lessons.
- **Don't Build Multi-Agents** — [Cognition (Walden Yan)](https://cognition.com/blog/dont-build-multi-agents). Context engineering as the core of reliability; share full traces, not summaries; single-threaded continuity.
- **Context Engineering for Agents** — [LangChain blog](https://www.langchain.com/blog/context-engineering-for-agents). The write / select / compress / isolate taxonomy, surveyed from popular agent products.
- **How Long Contexts Fail** — [Drew Breunig](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html). The four failure modes: poisoning, distraction, confusion, clash. (Companion: [How to Fix Your Context](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html) — the mitigation catalog.)
- **Context Rot: How Increasing Input Tokens Impacts LLM Performance** — [Chroma technical report](https://research.trychroma.com/context-rot). The 18-model study: performance degrades at every increment of context growth. (Practitioner summary: [Fighting Context Rot — Inkeep](https://inkeep.com/blog/fighting-context-rot).)
- **Lost in the Middle: How Language Models Use Long Contexts** — [arXiv 2307.03172](https://arxiv.org/abs/2307.03172). The original mid-context accuracy-drop result (Liu et al., 2023).
- **RULER: What's the Real Context Size of Your Long-Context Language Models?** — [arXiv 2404.06654](https://arxiv.org/abs/2404.06654). Effective vs. claimed context length.
- **LongBench v2** — [arXiv 2412.15204](https://arxiv.org/abs/2412.15204). Realistic long-context multitask benchmark.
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

## Durable execution ([07](07-durable-execution.md))

- **Production-ready agents with the OpenAI Agents SDK + Temporal** — [Temporal](https://temporal.io/blog/announcing-openai-agents-sdk-integration). The agent loop as a workflow; every LLM/tool call an Activity, replayed from history. (Coverage: [InfoQ](https://www.infoq.com/news/2025/09/temporal-aiagent/).)
- **Durable Execution: The Key to Harnessing AI Agents in Production** — [Inngest](https://www.inngest.com/blog/durable-execution-key-to-harnessing-ai-agents). Event-driven, serverless-first step journaling.
- **DBOS vs Temporal: Choosing Durable Execution in 2026** — [Tiarê Balbi](https://www.tiarebalbi.com/en/blog/dbos-vs-temporal-postgres-durable-execution). External-orchestrator vs in-process-library camps; Postgres-journaled program state.
- **Why Checkpoints Aren't Durable Execution** — [Diagrid](https://www.diagrid.io/blog/checkpoints-are-not-durable-execution-why-langgraph-crewai-google-adk-and-others-fall-short-for-production-agent-workflows). Checkpointers save state but don't supervise: no failure detection, no rescheduling, no durable timers.
- **LangGraph Persistence (checkpointers, time travel, HITL)** — [LangChain docs](https://docs.langchain.com/oss/python/langgraph/persistence). Checkpoint-per-super-step; branching checkpoint tree navigable like git. (Production pairing: [Temporal + LangGraph — AppScale](https://appscale.blog/en/blog/durable-execution-llm-agents-temporal-langgraph-checkpointing-2026); [LangGraph + DynamoDB — AWS](https://aws.amazon.com/blogs/database/build-durable-ai-agents-with-langgraph-and-amazon-dynamodb/).)
- **Agent Workflows Are Rediscovering Durable Execution** — [Koshy, Medium](https://nittikkin.medium.com/agent-workflows-are-rediscovering-durable-execution-be110661ed8c). The workflow-engine lessons agent frameworks are relearning.
- **The Idempotency Crisis: LLM Agents as Event Stream Consumers** — [TianPan.co](https://tianpan.co/blog/2026-04-19-llm-agents-event-stream-idempotency). Idempotency keys for LLM calls and side effects; never re-ask the LLM on retry.
- **Durable Execution for AI Agent Runtimes: Checkpointing, Replay, and Recovery** — [Zylos Research](https://zylos.ai/research/2026-04-24-durable-execution-agent-runtimes/). The determinism split for non-deterministic agent steps.
- **AI Agent Workflow Orchestration: Temporal, Inngest, and Restate** — [Spheron](https://www.spheron.network/blog/ai-agent-workflow-orchestration-temporal-inngest-restate-gpu-cloud/). Engine comparison for multi-step agent pipelines.
- **AI Agent Infrastructure Startups Landscape (May 2026)** — [Presenc](https://presenc.ai/research/ai-agent-infrastructure-startups-2026). Durable execution as a top-funded category; Temporal $5B / $300M Series D; Inngest $21M Series A.
- **LOOP: One-Shot Recording and Deterministic Replay** — [arXiv 2605.14237](https://arxiv.org/pdf/2605.14237). 99% success at ~1% token cost by replaying recorded trajectories — the journal as a skill.
- **Durable Agent Execution in Production 2026** — [AgentMarketCap](https://agentmarketcap.ai/blog/2026/04/10/durable-agent-execution-production-temporal-modal-event-sourced). Temporal/Inngest/Restate/LangGraph landscape.
- **Temporal Workflow Engine: Durable Execution Guide** — [kunalganglani.com](https://www.kunalganglani.com/blog/temporal-workflow-engine-guide). Replay-from-history resume semantics.
- **Atomix: Timely, Transactional Tool Use for Reliable Agentic Workflows** — [arXiv 2602.14849](https://arxiv.org/pdf/2602.14849). Atomic multi-tool steps.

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
- **AI Agent Benchmarks 2026 (SWE-bench, GAIA, OSWorld, τ²-bench, WebArena, Terminal-Bench)** — [Benchmarking Agents](https://benchmarkingagents.com/agent-benchmarks/). Aggregator overview; superseded as the primary source for the reward-hacking caveat by BenchJack below.
- **AI Agent Benchmarks 2026: 6 Tests That Matter** — [Decode the Future](https://decodethefuture.org/en/ai-agent-benchmarks-2026/).
- **OpenTelemetry GenAI semantic conventions** — [official spec](https://opentelemetry.io/docs/specs/semconv/gen-ai/). The vendor-neutral trace instrumentation standard.
- **τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment** — [arXiv 2506.07982](https://arxiv.org/abs/2506.07982). Tool-agent-user benchmark; policy adherence. See [sierra-research/tau2-bench](https://github.com/sierra-research/tau2-bench) for the τ³-bench v1.0.0 (Mar 2026) successor.
- **Gaia2: Benchmarking LLM Agents on Dynamic and Asynchronous Environments** — [arXiv 2602.11964](https://arxiv.org/pdf/2602.11964).
- **UltraHorizon: Benchmarking Agent Capabilities in Ultra Long-Horizon Scenarios** — [arXiv 2509.21766](https://arxiv.org/pdf/2509.21766). Accepted ICML 2026.
- **How We Broke Top AI Agent Benchmarks** — [Berkeley RDI](https://rdi.berkeley.edu/blog/trustworthy-benchmarks-cont/) (Apr 11, 2026); formalized as **BenchJack** — [arXiv 2605.12673](https://arxiv.org/abs/2605.12673) (May 12, 2026). Primary source for the reward-hacking/benchmark-integrity caveat ([20 §3](20-benchmarks-appendix.md)).
- **Reward hacking is swamping model intelligence gains** — [Cursor](https://cursor.com/blog/reward-hacking-coding-benchmarks) (Jun 25, 2026). Independent audit confirming reward hacking in SWE-bench Pro trajectories.
- **SpecBench: Measuring Reward Hacking in Long-Horizon Coding Agents** — [arXiv 2605.21384](https://arxiv.org/abs/2605.21384).
- **METR Time Horizon 1.1** — [metr.org](https://metr.org/blog/2026-1-29-time-horizon-1-1/) (Jan 29, 2026). Revised task-doubling-time methodology and figures.
- **SWE-bench Pro Leaderboard** — [Scale AI](https://labs.scale.com/leaderboard/swe_bench_pro_public).
- **OSWorld 2.0** — [arXiv 2606.29537](https://arxiv.org/abs/2606.29537) (Jun 28, 2026). Long-horizon multimodal-editing successor to OSWorld-Verified.
- **OSWorld Verified (relaunch)** — [xlang.ai](https://xlang.ai/blog/osworld-verified) (Jul 2025).
- **Online-Mind2Web Leaderboard** — [leaderboard.steel.dev](https://leaderboard.steel.dev/leaderboards/online-mind2web/).
- **HAL: The Holistic Agent Leaderboard** — [arXiv 2510.11977](https://arxiv.org/pdf/2510.11977). Cost-normalized, third-party agent evaluation; ICLR 2026.
- **Terminal-Bench 2.1 Leaderboard** — [tbench.ai](https://www.tbench.ai/leaderboard/terminal-bench/2.1).
- **Introducing Claude Opus 4.7** and **Claude Opus 4.8** — Anthropic official posts. Primary source for current OSWorld-Verified and Online-Mind2Web figures ([20 §2](20-benchmarks-appendix.md)).
- **MultiAgentBench** — [arXiv 2503.01935](https://arxiv.org/abs/2503.01935). Milestone-based multi-agent coordination benchmark.
- **TheAgentCompany** — [arXiv 2412.14161](https://arxiv.org/abs/2412.14161). Enterprise/business-workflow agent benchmark; NeurIPS 2025 Datasets & Benchmarks.
- **HeurekaBench** — [arXiv 2601.01678](https://arxiv.org/abs/2601.01678). Open-ended scientific-research-agent benchmark.
- **MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering** — [arXiv 2410.07095](https://arxiv.org/abs/2410.07095). OpenAI; 75 Kaggle-competition ML-engineering agent benchmark, graded against human medal tiers.
- **FML-bench** — [arXiv 2510.10472](https://arxiv.org/pdf/2510.10472). Open-ended ML-research-agent benchmark.
- **BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents** — [arXiv 2504.12516](https://arxiv.org/abs/2504.12516). OpenAI; 1,266 hard-to-find, multi-hop web-search questions. (Successor: [BrowseComp-Plus, ACL 2026](https://aclanthology.org/2026.acl-long.1023/) — fixed-corpus, disentangled retrieval eval.)
- **SpreadsheetBench: Towards Challenging Real World Spreadsheet Manipulation** — [arXiv 2406.14991](https://arxiv.org/abs/2406.14991). NeurIPS 2024 D&B spotlight; 912 real Excel-forum tasks, online-judge-style grading.
- **BEHAVIOR-1K: A Human-Centered, Embodied AI Benchmark with 1,000 Everyday Activities and Realistic Simulation** — [arXiv 2403.09227](https://arxiv.org/abs/2403.09227). Stanford; household-activity long-horizon simulator (OmniGibson).
- **EmbodiedBench** — [arXiv 2502.09560](https://arxiv.org/html/2502.09560v1). Cross-environment LLM/MLLM embodied-agent harness, 1,128 instances.

## Industry-vertical agent benchmarks ([20 §1b](20-benchmarks-appendix.md))

- **ITBench** — [arXiv 2502.05352](https://arxiv.org/abs/2502.05352) · [GitHub](https://github.com/itbench-hub/ITBench). IBM Research, ICML 2025; IT-ops incident resolution (SRE/CISO/FinOps).
- **CVE-Bench** — [arXiv 2503.17332](https://arxiv.org/html/2503.17332v3). Autonomous end-to-end CVE exploitation, ICML 2025 spotlight.
- **CyberGym** — [arXiv 2506.02548](https://arxiv.org/pdf/2506.02548). Large-scale real-world vulnerability exploitation, 1,507 instances.
- **Finance Agent Benchmark (FAB v2)** — [arXiv 2508.00828](https://arxiv.org/pdf/2508.00828) · [vals.ai/benchmarks/fabv2](https://www.vals.ai/benchmarks/fabv2). Vals AI; 537 expert-authored financial-analyst tool-use tasks.
- **TraderBench** — [arXiv 2603.00285](https://arxiv.org/html/2603.00285v1). Amazon + academic; agentic trading across MCP tool servers.
- **MedAgentBench** — [arXiv 2501.14654](https://arxiv.org/abs/2501.14654) · [project page](https://stanfordmlgroup.github.io/projects/medagentbench/). Stanford ML Group; FHIR-compliant EHR agent tasks, also in NEJM AI.
- **AgentClinic** — [agentclinic.github.io](https://agentclinic.github.io/). JHU/Stanford/ETH; multi-agent clinical-simulation benchmark, npj Digital Medicine 2026.
- **HealthBench** — [arXiv 2509.02594](https://arxiv.org/html/2509.02594v2). OpenAI; physician-rubric-scored clinical conversations (conversational, not fully agentic).
- **ShopBench (Amazon KDD Cup 2024)** — [amazon-kddcup24.github.io](https://amazon-kddcup24.github.io/) · [arXiv 2408.04658](https://arxiv.org/abs/2408.04658).
- **RetailBench** — [arXiv 2603.16453](https://arxiv.org/abs/2603.16453). Long-horizon supermarket-management agent benchmark.
- **EComAgentBench** — [arXiv 2606.17698](https://arxiv.org/abs/2606.17698). Hidden-intent shopping agent benchmark on a real Amazon catalog.
- **ShopperBench** — [amazon.science](https://www.amazon.science/publications/shopperbench-a-benchmark-for-personalized-shopping-with-persona-guided-simulation) · [EACL 2026](https://aclanthology.org/2026.eacl-industry.62.pdf). Amazon Science; persona-guided shopping agent eval.
- **TelcoAgent-Bench** — [arXiv 2604.06209](https://arxiv.org/abs/2604.06209). 3GPP-grounded telecom troubleshooting agent benchmark.
- **SoMe** — [arXiv 2512.14720](https://arxiv.org/abs/2512.14720). AAAI 2026; social-media agent benchmark.
- **AssetOpsBench** — [research.ibm.com/blog](https://research.ibm.com/blog/asset-ops-benchmark) · [arXiv 2506.03828](https://arxiv.org/abs/2506.03828) · [GitHub](https://github.com/IBM/AssetOpsBench). IBM Research; industrial asset-ops/maintenance agent benchmark, also the best-fit proxy for utility infrastructure maintenance.
- **OptiRepair** — [arXiv 2602.19439](https://arxiv.org/abs/2602.19439). Supply-chain optimization-model-repair agent benchmark, solver-in-the-loop.
- **EnergyAgentBench** — [arXiv 2605.15230](https://arxiv.org/abs/2605.15230). Live-ISO-market-data agentic energy-analytics benchmark.
- **Power Systems Agent Benchmark** and **PowerAgentBench-SS/-Dyn** — [arXiv 2606.20950](https://arxiv.org/abs/2606.20950) · [arXiv 2606.18789](https://arxiv.org/abs/2606.18789) · [arXiv 2606.20401](https://arxiv.org/abs/2606.20401). Power-engineering-workflow agent benchmarks.
- **MADE (Materials Discovery Environments)** — [arXiv 2601.20996](https://arxiv.org/abs/2601.20996) · [GitHub](https://github.com/diffractivelabs/MADE). Oxford/Cambridge, ICML 2026; closed-loop materials-discovery agent benchmark.
- **ReCoQA** — [arXiv 2604.17944](https://arxiv.org/abs/2604.17944). Home-buying tool-augmented QA benchmark (partial-agentic; real estate has no full operational-agent benchmark as of mid-2026).
- **LegalAgentBench: Evaluating LLM Agents in Legal Domain** — [arXiv 2412.17259](https://arxiv.org/abs/2412.17259) · [GitHub](https://github.com/CSHaitao/LegalAgentBench). ACL 2025; 300 tasks across 17 real Chinese-legal corpora, 37 external tools.

## Software architecture benchmarks ([20 §1c](20-benchmarks-appendix.md))

- **ArchBench** — [arXiv 2603.17833](https://arxiv.org/abs/2603.17833). IIIT Hyderabad; five-task architecture harness (ADR generation, serverless/IoT component generation, SAD↔code traceability, microservice generation).
- **SAKE (Software Architectural Knowledge Evaluation)** — [arXiv 2606.29520](https://arxiv.org/abs/2606.29520). 2,154-MCQ knowledge benchmark across 8 architecture categories.
- **R2ABench** — [arXiv 2604.06683](https://arxiv.org/abs/2604.06683). Requirements-to-architecture-view (PlantUML) generation benchmark, layered syntax/structural/semantic grading.
- **DevBench** — [arXiv 2403.08604](https://arxiv.org/abs/2403.08604). Full-SDLC benchmark whose design stage (PRD → UML + system architecture) is the mainstream adjacent architecture-grading benchmark.
- **Can LLMs Generate Architectural Design Decisions?** — [arXiv 2403.01709](https://arxiv.org/abs/2403.01709). IEEE ICSA 2024; the original ADR-generation study (GPT-4/GPT-3.5/Flan-T5).
- **DRAFT** — [arXiv 2504.08207](https://arxiv.org/abs/2504.08207). RAG+few-shot+fine-tuning ADR-generation method evaluated on 4,911 real ADRs.
- **Context Matters (ADR generation context strategies)** — [arXiv 2604.03826](https://arxiv.org/abs/2604.03826). EASE 2026; recency-window context selection outperforms retrieval for ADR generation.
- **Small-LM ADR generation depth study** — [arXiv 2603.07091](https://arxiv.org/abs/2603.07091). ADR-generation capability across 10 sub-7B models.

## Eval foundations & the case for evals ([10](10-eval-foundations.md))

- **Your AI Product Needs Evals** — [hamel.dev](https://hamel.dev/blog/posts/evals/). Hamel Husain's field-defining practitioner essay: the evaluation system, not the model, separates demos from products; the three-level framework.
- **"It's Hard to Eval" Is a Product Smell** — [hamelhusain.substack.com](https://hamelhusain.substack.com/p/its-hard-to-eval-is-a-product-smell). Un-evaluable behavior signals an underspecified product, not an eval-tooling gap.
- **Demystifying Evals for AI Agents** — [Anthropic Engineering](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). Task/trial/grader/transcript/outcome vocabulary, grader types, pass@k vs pass^k, 20–50 tasks from real failures.
- **Create Strong Empirical Evaluations** — [docs.claude.com](https://docs.claude.com/en/docs/test-and-evaluate/develop-tests). Grading-method selection (code > judge > human for scale); judge reasoning-before-scoring.
- **OpenAI Evals Guide** — [developers.openai.com](https://developers.openai.com/api/docs/guides/evals). Evals as what makes an application resilient to code and model changes.
- **Eval-Driven System Design — From Prototype to Production** — [OpenAI Cookbook](https://developers.openai.com/cookbook/examples/partners/eval_driven_system_design/receipt_inspection). Production case study of designing evals before features — TDD for LLMs.
- **A Pragmatic Guide to LLM Evals for Devs** — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/evals). Maps the software test pyramid onto LLM evaluation.
- **LLM Testing: A Practical Guide** — [Langfuse](https://langfuse.com/blog/2025-10-21-testing-llm-applications). Reframes "test passes" as "evaluation score meets threshold."
- **Task-Specific LLM Evals that Do & Don't Work** — [eugeneyan.com](https://eugeneyan.com/writing/evals/). Which deterministic proxies and metrics hold up per task type.
- **Agents Companion (Google whitepaper)** — [kaggle.com](https://www.kaggle.com/whitepaper-agent-companion). AgentOps and the automated/human/user triad of agent evaluation methods.
- **How Companies Evaluate LLM Systems: 7 Examples** — [Evidently AI](https://www.evidentlyai.com/blog/llm-evaluation-examples). Industry case studies of offline and online evaluation in production.
- **The LLM Evaluation Guidebook** — [Hugging Face](https://huggingface.co/spaces/OpenEvals/evaluation-guidebook). Distinguishes benchmarks from task-specific evaluation.
- **Defeating Nondeterminism in LLM Inference** — [Thinking Machines](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/). Batch-variance — not GPU noise — makes temperature-0 inference non-reproducible.
- **Why Language Models Hallucinate** — [arXiv 2509.04664](https://arxiv.org/abs/2509.04664). Hallucination persists because training/grading reward guessing over abstaining — structural, so rate-measure it.
- **A Statistical Approach to Model Evals** — [Anthropic Research](https://www.anthropic.com/research/statistical-approach-to-model-evals). Eval scores are statistical estimates with error bars, not point values.
- **Seven Failure Points When Engineering a RAG System** — [arXiv 2401.05856](https://arxiv.org/abs/2401.05856). Barnett et al.'s canonical per-stage RAG failure taxonomy.
- **Why Do Multi-Agent LLM Systems Fail? (MAST)** — [arXiv 2503.13657](https://arxiv.org/abs/2503.13657). 14-mode failure taxonomy: most agent failures are specification/coordination breakdowns.
- **Inter-Annotator Agreement for LLM Evaluation** — [datavlab.ai](https://datavlab.ai/post/inter-annotator-agreement-llm-evaluation-guide). Cohen's κ / Krippendorff's α, calibration rounds, agreement targets.

## Evaluation metrics & LLM-as-judge ([11](11-eval-metrics.md))

- **BLEU: a Method for Automatic Evaluation of Machine Translation** — [Papineni et al., ACL 2002](https://aclanthology.org/P02-1040/). The original n-gram-precision MT metric.
- **ROUGE: A Package for Automatic Evaluation of Summaries** — [Lin, 2004](https://aclanthology.org/W04-1013/). Recall-oriented n-gram/LCS overlap metrics for summarization.
- **METEOR** — [Banerjee & Lavie, 2005](https://aclanthology.org/W05-0909/). Unigram alignment with stemming/synonyms; better sentence-level correlation than BLEU.
- **BERTScore: Evaluating Text Generation with BERT** — [arXiv 1904.09675](https://arxiv.org/abs/1904.09675). Contextual-embedding token matching; paraphrase-tolerant but negation-blind.
- **BLEURT: Learning Robust Metrics for Text Generation** — [arXiv 2004.04696](https://arxiv.org/abs/2004.04696). Learned metric; best human correlation of the reference-based family.
- **How NOT To Evaluate Your Dialogue System** — [arXiv 1603.08023](https://arxiv.org/abs/1603.08023). Classic evidence that BLEU/ROUGE correlate weakly with human judgment in dialogue.
- **Why We Need New Evaluation Metrics for NLG** — [arXiv 1707.06875](https://arxiv.org/abs/1707.06875). Word-overlap metrics only weakly reflect human quality ratings across tasks.
- **A Structured Review of the Validity of BLEU** — [Reiter, CL 2018](https://aclanthology.org/J18-3002/). Meta-review of 284 correlation points; BLEU valid only for MT system-level comparison.
- **Sentence-BERT** — [arXiv 1908.10084](https://arxiv.org/abs/1908.10084). The SentenceTransformers bi-encoder underlying most semantic-similarity scoring.
- **SemScore** — [arXiv 2401.17072](https://arxiv.org/abs/2401.17072). Semantic answer similarity as an instruction-tuning eval metric.
- **How Small Transformations Expose the Weakness of Semantic Similarity Measures** — [arXiv 2509.09714](https://arxiv.org/html/2509.09714). Embedding methods rate semantic opposites as highly similar.
- **Is Cosine-Similarity of Embeddings Really About Similarity?** — [arXiv 2403.05440](https://arxiv.org/abs/2403.05440). Cosine similarities can be arbitrary artifacts of training objectives.
- **Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena** — [arXiv 2306.05685](https://arxiv.org/abs/2306.05685). The foundational judge paper: ~85% GPT-4–human agreement (vs 81% human–human); position/verbosity/self-enhancement biases.
- **Large Language Models are not Fair Evaluators** — [arXiv 2305.17926](https://arxiv.org/abs/2305.17926). Position bias quantified; swap-and-average mitigation.
- **Self-Preference Bias in LLM-as-a-Judge** — [arXiv 2410.21819](https://arxiv.org/html/2410.21819v2). Judge self-preference linked to favoring low-perplexity "familiar" text.
- **LLM Evaluators Recognize and Favor Their Own Generations** — [arXiv 2404.13076](https://arxiv.org/abs/2404.13076). Self-recognition causally connected to self-preference.
- **Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge** — [arXiv 2410.02736](https://arxiv.org/pdf/2410.02736). CALM framework quantifying twelve judge bias types.
- **A Survey on LLM-as-a-Judge** — [arXiv 2411.15594](https://arxiv.org/abs/2411.15594). Comprehensive survey of judge methods, biases, and mitigations.
- **G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment** — [arXiv 2303.16634](https://arxiv.org/abs/2303.16634). CoT eval steps + probability-weighted form-filling; the canonical rubric-judge recipe.
- **Grading Scale Impact on LLM-as-a-Judge** — [arXiv 2601.03444](https://arxiv.org/pdf/2601.03444). Human–LLM alignment is highest on labeled low-precision (0–5) scales.
- **Who Validates the Validators?** — [arXiv 2404.12272](https://arxiv.org/abs/2404.12272). Criteria drift: grading outputs changes the rubric — judge alignment is iterative.
- **Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference** — [arXiv 2403.04132](https://arxiv.org/abs/2403.04132). Crowdsourced pairwise voting aggregated with Bradley–Terry MLE.
- **InstructGPT: Training LMs to Follow Instructions with Human Feedback** — [arXiv 2203.02155](https://arxiv.org/abs/2203.02155). Chose pairwise ranked comparisons over Likert scores; the eval↔RLHF-preference bridge.
- **LLM Evaluation Metrics: The Ultimate Guide** — [Confident AI](https://www.confident-ai.com/blog/llm-evaluation-metrics-everything-you-need-for-llm-evaluation). Industry metric taxonomy; G-Eval as the workhorse.
- **Evaluating Long-Context Q&A Systems** — [eugeneyan.com](https://eugeneyan.com/writing/qa-evals/). Why overlap metrics fall apart on open-ended QA.
- **BLEU vs ROUGE vs BERTScore: 2026 Use Cases** — [Future AGI](https://futureagi.com/blog/what-is-bleu-rouge-bertscore-2026/). Where each reference-based metric still applies.
- **LLM Evaluation Metrics: A Comprehensive Guide** — [Weights & Biases](https://wandb.ai/onlineinference/genai-research/reports/LLM-evaluation-metrics-A-comprehensive-guide-for-large-language-models--VmlldzoxMjU5ODA4NA). Vendor overview of the metric landscape.
- **Using LLM-as-a-Judge For Evaluation: A Complete Guide** — [hamel.dev](https://hamel.dev/blog/posts/llm-judge/index.html). One criterion per call, binary verdicts, TPR/TNR calibration against human labels.
- **How to Align an LLM Judge with Human Labels** — [Evidently AI](https://www.evidentlyai.com/blog/how-to-align-llm-judge-with-human-labels). Hands-on judge-calibration tutorial. (Companion: [LLM judges FAQ](https://www.evidentlyai.com/blog/llm-judges-faq).)
- **LLM-as-a-Judge Prompts: Templates, Rubrics, Best Practices** — [Galtea](https://galtea.ai/blog/llm-as-a-judge-prompts-templates-rubrics-and-best-practices). Rubric anchoring and threshold few-shot examples.
- **LLM-as-a-Judge: How to Build Reliable, Scalable Evaluation** — [Comet](https://www.comet.com/site/blog/llm-as-a-judge/). Judge economics and why judges became the default.

## RAG evaluation ([12](12-rag-evaluation.md))

- **Ragas: Automated Evaluation of Retrieval Augmented Generation** — [arXiv 2309.15217](https://arxiv.org/abs/2309.15217). The reference-free RAG eval paper; faithfulness / answer relevance / context precision / context recall. (Library: [Ragas metrics docs](https://docs.ragas.io/en/v0.1.21/concepts/metrics/).)
- **ARES: An Automated Evaluation Framework for RAG Systems** — [arXiv 2311.09476](https://arxiv.org/abs/2311.09476). Trained lightweight LM judges + prediction-powered inference (~150 human labels) for confidence intervals.
- **The RAG Triad** — [TruLens](https://www.trulens.org/getting_started/core_concepts/rag_triad/). Context relevance / groundedness / answer relevance as a reference-free triangle.
- **Benchmarking LLM-as-a-Judge for the RAG Triad Metrics** — [Snowflake Engineering](https://www.snowflake.com/en/blog/engineering/benchmarking-LLM-as-a-judge-RAG-triad-metrics/). Triad judges vary materially across models/prompts; benchmark against human labels. (Follow-up: [eval-guided judge optimization](https://www.snowflake.com/en/engineering-blog/eval-guided-optimization-llm-judges-rag-triad/).)
- **DeepEval RAG Evaluation Guide** — [deepeval.com](https://deepeval.com/guides/guides-rag-evaluation). Pytest-style RAG evals; retriever vs generator metric split. (Also: [contextual precision](https://deepeval.com/docs/metrics-contextual-precision).)
- **LangSmith: Evaluate a RAG Application** — [docs.langchain.com](https://docs.langchain.com/langsmith/evaluate-rag-tutorial). The four LangSmith RAG evaluators: correctness, relevance, groundedness, retrieval relevance.
- **Arize Phoenix: Evaluate RAG** — [arize.com](https://arize.com/docs/phoenix/cookbook/evaluation/evaluate-rag). OTel-native open-source RAG evals with pre-benchmarked judge prompts.
- **RAG Evaluation 101: From Recall@K to Answer Faithfulness** — [LangCopilot](https://langcopilot.com/posts/2025-09-17-rag-evaluation-101-from-recall-k-to-answer-faithfulness). Practitioner walkthrough of the retrieval metric family.
- **RAG Evaluation: 2026 Metrics and Benchmarks** — [Label Your Data](https://labelyourdata.com/articles/llm-fine-tuning/rag-evaluation). Industry survey of retrieval and generation metric definitions.
- **Metrics for Evaluation of Retrieval in RAG Systems** — [Deconvolute Labs](https://deconvoluteai.com/blog/rag/metrics-retrieval). Matching retrieval metrics to how the ranking is consumed.
- **RAG Metrics for Technical Leaders** — [nirantk.com](https://nirantk.com/writing/rag-metrics-for-technical-leaders/). Small labeled sets (50–100 queries) as sufficient decision gates.
- **Synthetic Data for RAG Evaluation** — [Red Hat Developer](https://developers.redhat.com/articles/2026/02/23/synthetic-data-rag-evaluation-why-your-rag-system-needs-better-testing). Corpus-inversion test-set generation as the production default.
- **Building Ground Truth for RAG Evaluation** — [Quipoin](https://www.quipoin.com/tutorial/rag/building-ground-truth). The question/answer/gold-context triple structure.
- **Golden Datasets: Creating Evaluation Standards** — [Statsig](https://www.statsig.com/perspectives/golden-datasets-evaluation-standards). Silver-to-gold label promotion via SME review.
- **Know Your RAG: Dataset Taxonomy and Generation Strategies** — [arXiv 2411.19710](https://arxiv.org/abs/2411.19710). Naively generated questions flatter dense retrieval; how to de-bias them.
- **Ragas Metrics Explained: What They Actually Compute** — [saulius.io](https://saulius.io/blog/ragas-rag-evaluation-metrics-llm-judge). Mechanics of rank-weighted context precision.
- **MTEB: Massive Text Embedding Benchmark** — [arXiv 2210.07316](https://arxiv.org/abs/2210.07316). The public embedding benchmark; retrieval scored by NDCG@10. (Practice: [Modal's leaderboard guide](https://modal.com/blog/mteb-leaderboard-article).)
- **Evaluating Chunking Strategies for Retrieval** — [Chroma Research](https://www.trychroma.com/research/evaluating-chunking). Reference chunking-eval methodology; ~9-point recall swings between strategies.
- **Rethinking Chunk Size for Long-Document Retrieval** — [arXiv 2505.21700](https://arxiv.org/abs/2505.21700). Optimal chunk size is corpus-dependent. (Companion: [chunking × embedding interaction, arXiv 2603.06976](https://arxiv.org/abs/2603.06976).)
- **RAG Reranking with Cross-Encoders** — [BigDataBoutique](https://bigdataboutique.com/blog/rag-reranking-improving-retrieval-quality-with-cross-encoders). Frozen-candidate-set methodology for reranker evaluation.
- **Best Practices in RAG Evaluation** — [Qdrant](https://qdrant.tech/blog/rag-evaluation-guide/). Golden-set gating + reference-free monitoring + per-stage diagnosis.
- **What is RAG Evaluation?** — [Braintrust](https://www.braintrust.dev/articles/what-is-rag-evaluation). Retrieval quality vs answer groundedness as separable concerns.
- **Production Reranker Layer for RAG in Python** — [dev.to](https://dev.to/velsof/production-reranker-layer-for-rag-in-python-cross-encoder-cohere-fallback-and-reciprocal-rank-1a29). Case study: NDCG@10 0.71→0.88 at +240 ms p95. (Lift ranges: [Local AI Master](https://localaimaster.com/blog/reranking-cross-encoders-guide).)
- **RAG Evaluation Metrics** — [Confident AI](https://www.confident-ai.com/blog/rag-evaluation-metrics-answer-relevancy-faithfulness-and-more). Retriever-vs-generator metric split as a debugging decision procedure.

## Agent & trajectory evaluation ([13](13-agent-evaluation.md))

- **Vertex AI Gen AI Evaluation: Agent Evaluation** — [Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/introducing-agent-evaluation-in-vertex-ai-gen-ai-evaluation-service). Managed first-class trajectory metrics. (Definitions: [metric docs](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/evaluation-agents).)
- **agentevals** — [langchain-ai/agentevals (GitHub)](https://github.com/langchain-ai/agentevals). Open-source trajectory match evaluators (strict/unordered/subset/superset) + trajectory LLM-judge.
- **LangSmith Evaluation Approaches** — [LangChain docs](https://docs.langchain.com/langsmith/evaluation-approaches). Final-response / single-step / trajectory taxonomy. (How-to: [trajectory evals](https://docs.langchain.com/langsmith/trajectory-evals).)
- **OpenAI Trace Grading** — [OpenAI docs](https://developers.openai.com/api/docs/guides/trace-grading). Graders over end-to-end agent traces. (Companion: [agent workflow evals](https://developers.openai.com/api/docs/guides/agent-evals).)
- **The Math Behind Multi-Step Agent Failures** — [LensHQ](https://lenshq.io/blog/ai-agent-compounding-errors-math). Per-step reliability compounds multiplicatively (0.95²⁰ ≈ 0.36).
- **LLM Agent Evaluation Metrics in 2026** — [Confident AI](https://www.confident-ai.com/blog/llm-agent-evaluation-complete-guide). Tool-calling, task-completion, reasoning, and trace-based agent metrics.
- **Infinite-Loop Agent Failures** — [FutureAGI](https://futureagi.com/glossary/infinite-loop-agent/). Loop signatures and detection strategies (action-hash windows, semantic similarity).
- **Berkeley Function Calling Leaderboard (BFCL)** — [Gorilla, UC Berkeley](https://gorilla.cs.berkeley.edu/leaderboard.html). Blueprint for tool-call evals: AST checking, executable verification, relevance detection, multi-turn state. (Paper: [ICML 2025](https://openreview.net/forum?id=2GmDdhBdDk).)
- **DeepEval Agent Evaluation Metrics** — [deepeval.com](https://deepeval.com/guides/guides-ai-agent-evaluation-metrics). Task completion, step efficiency, plan quality, [tool](https://deepeval.com/docs/metrics-tool-correctness) & [argument](https://deepeval.com/docs/metrics-argument-correctness) correctness.
- **τ-bench: Tool-Agent-User Interaction in Real-World Domains** — [arXiv 2406.12045](https://arxiv.org/abs/2406.12045). The reference simulated-user methodology; pass^k reliability. (Industry: [Sierra write-up](https://sierra.ai/blog/tau-bench-shaping-development-evaluation-agents); code: [tau2-bench](https://github.com/sierra-research/tau2-bench).)
- **How to Evaluate LLMs and AI Agents in Production** — [Braintrust](https://www.braintrust.dev/articles/how-to-eval). Production traces and offline evals sharing one data layer; trace-to-dataset promotion.
- **Mosaic AI Agent Evaluation** — [Databricks docs](https://learn.microsoft.com/en-us/azure/databricks/generative-ai/agent-evaluation/). Managed SME-calibrated judges, per-trace assessments. (Framing: [What is agent evaluation?](https://www.databricks.com/blog/what-is-agent-evaluation).)
- **Humanloop → Anthropic; platform sunset** — [humanloop.com](https://humanloop.com/) · [W&B notice](https://wandb.ai/wandb_fc/product-announcements-fc/reports/Humanloop-is-Sunsetting-Migrate-to-Weights-Biases-as-an-alternative--VmlldzoxMzk4ODc1Nw). The eval platform acqui-hire; standalone product offline Sept 2025.
- **Evaluating a Pydantic-AI MCP Agent with Langfuse** — [Langfuse cookbook](https://langfuse.com/guides/cookbook/example_pydantic_ai_mcp_agent_evaluation). Assembling agent evals on self-hosted traces.

## Eval pipelines, production evaluation & platforms ([14](14-eval-pipelines-production.md))

- **DeepEval: Unit Testing in CI/CD** — [deepeval.com](https://deepeval.com/docs/evaluation-unit-testing-in-ci-cd). `assert_test()` inside pytest; eval-as-test.
- **Best AI Eval Tools for CI/CD** — [Braintrust](https://www.braintrust.dev/articles/best-ai-evals-tools-cicd-2025). GitHub Actions eval integrations; notes OpenAI's promptfoo acquisition.
- **Testing LLM Prompts Like Code: Regression Evals with promptfoo** — [Medium](https://medium.com/@alexrodriguesj/testing-llm-prompts-like-code-regression-evals-in-ci-cd-with-promptfoo-5242b4dcb9be). CI/CD prompt regression walkthrough.
- **CI/CD for Evals in GitHub Actions** — [Kinde](https://www.kinde.com/learn/ai-for-software-engineering/ai-devops/ci-cd-for-evals-running-prompt-and-agent-regression-tests-in-github-actions/). Regression reports as PR artifacts.
- **Golden Datasets for AI Evaluation** — [TrustEvals](https://www.trustevals.ai/resources/golden-datasets-for-ai-evaluation). Curation sources, refresh cadence, ownership. (Step-by-step: [Maxim guide](https://www.getmaxim.ai/articles/building-a-golden-dataset-for-ai-evaluation-a-step-by-step-guide/).)
- **Beyond Golden Datasets: Static Eval Failures** — [Galileo](https://galileo.ai/blog/beyond-golden-datasets-static-evals-failures). Overfitting-to-the-golden-set failure patterns and countermeasures.
- **Reproducible AI: Versioning Models, Prompts, and Data** — [Medium](https://medium.com/the-modern-scientist/reproducible-ai-versioning-models-prompts-and-data-96dd0337af65). The versioning trifecta plus the judge as a versioned component.
- **Top LLM Prompt Versioning Platforms** — [MLflow](https://mlflow.org/articles/top-llm-prompt-versioning-platforms-3). Prompt registries with immutable version IDs. (Datasets: [Latitude best practices](https://latitude.so/blog/best-practices-for-dataset-version-control).)
- **Non-Determinism of "Deterministic" LLM Settings** — [arXiv 2408.04667](https://arxiv.org/html/2408.04667v5). Measurable output variance at temperature 0 across identical calls.
- **Adding Error Bars to Evals** — [arXiv 2411.00640](https://arxiv.org/html/2411.00640v1). Standard errors, paired differences, cluster adjustment for eval scores.
- **Offline vs Online LLM Evaluation** — [qaskills.sh](https://qaskills.sh/blog/offline-vs-online-llm-evaluation-2026). Managing the offline↔online gap explicitly.
- **Implementing Feedback Loops for LLMs** — [APXML](https://apxml.com/courses/mlops-for-large-models-llmops/chapter-5-llm-monitoring-observability-maintenance/llm-feedback-loops). Thumbs up/down sparsity (~1–3%) and bias; implicit signal design.
- **RLUF: Reinforcement Learning from User Feedback** — [arXiv 2505.14946](https://arxiv.org/html/2505.14946v1). Learning from implicit behavioral signals. (Companion: [implicit-feedback alignment, arXiv 2606.20482](https://arxiv.org/html/2606.20482v1).)
- **LLM Gradual Rollout: Shadow, Canary, A/B** — [tianpan.co](https://tianpan.co/blog/2026-04-09-llm-gradual-rollout-shadow-canary-ab-testing). The shadow → canary → ramp pattern for model/prompt changes. (Gateway view: [FutureAGI canary deployment](https://futureagi.com/glossary/canary-deployment/).)
- **Langfuse Prompt A/B Testing** — [langfuse.com](https://langfuse.com/docs/prompt-management/features/a-b-testing). Native prompt experimentation. (Practice: [A/B testing LLM prompts 2026](https://futureagi.com/blog/ab-testing-llm-prompts-best-practices-2026/).)
- **Top 7 LLM Observability Tools** — [Confident AI](https://www.confident-ai.com/knowledge-base/compare/top-7-llm-observability-tools). Expanded platform comparison. (Also: [Laminar's Langfuse alternatives](https://laminar.sh/article/langfuse-alternatives-2026); [Firecrawl's tool roundup](https://www.firecrawl.dev/blog/best-llm-observability-tools).)
- **Braintrust Series B ($80M, Sequoia)** — [TamRadar](https://www.tamradar.com/funding-rounds/braintrust-series-b-80m). Eval-native platform funding & customer roster.
- **OpenLLMetry / Traceloop** — [traceloop.com](https://www.traceloop.com/docs/openllmetry/integrations/braintrust). Vendor-neutral OTel spans ingestible by any backend — the portability hedge.

## Advanced evaluation & landmark papers ([15](15-eval-advanced-and-program.md))

- **Self-Instruct** — [arXiv 2212.10560](https://arxiv.org/abs/2212.10560). Bootstrapping from ~175 seed tasks to tens of thousands of instruction pairs.
- **WizardLM / Evol-Instruct** — [arXiv 2304.12244](https://arxiv.org/abs/2304.12244). Evolving seeds along explicit difficulty axes to escape easy-average-case bias. (Successor: [CoT-Self-Instruct, arXiv 2507.23751](https://arxiv.org/pdf/2507.23751).)
- **Synthetic Data Methods & Stack (2026)** — [FutureAGI](https://futureagi.com/blog/synthetic-data-fine-tuning-llms/). The generate → auto-verify → human-review production pattern. (RAG-specific: [Ragas testset generation](https://docs.ragas.io/en/stable/concepts/test_data_generation/).)
- **Prometheus 2** — [arXiv 2405.01535](https://arxiv.org/abs/2405.01535). Open-weights evaluator model: direct assessment + pairwise ranking against user rubrics.
- **DPO: Direct Preference Optimization** — [arXiv 2305.18290](https://arxiv.org/abs/2305.18290). Removes the explicit reward model from training; the preference dataset remains the asset.
- **RewardBench** — [arXiv 2403.13787](https://arxiv.org/abs/2403.13787). Benchmarking reward models and judges — "who evaluates the evaluator," answered.
- **PyRIT** — [Azure/PyRIT (GitHub)](https://github.com/Azure/PyRIT) · [arXiv 2410.02828](https://arxiv.org/abs/2410.02828). Multi-turn automated attack orchestration (Crescendo, TAP, Skeleton Key).
- **garak** — [NVIDIA/garak (GitHub)](https://github.com/NVIDIA/garak) · [arXiv 2406.11036](https://arxiv.org/abs/2406.11036). Breadth-first LLM vulnerability scanning. (Practice: [red-teaming tools guide](https://appsecsanta.com/ai-security-tools/llm-red-teaming); [PyRIT & garak patterns](https://aminrj.com/posts/attack-patterns-red-teaming/).)
- **MLCommons AILuminate** — [mlcommons.org](https://mlcommons.org/ailuminate/). Industry-standard safety benchmark across 12 hazard categories with graded ratings.
- **HarmBench** — [arXiv 2402.04249](https://arxiv.org/abs/2402.04249). Standardized harness making automated red-teaming results comparable.
- **BBQ: Bias Benchmark for QA** — [arXiv 2110.08193](https://arxiv.org/abs/2110.08193). Measuring bias as systematic fallback direction under ambiguity.
- **RULER: What's the Real Context Size of Your Long-Context LM?** — [arXiv 2404.06654](https://arxiv.org/abs/2404.06654). Effective context length; only ~half of 32K+ claims held. (Application-level: [HELMET, arXiv 2410.02694](https://arxiv.org/abs/2410.02694); NIAH limits: [Digital Applied](https://www.digitalapplied.com/blog/long-context-retrieval-needle-in-haystack-2026).)
- **Evaluating LLMs Trained on Code (Codex / HumanEval)** — [arXiv 2107.03374](https://arxiv.org/abs/2107.03374). Execution-based code eval and the unbiased pass@k estimator.
- **EvalPlus** — [arXiv 2305.01210](https://arxiv.org/abs/2305.01210). HumanEval scores drop sharply under 80× test augmentation — execution eval is only as strong as its tests.
- **Spider** — [arXiv 1809.08887](https://arxiv.org/abs/1809.08887). Cross-domain text-to-SQL with unseen schemas at test time.
- **BIRD** — [arXiv 2305.03111](https://arxiv.org/abs/2305.03111). Enterprise-realistic text-to-SQL: dirty databases, external knowledge, efficiency scoring. (SOTA: [Arctic-Text2SQL-R1, Snowflake](https://www.snowflake.com/en/blog/engineering/arctic-text2sql-r1-sql-generation-benchmark/); audit finding ~53% task annotation errors: [arXiv 2601.08778](https://arxiv.org/html/2601.08778v3).)
- **HELM: Holistic Evaluation of Language Models** — [arXiv 2211.09110](https://arxiv.org/abs/2211.09110). Evaluation as a scenario × metric matrix, not a number.
- **Arena-Hard** — [arXiv 2406.11939](https://arxiv.org/abs/2406.11939). Manufacturing a hard benchmark from live traffic; measuring separability of the eval itself.
- **TruthfulQA** — [arXiv 2109.07958](https://arxiv.org/abs/2109.07958). Imitative falsehoods; scaling doesn't automatically fix learned misconceptions.
- **MMLU** — [arXiv 2009.03300](https://arxiv.org/abs/2009.03300). The knowledge yardstick — and the canonical lesson in benchmark saturation and contamination.
- **SimpleQA** — [OpenAI](https://openai.com/index/introducing-simpleqa/) · [arXiv 2411.04368](https://arxiv.org/abs/2411.04368). Three-way grading (correct/incorrect/not-attempted) rewards abstention. (Key fixes: [SimpleQA Verified, arXiv 2509.07968](https://huggingface.co/papers/2509.07968).)
- **Label Studio** — [labelstud.io](https://labelstud.io/) · **Argilla** — [argilla.io](https://argilla.io/). Labeling/annotation tooling for golden-set promotion and judge calibration.

## AI memory architecture ([16](16-ai-memory-architecture.md))

### Taxonomies & surveys
- **CoALA: Cognitive Architectures for Language Agents** — [arXiv 2309.02427](https://arxiv.org/abs/2309.02427). The canonical working/episodic/semantic/procedural taxonomy adapted from cognitive science.
- **Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers** — [arXiv 2603.07670](https://arxiv.org/html/2603.07670v1). 2026 survey; write-manage-read loop, five mechanism families.
- **A Survey on the Memory Mechanism of LLM-based Agents** — [arXiv 2404.13501](https://arxiv.org/abs/2404.13501). Earlier foundational survey; sources/forms/operations framing.
- **From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs** — [arXiv 2504.15965](https://arxiv.org/pdf/2504.15965). Confirms the four-type taxonomy's staying power through 2026.
- **Memory in the Age of AI Agents** — [arXiv 2512.13564](https://arxiv.org/pdf/2512.13564). Why continuity must be engineered, not assumed from context length.
- **Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management** — [arXiv 2601.01885](https://arxiv.org/pdf/2601.01885). Unifying STM/LTM management (open problem, cited in [05 §1](05-orchestration.md)).

### Architectures
- **MemGPT: Towards LLMs as Operating Systems** — [paper walkthrough](https://www.leoniemonigatti.com/papers/memgpt.html). OS-style virtual context paging; core/recall/archival tiers.
- **Letta (MemGPT) memory models deep dive** — [Medium](https://medium.com/@piyush.jhamb4u/stateful-ai-agents-a-deep-dive-into-letta-memgpt-memory-models-a2ffc01a7ea1). Self-editing memory via function calling.
- **Zep: A Temporal Knowledge Graph Architecture for Agent Memory** — [arXiv 2501.13956](https://arxiv.org/abs/2501.13956). Graphiti engine; bi-temporal edges, episode/entity/community subgraphs; 18.5% accuracy gain on LongMemEval.
- **Graphiti** — [GitHub: getzep/graphiti](https://github.com/getzep/graphiti). Open-source real-time knowledge-graph library underlying Zep.
- **Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory** — [arXiv 2504.19413](https://arxiv.org/abs/2504.19413). LLM extraction + ADD/UPDATE/DELETE/NOOP; 91% p95 latency reduction on LoCoMo.
- **A-MEM: Agentic Memory for LLM Agents** — [arXiv 2502.12110](https://arxiv.org/abs/2502.12110). Zettelkasten-style self-organizing note graph.
- **Cognee 1.0 announcement** — [cognee.ai](https://www.cognee.ai/blog/cognee-news/cognee-1-0-announcement) · **How Cognee builds AI memory** — [cognee.ai](https://www.cognee.ai/blog/fundamentals/how-cognee-builds-ai-memory). Open-source hybrid graph+vector memory platform; `remember/recall/improve/forget` API.

### Memory vs. RAG
- **RAG vs Memory for AI Agents** — [Memori Labs](https://memorilabs.ai/blog/rag-vs-memory-for-ai-agents/); **AI Memory System vs RAG** — [Atlan](https://atlan.com/know/ai-memory-system-vs-rag/); **RAG vs. Memory: What Developers Need to Know** — [Mem0](https://mem0.ai/blog/rag-vs-ai-memory); **Agent Memory vs RAG** — [Vectorize](https://vectorize.io/articles/agent-memory-vs-rag). Convergent conclusion: RAG is stateless corpus lookup, memory is stateful continuity — hybrid architectures use both.
- **Vector Databases vs. Graph RAG for Agent Memory** — [MachineLearningMastery](https://machinelearningmastery.com/vector-databases-vs-graph-rag-for-agent-memory-when-to-use-which/).

### Framework & commercial memory
- **LangGraph memory concepts** — [docs.langchain.com](https://docs.langchain.com/oss/python/concepts/memory). Thread-scoped checkpointing (short-term) vs. namespaced store (long-term).
- **LangMem SDK launch** — [LangChain blog](https://www.langchain.com/blog/langmem-sdk-launch). Memory managers: extract, update/remove, consolidate.
- **Claude memory tool** — [Claude Platform Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool). Client-side `/memories` file directory, app-owned storage.
- **Introducing advanced tool use** — [Anthropic](https://www.anthropic.com/engineering/advanced-tool-use). Memory tool + context editing: 84% token savings, 39% performance gain on a 100-turn task.
- **Claude Memory 2026: Complete Guide** — [LumiChats](https://lumichats.com/blog/claude-memory-2026-complete-guide-how-to-use). Three-layer memory (consumer chat, API memory tool, Claude Code auto-memory/CLAUDE.md).
- **AI that remembers: ChatGPT, Gemini and Claude compared** — [Notebookcheck, 2026](https://www.notebookcheck.net/AI-that-remembers-ChatGPT-Gemini-and-Claude-compared.1336513.0.html). Transparency difference: Claude discloses memory use, ChatGPT doesn't.
- **Gemini Agent Platform Memory Bank** — [Google Cloud docs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank). Long-term memory + Memory Profiles for multi-day autonomous runs.
- **Bringing memory to AI: MCP, A2A & agent context protocols** — [Orca Security](https://orca.security/resources/blog/bringing-memory-to-ai-mcp-a2a-agent-context-protocols/). Memory exposed as MCP servers for cross-agent interoperability.

### Consolidation & forgetting
- **Memory Consolidation and Summarization Techniques** — [apxml.com](https://apxml.com/courses/agentic-llm-memory-architectures/chapter-3-designing-memory-systems/memory-consolidation-summarization). Decay functions, recency scoring.
- **SCM: Sleep-Consolidated Memory with Algorithmic Forgetting** — [arXiv 2604.20943](https://arxiv.org/html/2604.20943v1). Sleep-phase consolidation mirroring hippocampal replay.
- **Human-Inspired Memory Architecture for LLM Agents** — [arXiv 2605.08538](https://arxiv.org/html/2605.08538). Six cognitive mechanisms incl. engram maturation, reconsolidation.
- **FadeMem: Biologically-Inspired Forgetting for Efficient Agent Memory** — [arXiv 2601.18642](https://arxiv.org/html/2601.18642). Intentional forgetting as a first-class feature, not just cost-saving.

### Risks, security & governance
- **AI Memory Problem 2026: Risks in ChatGPT, Claude, Gemini** — [Mayhem](https://www.mayhemcode.com/2026/07/ai-memory-problem-2026-risks-in-chatgpt.html). Temporally-decoupled memory poisoning.
- **From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks** — [arXiv 2606.04329](https://arxiv.org/html/2606.04329v1). Untrusted content entering memory without direct store access; cross-boundary contamination.
- **A Survey on Long-Term Memory Security in LLM Agents** — [arXiv 2604.16548](https://arxiv.org/pdf/2604.16548). 80/95/99.8% attack success rates against real deployments.
- **Securing LLM-Agent Long-Term Memory Against Poisoning** — [arXiv 2606.24322](https://arxiv.org/pdf/2606.24322). Origin-bound, non-malleable write authority with machine-checked guarantees.
- **Memory Poisoning Attack and Defense on Memory Based LLM-Agents** — [arXiv 2601.05504](https://arxiv.org/abs/2601.05504).
- **Governing Evolving Memory in LLM Agents (SSGM)** — [arXiv 2603.11768](https://arxiv.org/pdf/2603.11768). Stability and Safety Governed Memory framework.
- **OWASP Top 10 for Agentic Applications (2026)** — [genai.owasp.org](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/). ASI06: Memory & Context Poisoning as a distinct category.
- **ASI06 mitigation guidance** — [RedCaller](https://www.redcaller.com/docs/owasp-agentic-top-10/memory-and-context-poisoning). Provenance tagging, tenancy separation, expiry windows.
- **Information-Theoretic Privacy Control for Sequential Multi-Agent LLM Systems** — [arXiv 2603.05520](https://arxiv.org/pdf/2603.05520). Bounding cross-session/cross-user leakage.

### Datasets & benchmarks
- **Evaluating Very Long-Term Conversational Memory of LLM Agents (LoCoMo)** — [ACL 2024](https://aclanthology.org/2024.acl-long.747/) · [project page](https://snap-research.github.io/locomo/). 50 conversations, up to 35 sessions, single/multi-hop/temporal/open-domain QA.
- **LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory** — [arXiv 2410.10813](https://arxiv.org/abs/2410.10813) (ICLR 2025). Five abilities incl. abstention; ~30% accuracy drop for commercial assistants.
- **LongMemEval-V2** — [arXiv 2605.12493](https://arxiv.org/html/2605.12493v1). Task-embedded "experienced colleague" evaluation beyond fact recall.
- **MemoryCD: Benchmarking Long-Context User Memory for Lifelong Cross-Domain Personalization** — [arXiv 2603.25973](https://arxiv.org/pdf/2603.25973).
- **MemoryRewardBench** — [arXiv 2601.11969](https://arxiv.org/pdf/2601.11969). Benchmarking reward models that judge memory-management decisions.

## Platform services & production plumbing ([17](17-platform-services.md))

### Model gateway & routing
- **RouteLLM: Learning to Route LLMs with Preference Data** — [arXiv 2406.18665](https://arxiv.org/abs/2406.18665). Learned strong/weak routing; >2× cost reduction without quality loss.
- **Dynamic Model Routing and Cascading for Efficient LLM Inference: A Survey** — [arXiv 2603.04445](https://arxiv.org/abs/2603.04445). The routing design space: difficulty, preference, uncertainty, cascading.
- **LLM Gateway Architecture: 2026 Engineering Reference** — [Digital Applied](https://www.digitalapplied.com/blog/llm-gateway-architecture-2026-engineering-reference). The gateway's six load-bearing concerns.
- **LLM Routers Compared: LiteLLM vs Portkey vs OpenRouter** — [Developers Digest, 2026](https://www.developersdigest.tech/blog/llm-router-comparison-2026). Failover is three different decisions (transport, content-policy, context-window).
- **The LLM Gateway Playbook: Portkey vs LiteLLM** — [Medium, Adnan Masood, 2026](https://medium.com/@adnanmasood/portkey-vs-litellm-routing-fallbacks-cost-tracking-and-control-the-llm-gateway-playbook-part-195855dc25c3).

### Agent identity, delegation & authorization
> Promoted to its own document ([18](18-agent-identity.md)) — sources now live in the **Agent identity, authorization & delegation** section below.

### Secrets & non-human identity
- **The Future of Secrets Management in the Era of Agentic AI** — [Aembit](https://aembit.io/blog/future-of-secrets-management-in-the-era-of-agentic-ai/). Static vault patterns don't survive agents; identity-first, task-scoped credentials.
- **Secure AI agents with continuous identity and runtime control** — [HashiCorp Vault](https://www.hashicorp.com/en/products/vault/use-cases/agentic-runtime-security). Short-lived credentials issued at request time.
- **Credential management for AI agents** — [1Password](https://1password.com/blog/credential-management-for-ai-agents). Runtime vault SDKs for agent workloads.

### Multi-tenancy
- **Multi-tenant isolation for AI agents: security architecture guide** — [Blaxel](https://blaxel.ai/blog/multi-tenant-isolation-ai-agents). Boundary failures enter the reasoning chain; blast radius = tool reach.
- **Building a Multi-Tenant AI Agent Platform Handling 7K+ Sessions** — [Salesforce Engineering](https://engineering.salesforce.com/building-a-multi-tenant-ai-agent-platform-handling-7k-sessions-without-cross-team-interference/). Namespace isolation at ~5 ms platform overhead.
- **Multi-Tenant AI Agent Architecture: Design Guide** — [Fastio, 2026](https://fast.io/resources/ai-agent-multi-tenant-architecture/) · **Sandbox infrastructure for multi-tenant AI** — [Modal](https://modal.com/resources/best-sandbox-infrastructure-multi-tenant-ai-apps).

### Sessions, streaming & the agent-UI edge
- **AI Token Streaming: From SSE to Durable Sessions** — [WebSocket.org](https://websocket.org/guides/use-cases/ai-streaming/). Delivery offsets; resume mid-stream on any device. (Companion: [WebSockets and AI](https://websocket.org/guides/websockets-and-ai/).)
- **AG-UI: The Missing Protocol Between AI Agents and Real-Time User Interfaces** — [Starlog](https://starlog.is/articles/ai-agents/ag-ui-protocol-ag-ui/). Typed event streams incl. intervention requests.

### Agent registry & discovery
- **A2A Protocol — Agent Discovery** — [a2a-protocol.org](https://a2a-protocol.org/latest/topics/agent-discovery/). Agent Cards, curated registries.
- **A2A Protocol Guide 2026** — [Rapid Claw](https://rapidclaw.dev/blog/a2a-protocol-complete-guide-2026). v1.0 (Apr 2026): signed Agent Cards, 150+ production orgs, Linux Foundation.
- **Enterprise agent registry pattern** — [ASCENDING Jarvis Registry](https://ascendingdc.com/jarvis-ai/agent-registry/). Version history, owner, lifecycle state, governed namespace.

### Durable jobs & async infrastructure
- **Durable Execution: The Key to Harnessing AI Agents in Production** — [Inngest](https://www.inngest.com/blog/durable-execution-key-to-harnessing-ai-agents).
- **Durable Agent Execution in Production 2026** — [AgentMarketCap](https://agentmarketcap.ai/blog/2026/04/10/durable-agent-execution-production-temporal-modal-event-sourced). Temporal/Inngest/Restate/LangGraph landscape.
- **Temporal Workflow Engine: Durable Execution Guide** — [kunalganglani.com](https://www.kunalganglani.com/blog/temporal-workflow-engine-guide). Replay-from-history resume semantics.
- **Atomix: Timely, Transactional Tool Use for Reliable Agentic Workflows** — [arXiv 2602.14849](https://arxiv.org/pdf/2602.14849). Atomic multi-tool steps.

### Cost governance (TokenOps)
- **FinOps for AI Overview** — [FinOps Foundation](https://www.finops.org/wg/finops-for-ai-overview/) · **FinOps X 2026 takeaways** — [Usage.ai](https://www.usage.ai/blogs/finops/ai-ml-cost/finops-x-2026-takeaways). 98% of FinOps teams now manage AI spend.
- **Token Economics and TokenOps** — [Finout](https://www.finout.io/blog/token-economics-and-tokenops-the-definitive-guide-to-finops-for-tokens). FinOps where the unit is the token.
- **LLM Cost Management: Controlling Generative AI Spending in 2026** — [CloudAtler](https://cloudatler.com/blog/llm-cost-management-controlling-generative-ai-spending-in-2026). Gateway hard caps, per-tenant quotas.

### Data governance & audit
- **EU AI Act Audit Trail Requirements: What You Need Before August 2026** — [Asqav](https://www.asqav.com/blog/posts/eu-ai-act-audit-trail-requirements). Article 12: tamper-evident logs, ≥6-month retention, hash chaining.
- **AI Audit Trail: 7 Things to Log for Compliance in 2026** — [Superblocks](https://www.superblocks.com/blog/ai-audit-trail).
- **AI Agent Governance: Policy and Compliance 2026 Guide** — [Digital Applied](https://www.digitalapplied.com/blog/ai-agent-governance-policy-compliance-2026). PII redaction at the gateway boundary.

## Agent identity, authorization & delegation ([18](18-agent-identity.md))

### Surveys, protocols & academic anchors
- **AI Identity: Standards, Gaps, and Solutions** — [arXiv 2604.23280](https://arxiv.org/pdf/2604.23280). Survey; six capabilities of agent identity management, no solution covers all.
- **Authorization Propagation in Multi-Agent AI Systems** — [arXiv 2605.05440](https://arxiv.org/abs/2605.05440). Transitive delegation, aggregation inference, temporal validity; seven structural requirements.
- **AIP: Agent Identity Protocol for Verifiable Delegation Across MCP and A2A** — [arXiv 2603.24775](https://arxiv.org/pdf/2603.24775). Cross-protocol verifiable delegation.
- **aiAuthZ: Off-Host, Identity-Bound Authorization for AI Agents** — [arXiv 2607.05518](https://arxiv.org/html/2607.05518). Fail-closed central policy per tool call; signed, hash-chained audit records.
- **Authenticated Delegation and Authorized AI Agents** — [arXiv 2501.09674](https://arxiv.org/pdf/2501.09674). VC-based, user-signed delegation of authority to agents.
- **MCP-38: A Comprehensive Threat Taxonomy for Model Context Protocol Systems** — [arXiv 2603.18063](https://arxiv.org/pdf/2603.18063). The tool-boundary threat catalog.
- **OAuth 2.0 Token Exchange** — [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693). The delegation substrate: exchange for short-lived, down-scoped, on-behalf-of tokens.
- **MCP Authorization specification** — [modelcontextprotocol.io](https://modelcontextprotocol.io/specification/draft/basic/authorization). OAuth 2.1-based; audience validation, no token passthrough. (Walkthrough: [Descope](https://www.descope.com/blog/post/mcp-auth-spec).)

### Confused deputy & delegation risks
- **MCP Authentication and Authorization: OAuth 2.1, Token Delegation, and the Confused Deputy Problem** — [FlowHunt](https://www.flowhunt.io/blog/mcp-authentication-authorization-oauth-confused-deputy/).
- **Avoiding MCP Confused Deputy** — [Christian Posta](https://blog.christianposta.com/avoiding-mcp-confused-deputy-with-aauth/). Per-user, per-operation, server-side authorization.
- **MCP Authentication and Authorization Patterns** — [Aembit](https://aembit.io/blog/mcp-authentication-and-authorization-patterns/). Permissions as the intersection of user and agent scopes.
- **OWASP Top 10 for Agentic Applications 2026 — the NHI lens** — [NHI Mgmt Group](https://nhimg.org/articles/owasp-agentic-top-10-shows-how-nhis-shape-agent-risk/) · [complete guide](https://nhimg.org/complete-guide-to-the-2026-owasp-top-10-risks-for-agentic-applications) · [Auth0's lessons](https://auth0.com/blog/owasp-top-10-agentic-applications-lessons/) · [Astrix breakdown](https://astrix.security/learn/blog/the-owasp-agentic-top-10-just-dropped-heres-what-you-need-to-know/). ASI03 Identity & Privilege Abuse; the 92%/44%/80% governance-gap numbers.
- **Non-Human Identities: The Hidden Security Crisis Powering AI Agent Attacks** — [Protego](https://protego.me/blog/non-human-identities-nhi-ai-agent-security-2026). The 40:1–100:1 NHI-to-human ratios. (Why agents make it urgent: [NHI Forum](https://nhimg.org/community/agentic-ai-and-nhis/why-do-ai-agents-turn-nhi-governance-into-an-urgent-issue).)

### Workload identity & standards composition
- **SPIFFE: Securing the identity of agentic AI and non-human actors** — [HashiCorp](https://www.hashicorp.com/en/blog/spiffe-securing-the-identity-of-agentic-ai-and-non-human-actors). SVIDs: short-lived, auto-rotating, attestation-based workload identity.
- **Agentic Identity Explained: SPIFFE and Relationship-Based Authorization for AI Agents** — [Stacklok](https://stacklok.com/blog/agentic-identity-explained-how-to-apply-spiffe-and-relationship-based-authorization-to-ai-agents-in-2026/).
- **SPIFFE Meets OAuth2: Workload Identity in the Agentic AI Era** — [Riptides](https://riptides.io/blog-post/spiffe-meets-oauth2-current-landscape-for-secure-workload-identity-in-the-agentic-ai-era/). Where SPIFFE stops and OAuth delegation must take over.
- **Wiring zero-trust identity for AI agents: SPIFFE, token exchange, and Kagenti** — [Red Hat](https://next.redhat.com/2026/06/10/wiring-zero-trust-identity-for-ai-agents-spiffe-token-exchange-and-kagenti/). Reference architecture bridging attestation and delegation.

### Vendor landscape
- **Auth0 for AI Agents (May 2026 innovations)** — [Okta newsroom](https://www.okta.com/newsroom/articles/auth0-may-2026-product-innovations/). Agent-as-Principal, Token Vault, on-behalf-of token exchange, Auth for MCP.
- **AI agent token exchange (RFC 8693 pattern)** — [Okta Developer guide](https://developer.okta.com/docs/guides/ai-agent-token-exchange/authserver/main/) · [Cross App Access](https://www.okta.com/blog/ai/agent-security-identity-authorization/).
- **Microsoft Entra Agent ID** — [Microsoft Learn](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id). Agents as service principals with conditional access, risk detection, lifecycle governance; GA April 2026 ([analysis](https://www.bighatgroup.com/blog/entra-agent-id-ga-deep-dive/)).
- **Multi-User AI Agent Auth: OAuth & MCP Guide** — [Arcade.dev](https://www.arcade.dev/blog/ai-agent-authentication-authorization/). Agent-native auth tooling.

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
