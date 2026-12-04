# CAIN-42 competitor parity, 2026-10-01

This is an internal working document. It is not for publication: named comparisons go on the sites only with the owner's OK, worded as "described in their public material as of <date>".

Method: each competitor capability below comes from the vendor's own page or press coverage, with sources at the end. Each CAIN status was checked in this repository today:

- **SHIPPED** means code plus tests that ran in this session.
- **EXISTS** means server code and tests that were already in the repository.
- **GAP** means not built.

Nothing here says a competitor *lacks* something. It says only what their public material describes.

## Where the field is (Oct 2026)

| Vendor | What their public material describes |
|---|---|
| Zenity (Runtime Boundaries, Jul 27 2026) | Evaluates each agent action in real time: proceed, block or terminate the agent. Covers Claude Code, Cursor, Microsoft Copilot / Copilot Studio, Agentforce, ChatGPT Enterprise, Bedrock, Azure AI Foundry and custom agents. Also discovery, posture and exposure management. |
| Okta Agent Gateway (Jul 23 2026) | Agent identity at runtime, maps each tool call to agent and human, brokers short-lived OAuth tokens (agents never hold credentials), instant revocation, full audit trail. Covers Claude Code, Cursor, GitHub Copilot, Agentforce and any MCP endpoint; MCP Bridge for on-prem/FedRAMP. |
| Kong AI Gateway 2.2 (Sep 30 2026) | MCP tool ACLs, OAuth-gated MCP servers, rate limits, logging, MCP server bundling, identity-aware AI policies, cost accounting. |
| Palo Alto Prisma AIRS | AI Agent Gateway, LLM I/O inspection, injection detection, red teaming, posture; inline on Kong via config. |
| Check Point (Lakera) | Prompt-injection detection at inference, AI agent security, CloudGuard WAF / GenAI Protect integration. |
| Lasso (open-source MCP gateway) | Plugin gateway: token masking, Presidio PII, prompt/command-injection filters, MCP server reputation scan before load. |
| Noma | Agent identity, per-tool approve / review / block on MCP, AI-DR runtime. |
| TrueFoundry MCP gateway | Server registry, tool-level RBAC, pre-execution guardrails, invocation audit, OpenTelemetry/SIEM export. |
| NeuralTrust TrustGate | MCP gateway that inspects tool-call content inline across a session. |

## Capability matrix

