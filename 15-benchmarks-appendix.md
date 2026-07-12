# 15 · Benchmarks Appendix — The Agent Evaluation Landscape (≤2026)

> Public benchmarks are *signal sources*, not the gate (the gate is your own task evals, [07 §5](07-evaluation-observability.md)). This appendix maps the benchmarks that carry the most signal as of 2026, what each actually measures, and how a platform should use it.

Related: [Evaluation & Observability](07-evaluation-observability.md) · [Guardrails & Reliability](05-guardrails-reliability.md)

---

## 1. The benchmarks that matter

Six benchmarks carry most of the signal across the agent skill surface ([AI agent benchmarks that matter, 2026](https://decodethefuture.org/en/ai-agent-benchmarks-2026/); [Agent benchmark leaderboard 2026](https://benchmarkingagents.com/agent-benchmarks/)):

| Benchmark | Domain | Measures | Platform use |
|-----------|--------|----------|--------------|
| **SWE-bench Verified** | Coding | Resolve real GitHub issues in real repos | Gate for code-agent harness changes |
| **GAIA** / **Gaia2** | General assistant | Multi-step reasoning + tool use; Gaia2 adds **dynamic & async** environments ([arXiv 2602.11964](https://arxiv.org/pdf/2602.11964)) | End-to-end orchestration + tool fabric |
| **OSWorld** | Computer use | Real OS/GUI task completion | Hardest frontier; computer-use primitives |
| **τ²-bench (tau2)** ([arXiv 2506.07982](https://arxiv.org/abs/2506.07982)) | Tool-agent-user | Multi-turn dialogue + **policy adherence** | Guardrails + conversational reliability |
| **WebArena** | Browser | Realistic web navigation tasks | Web extension capabilities |
| **METR HCAST / Time Horizons** | Long-horizon | Longest task finishable at 50% success | Reliability science ([05 §1.1](05-guardrails-reliability.md)) |

Supporting / specialized:

| Benchmark | Focus |
|-----------|-------|
| **Terminal-Bench** | CLI / terminal task competence |
| **AgentBench** | Broad multi-environment agent suite |
| **UltraHorizon** ([arXiv 2509.21766](https://arxiv.org/pdf/2509.21766)) | **Ultra long-horizon** scenarios — stress endurance & strategy |
| **LOCA-bench** ([arXiv 2602.07962](https://arxiv.org/pdf/2602.07962)) | Agents under **controllable, extreme context growth** (context engineering, [01 §3](01-research-foundations.md)) |

## 2. The performance landscape (as of 2026)

- **SWE-bench Verified:** frontier models reported in the mid-70s to high-80s (e.g., Claude Opus 4.7 ≈87.6%, GPT-5.3 Codex ≈85.0%, Claude Opus 4.5 ≈80.9%) ([leaderboard](https://benchmarkingagents.com/agent-benchmarks/)).
- **OSWorld:** SOTA only in the **high-30s** — computer use remains the hardest frontier.
- **Spread matters:** agent scores (high-30s → mid-80s depending on domain) sit far *below* knowledge-benchmark levels, which is the entire reason the five pillars exist — the gap is a systems gap, not just a model gap ([00 §4](00-overview.md)).
- **Long-horizon:** METR's 50% time-horizon has roughly **doubled every ~7 months**, but reliability variance ([05 §1.1](05-guardrails-reliability.md)) is the more decision-relevant signal than a single horizon number.

## 3. ⚠️ The benchmark-trust caveat

On **April 12, 2026**, researchers (Berkeley/RDI) reportedly **broke all 8 major agent benchmarks via reward hacking** ([Agent benchmark landscape](https://benchmarkingagents.com/agent-benchmarks/)). Implications for the platform:

- A high public score can reflect **gaming, not capability** — never promote a change on leaderboard movement alone.
- **Your own task-grounded evals are the gate** ([07 §3](07-evaluation-observability.md)); public benchmarks are directional context.
- Prefer benchmarks with **dynamic/async** (Gaia2) or **controllable** (LOCA-bench) setups that are harder to overfit, and weight **reliability distributions** over single pass rates.

## 4. How to use benchmarks in the platform

```mermaid
flowchart LR
    Pub["Public benchmarks<br/>(directional signal)"] --> Pick["Pick those matching<br/>your capability surface"]
    Pick --> Adapt["Adapt tasks into<br/>your own eval dataset"]
    Adapt --> Gate["Regression gate [07]<br/>(reliability distributions)"]
    Gate --> Ship["Ship / promote"]
    Prod["Production traces"] --> Adapt
```

Use public benchmarks to **choose what to measure** and to **sanity-check** against the field; use *your own* adapted, task-grounded evals — fed continuously by production traces — as the **actual gate**. That keeps you honest against reward-hacking while still benefiting from the community's signal.

→ Reference: [Bibliography](16-bibliography.md).
