# 18 · Agent Identity, Authorization & Delegation — Who Is Acting, and On Whose Behalf

> [17 §3](17-platform-services.md) placed identity in the platform ring and named its three layers — human identity, agent identity, delegation. This document is the deep dive: why agents force identity to become a first-class system (the non-human-identity explosion, and identity abuse as a top agentic risk), the agent-as-principal model, the delegation mechanics (OAuth token exchange, MCP authorization, the confused-deputy trap), the standards racing to cover the gaps (SPIFFE, DIDs/VCs, A2A, AIP), and the 2026 vendor landscape. The stakes are simple: an agent's blast radius is exactly the union of credentials it can act with — identity is where that union is defined.

Related: [Platform Services](17-platform-services.md) · [Extension Layer](08-extension-layer.md) · [Guardrails & Reliability](06-guardrails-reliability.md) · [Reference Architecture](19-reference-architecture.md)

---

## 1. Why agent identity is a first-class system

Three converging pressures took identity from an IAM footnote to a load-bearing platform system:

1. **The non-human-identity (NHI) explosion.** NHIs already outnumber human identities in enterprises at ratios of 40:1 to 100:1 (hyper-automated shops report 500:1), and agents are the fastest-growing class — created dynamically, often ephemerally, at a pace traditional IAM was never designed for ([NHI crisis overview](https://protego.me/blog/non-human-identities-nhi-ai-agent-security-2026); [why agents make NHI governance urgent](https://nhimg.org/community/agentic-ai-and-nhis/why-do-ai-agents-turn-nhi-governance-into-an-urgent-issue)).
2. **Identity abuse is now a canonical agentic risk.** The OWASP Top 10 for Agentic Applications (Dec 2025) — the first peer-reviewed taxonomy of agent-specific risks — lists **Identity & Privilege Abuse (ASI03)** alongside goal hijack and tool misuse, and is explicit that agents mostly *amplify* existing NHI failures: over-privileged service accounts, invisible OAuth grants, leaked keys ([OWASP Agentic Top 10 through the NHI lens](https://nhimg.org/articles/owasp-agentic-top-10-shows-how-nhis-shape-agent-risk/); [Auth0's lessons](https://auth0.com/blog/owasp-top-10-agentic-applications-lessons/); [Astrix breakdown](https://astrix.security/learn/blog/the-owasp-agentic-top-10-just-dropped-heres-what-you-need-to-know/)).
3. **The governance gap is measured and wide.** 92% of organizations agree governing agent identity is critical; 44% have any policy; 80% report agents have already acted beyond intended scope — accessing unauthorized systems or exposing credentials ([OWASP Agentic Top 10 guide](https://nhimg.org/complete-guide-to-the-2026-owasp-top-10-risks-for-agentic-applications)).

The structural reason agents break classical IAM: a service account is *one* workload with *one* static permission set; an agent is a **principal whose intended permissions change per task and per user served**. Static role assignment cannot express "agent X, working for user Y, on task Z, for the next 15 minutes."

## 2. The agent-as-principal model

The 2026 consensus: agents become **first-class principals** — identities distinct from both the humans they serve and the services they run on — so their actions can be independently permissioned, rate-limited, audited, and revoked ("Agent as Principal", [Auth0 for AI Agents](https://www.okta.com/newsroom/articles/auth0-may-2026-product-innovations/)). A 2026 survey decomposes agent identity into **six capabilities** and finds no current solution covers all of them ([arXiv 2604.23280](https://arxiv.org/pdf/2604.23280)):

| Capability | Question it answers | Current best answer |
|------------|--------------------|---------------------|
| **Authentication** | Is this really agent X? | Workload identity (SPIFFE SVIDs, §4), platform-issued principals |
| **Authorization & delegation** | What may X do, for whom? | OAuth 2.0 token exchange (§3), policy engines |
| **Credential management** | How does X hold secrets? | Short-lived, identity-bound, injected at point of use ([17 §4](17-platform-services.md)) |
| **Portable identity** | Is X the same agent across platforms? | DIDs / verifiable credentials (§4) — least mature |
| **Provenance** | Who built/deployed/modified X? | Registry + signed agent cards ([17 §7](17-platform-services.md)) |
| **Governance** | Lifecycle, review, revocation | Entra-style lifecycle management (§6) |

The permission rule that everything below enforces: **an agent's effective permissions are the *intersection* of the user's permissions and the agent's own allowed capabilities** — never the union, and never the agent's standing privileges alone ([MCP authorization patterns](https://aembit.io/blog/mcp-authentication-and-authorization-patterns/)).

## 3. Delegation mechanics: token exchange, MCP authorization, and the confused deputy

### 3.1 OAuth 2.0 token exchange (RFC 8693)

The core mechanism, promoted from [17 §3](17-platform-services.md): the agent trades *its* identity token for a **short-lived, down-scoped token carrying the user's delegated permissions** — never the user's credentials ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693); [Okta token-exchange guide](https://developer.okta.com/docs/guides/ai-agent-token-exchange/authserver/main/)). **Cross App Access (XAA)** extends the pattern across application boundaries ([Okta](https://www.okta.com/blog/ai/agent-security-identity-authorization/)).

```mermaid
flowchart LR
    U["User (SSO)"] -->|delegates| A["Agent principal<br/>(own identity)"]
    A -->|"RFC 8693 token exchange:<br/>agent token + user context"| STS["Token service"]
    STS -->|"short-lived, down-scoped,<br/>on-behalf-of token"| A
    A --> T["Tool / API<br/>(sees: agent X for user Y,<br/>scope Z, expires T)"]
    T -.->|"audit: full delegation chain"| Log["Signed audit log"]
```

What the downstream API sees is the whole point: not "user Y" (impersonation) and not "agent X" (standing privilege), but the **composite claim** — *agent X, on behalf of user Y, scope Z, expiring T*. Every hop is attributable, and revoking either party kills the chain.

### 3.2 MCP authorization

The extension layer's tool boundary ([08 §4](08-extension-layer.md)) now has a spec: MCP's authorization layer builds on the **OAuth 2.1 authorization-code flow** — remote MCP servers act as resource servers, with explicit scope control, short-lived tokens, and standardized discovery ([MCP authorization spec](https://modelcontextprotocol.io/specification/draft/basic/authorization); [Descope walkthrough](https://www.descope.com/blog/post/mcp-auth-spec)). Two spec-level rules matter most in practice:

- **Audience validation.** An MCP server must reject tokens issued for *other* resources — otherwise a legitimate token for service A becomes a skeleton key for service B.
- **No token passthrough.** The server must never forward the client's token downstream; it exchanges for its own properly-audienced token per hop.

### 3.3 The confused deputy

Both rules exist because of the oldest failure in delegation: the **confused deputy** — a privileged intermediary tricked into using *its* authority for a caller who lacks it. An MCP server with a powerful standing credential is a deputy; any client that can reach it can potentially "borrow" that credential unless authorization is checked **per user, per operation, server-side** ([FlowHunt — MCP auth and the confused deputy](https://www.flowhunt.io/blog/mcp-authentication-authorization-oauth-confused-deputy/); [ceposta — avoiding MCP confused deputy](https://blog.christianposta.com/avoiding-mcp-confused-deputy-with-aauth/)). The general form for multi-agent systems: authorization must **propagate through delegation chains** — transitive delegation, aggregation inference, and temporal validity are the three chain-level failure modes ([arXiv 2605.05440](https://arxiv.org/abs/2605.05440); [17 §3](17-platform-services.md)).

## 4. The standards landscape

No single standard covers the six capabilities; the working stack in 2026 is a composition:

| Standard | Layer | What it contributes | Gap |
|----------|-------|---------------------|-----|
| **OAuth 2.1 / OIDC** | Delegation & sessions | Token exchange (RFC 8693), scopes, audience binding; the substrate of MCP auth (§3.2) | Designed for apps, not ephemeral swarms; scope granularity is coarse |
| **SPIFFE / SPIRE** | Workload authentication | **SVIDs** — short-lived, auto-rotating, cryptographically verifiable workload identities from provenance + runtime attestation, no manual credential provisioning ([HashiCorp — SPIFFE for agentic AI](https://www.hashicorp.com/en/blog/spiffe-securing-the-identity-of-agentic-ai-and-non-human-actors); [Stacklok — SPIFFE + ReBAC for agents](https://stacklok.com/blog/agentic-identity-explained-how-to-apply-spiffe-and-relationship-based-authorization-to-ai-agents-in-2026/)) | X.509 issuance latency vs. ephemeral agent spawn; no cross-protocol flow between MCP calls and A2A cards ([Riptides — SPIFFE meets OAuth2](https://riptides.io/blog-post/spiffe-meets-oauth2-current-landscape-for-secure-workload-identity-in-the-agentic-ai-era/)) |
| **SPIFFE × OAuth bridges** | Glue | SVID-authenticated token exchange — the agent proves *workload* identity to obtain *delegation* tokens; reference architectures emerging (Kagenti) ([Red Hat — zero-trust identity for agents](https://next.redhat.com/2026/06/10/wiring-zero-trust-identity-for-ai-agents-spiffe-token-exchange-and-kagenti/)) | Early; not yet standardized |
| **W3C DIDs / Verifiable Credentials** | Portable identity | Cryptographic, platform-independent agent identity; VC-based delegation with user-signed authority claims ([Authenticated Delegation for AI Agents, arXiv 2501.09674](https://arxiv.org/pdf/2501.09674)) | Least deployed; verification infrastructure sparse |
| **A2A** | Inter-agent | Signed **Agent Cards** carry identity + auth requirements in the discovery unit itself ([17 §7](17-platform-services.md)) | Card signing ≠ runtime authorization |
| **AIP** | Cross-protocol | Agent Identity Protocol: verifiable delegation that spans MCP *and* A2A, closing the cross-protocol gap ([arXiv 2603.24775](https://arxiv.org/pdf/2603.24775)) | Research-stage |

The composition that a platform should target: **SPIFFE-class workload attestation** answers *authentication*, **OAuth token exchange** answers *delegation*, **registry + signed cards** answer *provenance* — with policy evaluated off-host and failing closed ([17 §3](17-platform-services.md), [aiAuthZ, arXiv 2607.05518](https://arxiv.org/html/2607.05518)).

## 5. Risks and failure modes

| Risk | Mechanism | Mitigation |
|------|-----------|------------|
| **Confused deputy** (§3.3) | Privileged intermediary acts for an unauthorized caller | Per-user per-operation server-side authz; audience validation; no token passthrough |
| **Privilege escalation via delegation chains** | Transitive delegation quietly widens scope hop by hop | Scope *intersection* at every exchange; chain depth limits; temporal validity ([arXiv 2605.05440](https://arxiv.org/abs/2605.05440)) |
| **Aggregation inference** | Agent assembles data it couldn't read directly from pieces it could | Off-host policy over the *session*, not just single calls ([17 §3](17-platform-services.md)) |
| **Credential leakage into context** | A key in the prompt/env/checkpoint is one injection away from exfiltration | Credentials injected at point of use, never into context or checkpoints ([17 §4](17-platform-services.md), [07 §8](07-durable-execution.md)) |
| **Identity spoofing between agents** | Unverified inter-agent messages ([OWASP ASI07](https://www.trydeepteam.com/docs/frameworks-owasp-top-10-for-agentic-applications)) | Signed cards + mutual workload auth (§4); MCP threat taxonomy for the tool side ([MCP-38, arXiv 2603.18063](https://arxiv.org/pdf/2603.18063)) |
| **Orphaned / zombie agent identities** | Ephemeral agents outlive their purpose with live credentials | Lifecycle governance: expiry by default, ownership required, periodic access review (§6) |

Note what this table is *not*: prompt injection, tool misuse, and goal hijack are runtime-behavior risks and live with guardrails ([06](06-guardrails-reliability.md)) — identity's job is to guarantee that *even a hijacked agent* can only act within an attributable, revocable, intersected scope. Identity is the blast-radius bound that behavior controls assume.

## 6. Industry landscape

| Vendor | Offering | Positioning |
|--------|----------|-------------|
| **Microsoft** | **Entra Agent ID** (GA April 2026) | Agents as special service principals with the full Entra apparatus — conditional access, risk detection, lifecycle governance; third-party agents (AWS Bedrock, n8n) onboard via Auth SDK sidecar or workload identity federation ([Microsoft Learn](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id); [GA analysis](https://www.bighatgroup.com/blog/entra-agent-id-ga-deep-dive/)) |
| **Okta / Auth0** | Auth0 for AI Agents; XAA | "Agent as Principal"; token-exchange-first delegation; Cross App Access for multi-app agents ([Okta](https://www.okta.com/newsroom/articles/auth0-may-2026-product-innovations/)) |
| **Descope / Arcade / Permit** | MCP-auth tooling | Auth layers and SDKs purpose-built for the MCP authorization spec ([Descope](https://www.descope.com/blog/post/mcp-auth-spec); [Arcade](https://www.arcade.dev/blog/ai-agent-authentication-authorization/)) |
| **Aembit / Astrix / Entro** | NHI security platforms | Discovery, posture, and least-privilege enforcement across the non-human identity estate, agents included ([Aembit](https://aembit.io/blog/mcp-authentication-and-authorization-patterns/)) |
| **HashiCorp / Stacklok / Riptides / Red Hat** | Workload-identity stack | SPIFFE-based attestation for agents; SPIFFE×OAuth bridging; Kagenti reference architecture (§4) |

Pattern to note: the identity giants extend *existing* IAM to agents (principals, governance), while startups build *agent-native* layers (MCP auth, NHI posture). The platform consumes both: ring-level IAM from the former, tool-boundary enforcement from the latter.

## 7. Where this fits in the platform

Identity is enforced at three concentric boundaries: the **platform ring** authenticates every inbound session and issues agent principals ([17 §3](17-platform-services.md)); the **token service** exchanges and down-scopes per delegation (§3); the **tool boundary** validates audience and scope on every MCP call ([08 §4](08-extension-layer.md)). Secrets management ([17 §4](17-platform-services.md)) supplies the credentials; the registry ([17 §7](17-platform-services.md)) supplies provenance; guardrails ([06 §2](06-guardrails-reliability.md)) assume identity has already bounded the blast radius; and every identity decision lands in the tamper-evident audit trail ([17 §10](17-platform-services.md)) — which is what makes agent actions *governable* in the flywheel ([19 §3](19-reference-architecture.md)).

## 8. Design checklist

- [ ] Every agent is a **first-class principal** — own identity, distinct from users served and infrastructure hosting it.
- [ ] Effective permissions are always the **intersection** of user permissions and agent capabilities — never standing agent privilege.
- [ ] Delegation uses **token exchange (RFC 8693)**: short-lived, down-scoped, on-behalf-of tokens; user credentials never touch the agent.
- [ ] MCP servers **validate audience** and **never pass tokens through**; authorization is per-user, per-operation, server-side.
- [ ] Workload **attestation** (SPIFFE-class) answers "is this really agent X" before any token is issued.
- [ ] Delegation chains carry **depth limits, scope intersection, and expiry**; chain state is auditable end to end.
- [ ] Credentials are **injected at point of use** — never in prompts, environments, or checkpoints ([07 §8](07-durable-execution.md)).
- [ ] Agent identities have **lifecycle governance**: owner, expiry by default, periodic review, instant revocation.
- [ ] Identity events feed the **signed audit trail** ([17 §10](17-platform-services.md)); every action answers "which agent, for whom, under what scope."
- [ ] The identity model is tested adversarially: **confused deputy, chain escalation, and aggregation inference** are red-team scenarios ([15 §1.3](15-eval-advanced-and-program.md)).

→ Continue to [Reference Architecture](19-reference-architecture.md).