| Capability | Who describes it | CAIN status |
|---|---|---|
| Pre-execution allow / block / hold on every tool call | all of the above | **EXISTS**: `/fabric/decisions`, tool rules, approvals, kill switch |
| Framework adapters: LangChain/LangGraph, OpenAI Agents, CrewAI, LlamaIndex, Pydantic AI, AutoGen, Google ADK, Claude Agent SDK, MCP clients | TrueFoundry, Zenity (custom agents) | **SHIPPED** `cainstudio.integrations.*`. 18 tests against the real frameworks, 2 CrewAI skips (CrewAI not installed). Pydantic AI 2.x was broken (no hook on an existing agent) and is fixed with `CainCapability`. |
| Coding agents: Claude Code, Cursor | Zenity, Okta | **SHIPPED** `cainstudio hook claude-code / cursor` plus `hook config`. Fails closed. 9 unit tests plus 1 end-to-end test against a real local gateway (deny, ask, block recorded). Not yet run inside the actual Claude Code or Cursor binaries. |
| MCP rug-pull defence (pin tool definitions) | Lasso (server reputation scan before load) | **SHIPPED** `CainMCPProxy(pin_tools/pins_file)`, tested against a real MCP 2.x server. The test found and fixed a pre-list bypass. |
| MCP tool-poisoning scan of descriptions | Lasso, NeuralTrust | **SHIPPED** (`scan_tools`). Pattern-based, so a determined attacker can phrase around it. Not a model classifier. |
| OpenTelemetry export | TrueFoundry, Kong (logging) | **SHIPPED** `cainstudio.integrations.otel.instrument`, GenAI semantic-convention attributes, 2 tests with the real OTel SDK |
| SIEM: Splunk HEC, Cortex XSIAM | Prisma AIRS, TrueFoundry | **EXISTS** (`webhooks.py`) |
| SIEM: Datadog Logs | TrueFoundry ("SIEM") | **SHIPPED** (`format: datadog`). Real HTTP delivery is tested. Not live until the gateway restarts. |
| Approvals in Slack / Microsoft Teams | Noma ("review"), common in rivals' approval flows | **SHIPPED** (`format: slack`, `teams`). The host is pinned to the chat service, and agent text is escaped so it cannot inject links or mentions. Not live until the gateway restarts. These are notifications only: approving still happens in the console or CLI, not with an interactive button. |
| Microsoft Sentinel native format | Prisma AIRS, Check Point | **SHIPPED** (415c2b6): Logs Ingestion API with Entra client-credentials token exchange. No token means no delivery. Elastic and QRadar still use the generic webhook. Not live until restart. |
| Agent identity and signed decisions, offline verification | Okta, Noma (identity) | **EXISTS**, and this is CAIN's differentiator: quorum-certified, argument-bound, offline-verifiable records |
| Credential brokering (agent never holds the downstream token) | Okta | **SHIPPED** (`/fabric/broker`, `Cain.broker_call`). CAIN decides first, then sends the call with the credential added. Credentials are host- and method-scoped, redirects are not followed, echoed secrets are scrubbed, agent keys cannot manage credentials, and revocation is immediate. 8 end-to-end tests, mutation-checked. It does NOT mint short-lived downstream tokens the way Okta's OAuth brokering does. Not live until restart. |
| SSO (OIDC) and SCIM for the console | all enterprise vendors | **SHIPPED** (8c16392): OIDC with PKCE and nonce, JWKS-verified ID tokens, opt-in JIT joining (never admin), and SCIM 2.0 Users (Okta and Entra PATCH shapes, no admin via SCIM). 11 end-to-end tests against an in-process provider, mutation-checked. SAML is still a GAP, and there is no "require SSO" enforcement yet. Not live until restart. |
| Agent discovery / inventory | Zenity, Prisma AIRS, Noma | **PARTIAL**: `cainstudio discover` inventories MCP servers in 7 developer tools and agent frameworks in code, and flags unpinned packages, inline secrets and editors without a hook. Discovery inside SaaS agent platforms (Copilot Studio, Agentforce, Bedrock) is still a GAP: it needs customer credentials for those platforms. |
| Prompt-injection / PII / secret detection on content | Lakera, Lasso, Prisma AIRS | **SHIPPED as patterns** (`cainstudio.inspection`, MCP result withholding and redaction): held-out precision 1.0 but recall 0.30 on deepset/prompt-injections. Rivals' trained classifiers score much higher on this kind of data. A `classifier=` hook lets customers add a model. CAIN still has no trained model of its own. |
| Red teaming of the customer's own configuration | Prisma AIRS, HiddenLayer | **SHIPPED** (`cainstudio redteam`, 22 dry-run attack cases). Running it found 11 cases a TRUSTED agent could run unattended (credential reads, exfiltration, evasion variants, disabling audit). The risk model is now fixed so they all need a human. It does not red-team models or prompts. |
| Install from a public registry (PyPI / npm) | all | **GAP**, owner action. The SDK 0.3.0 wheel builds and installs cleanly, but PyPI still returns 404. The hosted wheel is 0.2.1. |
| Compliance certifications (SOC 2, ISO 27001) | most enterprise vendors | **GAP**, owner and business action |

## Remaining gaps, after the second pass (same day)

1. **Deploy.** Webhook formats, SSO/SCIM, the broker and the risk-model fixes are committed, but none of them is live until the gateway restarts. Other sessions' uncommitted code would go live in the same restart.
2. **Publish SDK 0.3.0.** The hosted wheel is still 0.2.1, and publishing to PyPI needs the owner's credentials.
3. Short-lived downstream tokens (OAuth token exchange per provider) in the broker.
4. SAML, and a "require SSO" switch.
5. Discovery inside SaaS agent platforms (needs customer platform credentials).
6. A trained injection classifier.
7. SOC 2 / ISO 27001 (business process).

## Sources

- Zenity Runtime Boundaries: https://www.helpnetsecurity.com/2026/07/27/zenity-exposure-management-runtime-boundaries/ , https://zenity.io/platform/runtime-boundaries
- Okta Agent Gateway: https://www.okta.com/blog/product-innovation/agent-gateway-runtime-governance/
- Kong AI Gateway 2.2: https://www.unite.ai/kong-ships-ai-gateway-2-2-with-mcp-tool-governance-identity-policies/ , https://konghq.com/blog/product-releases/mcp-tool-acls-ai-gateway
- Prisma AIRS on Kong: https://github.com/tbortolossi/prisma-airs-kong-ai-gateway
- Check Point / Lakera: https://www.csoonline.com/article/4058653/check-point-acquires-lakera-to-build-a-unified-ai-security-stack.html
- Lasso MCP gateway: https://github.com/lasso-security/mcp-gateway
- TrueFoundry vendor matrix: https://www.truefoundry.com/blog/enterprise-ai-agent-security-solutions
- NeuralTrust overview: https://neuraltrust.ai/blog/best-mcp-gateways
- Cursor hooks reference: https://cursor.com/docs/agent/hooks
- Earlier verified rival list: memory `cain-42-competitors-and-mission-2026-10-01` (Noma, SentinelOne/Prompt Security, Pillar, Microsoft Agent 365)
