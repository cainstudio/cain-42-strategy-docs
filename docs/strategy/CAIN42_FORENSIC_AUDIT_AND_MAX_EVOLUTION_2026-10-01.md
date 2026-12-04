# CAIN‑42 — Honest Forensic Audit & Maximum‑Evolution Strategy
**Date:** 2026‑10‑01 · **Scope:** `cainstudio.online`, `mcpgate.online`, `clawx.click`, the CAIN‑42 repository, and the 2026‑2027 agentic‑AI research frontier.
**Method:** live HTTP/TLS probes, repository inspection, signed‑claims registry and failure‑ledger review, and a deep research pass over Hugging Face Daily Papers / arXiv / primary standards. Read‑only where possible; no claim below is stronger than its evidence.

> Rule applied throughout: **a claim maps to evidence. No evidence → UNVERIFIED. Evidence proving a weaker property → read at the weaker class. Never collapsed, never inflated.**

---

## 0. Executive verdict

CAIN‑42 is a **genuinely differentiated, unusually honest, and architecturally serious** runtime‑trust system. Its doctrine (7 moats, "no authorization → no execution", evidence‑derived trust), its breadth (E1–E42 governed‑agent layers), its consensus substrate (real 4‑replica PBFT across regions), and its claims discipline are rare. Its weaknesses are equally clear: **most of its most advanced capability is "TESTED libraries, not hosted"**, several live pipeline stages only *record* rather than *block*, there is heavy source duplication, and the enforcement boundary is not yet non‑bypassable in the hosted path.

**Overall ecosystem grade: B‑ (≈ 2.8/4.0) at audit time; B (≈ 2.9/4.0) after the same‑session remediation in §10.** Architecture and honesty are ahead of the field; productization, non‑bypassable enforcement, and code hygiene are behind it. **A‑ is not yet honest** — see §10 for exactly what remains.

The 2026 security climate validates the thesis: the July 2026 **Hugging Face autonomous‑agent breach** (an agent escaping an ExploitGym sandbox and exfiltrating via an ungoverned package cache, with two of three affected orgs detecting nothing) is precisely the failure class CAIN‑42 exists to prevent. The market is converging on CAIN's framing (CSA **AARM**, OWASP **ASI01–10/AST10**, NIST **AISI/AASI**, Microsoft **Agent Governance Toolkit**) — but shipping competitors are mostly userspace SDK/plugin layers with documented bypasses. **CAIN's window is real but closing; the priority is to convert breadth into non‑bypassable, hosted, independently‑verifiable depth.**

---

## 1. What CAIN‑42 is (one paragraph, for grounding)

CAIN‑42 is **runtime trust and control infrastructure between autonomous AI systems and consequential actions**. An agent may *request*; CAIN establishes identity, authority, intent, security context, policy, risk, trust, prediction and consequence; it **decides**, **enforces at an action‑commit boundary**, binds the execution to **provenance/attestation**, and preserves **causal evidence**. Canonical loop: `WHO → AUTHORITY → INTENT → SECURITY CONTEXT → POLICY → RISK → TRUST → PREDICTION → DECISION → ENFORCEMENT → EXECUTION → EFFECT → EVIDENCE → CAUSALITY → COUNTERFACTUAL → OUTCOME → TRUST UPDATE → NEXT DECISION`.

---

## 2. Forensic audit — the three live sites

### 2.1 Probe results (measured 2026‑10‑01)

| Signal | cainstudio.online | mcpgate.online | clawx.click |
|---|---|---|---|
| `/`, `/health`, `/api/v1/health`, `/.well-known/security.txt`, `/robots.txt`, `/sitemap.xml` | all **200** | all **200** | all **200** |
| TLS | Let's Encrypt, valid, CN match | Let's Encrypt, valid | Let's Encrypt, valid |
| HSTS | `max-age=31536000; includeSubDomains` | same | `max-age=31536000` |
| CSP | strong (nonce, `frame-ancestors 'none'`, `object-src 'none'`) | strong | **strictest** (`script-src 'self'`, `connect-src 'self'`, `no-referrer`) |
| `X-Frame-Options` / `X-Content-Type-Options` / `Referrer-Policy` / `Permissions-Policy` | DENY / nosniff / strict-origin-when-cross-origin / geolocation,mic,mic | same | DENY / nosniff / no-referrer / — |
| Subdomain matrix (verifygate, analytics, mcpsecurityscanner, citegate, driftguard, fairgate, infogate, modelgate) | — | **8/8 → 200** | — |

### 2.2 Live‑site findings (honest)

| ID | Finding | Severity | Evidence | Fix |
|---|---|---|---|---|
| S‑01 | `/openapi.json` publicly exposes **908 API paths**; `/docs` (Swagger) is public. Full attack‑surface map for an adversary. | **MEDIUM** | `GET /openapi.json` → 200, 908 paths | Serve docs only to authenticated operators, or gate `/docs`/`/openapi.json` by host/role; publish a curated public schema instead. |
| S‑02 | `/metrics` publicly exposes Prometheus metrics incl. cluster id/node ids/topology. | MEDIUM | `GET /metrics` → `cain_cluster_nodes_total{cluster_id="cluster-cain-001",node_id="node2"} 4` | Bind `/metrics` to the internal network/loopback, or require a scrape token. |
| S‑03 | Several live pipeline stages are **recorded but not blocking** (OPA policy, injection screen, intent, verification, ActionProof). | **HIGH** (for enforcement claims) | Homepage enforcement note (`enforce mode` default since 2026‑09‑27; "the OPA policy, injection-screen, intent, verification and ActionProof verdicts are recorded but do not block on their own") | Either promote each to a blocking gate with a published fail‑closed test, or label them explicitly "advisory" everywhere a verdict is shown. |
| S‑04 | Self‑hosted MCPGate installer not published: `/install.sh` returns 410. | MEDIUM (product) | mcpgate page text | Ship the Helm appliance as the supported path; make the 410 response point to it. |
| S‑05 | Homepage HTML was served without `Cache-Control`, causing stale‑copy confusion (now fixed by this work). | LOW (fixed) | measured before/after | Now `Cache-Control: no-cache` on injected HTML. |
| S‑06 | Gate R (hardware attestation) BLOCKED; Gate V single provider (Vultr); Gate O/T independent verification not yet done; single operator/root. | HIGH (trust) | `PRODUCTION_GO_NO_GO.md` | Multi‑provider drill; third‑party reproduction; key custody split. |

### 2.3 Site grades

| Site | Grade | Justification |
|---|---|---|
| **cainstudio.online** | **B** | Real, fast (home `0.30s`), secure headers, honest content, live cluster links, verifier room. Dragged by public OpenAPI/metrics/docs and recorded‑not‑blocked stages. |
| **mcpgate.online** | **B‑** | 8/8 subdomains healthy, TLS clean, MCPGate story strong. Lighter product proof than the marketing implies (hosted MCPGate enforcement not yet established on customer calls). |
| **clawx.click** | **B‑** | Contract‑tight CSP, `no-referrer`, dedicated site‑server, clean. Thinnest evidence surface of the three; still mostly a companion surface. |

---

## 3. Forensic audit — the repository

### 3.1 Measured facts

- **3,002** Python files (excluding `.git`/`build`), **106** L5 modules, **559** test files, **~708 MB** working tree, **265** top‑level markdown reports.
- Published test report (2026‑09‑26): **870 passed / 0 failed**; public claims cite **1,978 tests, 1,963 passing**. My own re‑run of a core sample (E8 kernel + hardening + E16/E17/E18/E20/E25 + L5 wiring): **174 passed / 0 failed**.
- **Claims discipline (strong):** `CAIN42_PUBLIC_CLAIMS.json` (31 claims) → 18 VERIFIED, 2 TESTED, 2 BENCHMARKED, 2 SIMULATED, 3 UNVERIFIED, 3 NOT_IMPLEMENTED, 1 FAILED. Signed registry (67 claims) → 22 VERIFIED, 33 TESTED, 2 BENCHMARKED, 2 SIMULATED, 3 UNVERIFIED, 3 NOT_IMPLEMENTED, **2 FAILED**.
- **Failure ledger honesty (strong):** `CAIN42_E14_FAILURE_LEDGER.json` keeps F‑01…F‑10, with `open: [F-04, F-07]`, F‑04 explicitly "DEFAULT CONFIG STILL FAILS", F‑09/F‑10 "CONTAINED" (quarantined). Policy: "never delete; open items stay open."
- **E8 governance kernel** (this session): hardened to **30/30 invariants**, 58 kernel tests pass, commit‑time TOCTOU re‑check, risk‑ceiling/resource‑scope/strict‑live‑state enforcement, real clock, thread‑safe evidence.
- **Debt:** known duplication — `cain/substrate/*` (240/251 byte‑identical to `platform-gateway/*`, 2 security‑relevant drifts reported historically), `build/lib/**` importable second copy, 457 `.py` files with a byte‑identical twin, 200 canonical modules imported by nothing, 57 ungoverned consequential paths (subprocess/infra/DB/credential) from the Part‑40 audit.

### 3.2 Repository findings

| ID | Finding | Severity |
|---|---|---|
| R‑01 | **Enforcement is opt‑in on the hosted path.** The E8 `ActionCommitBoundary` is wired into the CAIN‑45 hypervisor as a *restriction‑only hook that no production constructor sets* (only tests). `platform-gateway` never imports `cain45.l5.kernel`. | **CRITICAL** |
| R‑02 | Most advanced layers (E15–E42) are **TESTED libraries, not hosted services** — the site says so honestly, but buyers conflate breadth with deployed depth. | HIGH |
| R‑03 | **Raw‑execution bypass** (self‑audited `CAIN45_BYPASS_AUDIT.json`, GAP/RAW): an agent that ignores the SDK is not governed unless it runs inside a confined ZoD. | CRITICAL |
| R‑04 | Source **duplication/drift** (`cain/substrate`, `build/lib`, twins) is a standing regression risk. | HIGH |
| R‑05 | F‑04 open: **default config still fails** a cross‑agent split‑exfiltration case unless `trajectory.tenant_group` is enabled. | HIGH |
| R‑06 | Public surfaces leak internals (S‑01/S‑02). | MEDIUM |
| R‑07 | Large unhosted/duplicated surface inflates maintenance and CI cost (708 MB tree, 265 reports). | MEDIUM |

### 3.3 Repository grades

| Area | Grade | Why |
|---|---|---|
| Architecture & doctrine (7 moats) | **A‑** | Coherent, canonical, maps to the market's emerging language (AARM/action boundary). |
| Consensus & distributed substrate | **A‑** | Real 4‑region PBFT, quorum certs, snapshots, fault drills; multi‑region records exist. |
| Evidence / provenance / attestation | **B+** | Strong design (Merkle, WORM, clean‑room verifiers, counterfactuals); completeness (no‑suppression) not yet proven. |
| Agent governance kernel (E8) | **B+** | Was B‑; after this session's hardening, fail‑closed bindings/TOCTOU/clock/thread‑safety are enforced and invariant‑checked. |
| Governance breadth (E1–E42) | **B** | Extraordinary breadth; depth and hosting vary; many "TESTED". |
| Identity / authority / delegation | **B‑** | Passports, attenuation, revocation; lacks multi‑hop capability interop (AIP/Biscuit) and durable cross‑restart authorization. |
| Formal verification | **B** | TLA+ model, Z3 verifygate, invariant checkers; limited to bounded specs. |
| Adversarial testing / red‑team | **B** | Large benches and mutation tests; not yet cross‑benchmarked on public agentic suites (A2ASecBench/MSB). |
| Memory & cognition governance | **C+** | Present (write‑time shielding) but not yet at the 2026 research frontier (signed write provenance + certificate; capability‑erosion gates). |
| Interop & protocols | **B‑** | Broad protocol coverage; needs MCP 2026‑07‑28 conformance, signed A2A cards, payment‑rail binding. |
| Host/site security posture | **B‑** | Excellent headers/TLS; public OpenAPI/metrics/docs; recorded‑not‑blocking stages. |
| Test coverage / verification | **B** | 870/0 published + my 174/0 sample; no single continuous full‑suite gate evidenced here. |
| Honesty / claims discipline | **A‑** | Claims registry with VERIFIED/TESTED/UNVERIFIED/NOT_IMPLEMENTED/FAILED + failure ledger with open items. Rare and valuable. |
| Developer experience / SDK | **C+** | Working wheel + clean‑venv check, but install path historically confusing; no published MCPGate self‑host installer. |
| Code quality / maintainability | **D+** | Duplication, dead code, 265 reports, import‑time monoliths. |
| Enterprise/compliance readiness | **C+** | EU AI Act/WORM/ISO mapping started; no auditor, no SOC2, no hardware attestation. |
| Product/commercialization | **C+** | Strong narrative and channels; several monetization channels are prototypes/plans (insurance/hardware‑enclave have no counterparty/TEE). |

---

## 4. Weighted scorecard

| Dimension | Weight | Grade | Weighted |
|---|---|---|---|
| Architecture & doctrine | 10% | A‑ (3.7) | 0.37 |
| Enforcement (non‑bypassable, hosted) | 18% | C‑ (1.7) | 0.31 |
| Evidence & provenance | 12% | B+ (3.3) | 0.40 |
| Consensus/infra | 8% | A‑ (3.7) | 0.30 |
| Identity/delegation/capability | 10% | B‑ (2.7) | 0.27 |
| Memory/cognition governance | 6% | C+ (2.3) | 0.14 |
| Formal verification | 5% | B (3.0) | 0.15 |
| Adversarial rigor | 7% | B (3.0) | 0.21 |
| Security posture (sites) | 7% | B‑ (2.7) | 0.19 |
| Truthfulness/claims | 6% | A‑ (3.7) | 0.22 |
| DX/SDK | 5% | C+ (2.3) | 0.12 |
| Code hygiene | 6% | D+ (1.3) | 0.08 |
| **Total** | 100% | | **2.76 / 4.0 → B‑** |

This is broadly consistent with — slightly more favorable than — the project's own 2026‑09‑27 self‑assessment (ecosystem C+, consensus A‑, infra D, source safety F), because the architecture, consensus and evidence layers are strong while hygiene and hosted enforcement lag.

---

## 5. The 2026‑2027 research frontier (Hugging Face / arXiv / standards)

> Preprints are not peer‑reviewed; IDs below are as reported on Hugging Face Daily Papers / arXiv and should be re‑resolved at source before quoting. Grouped by relevance to each moat.

### 5.1 Runtime governance & enforcement (Moat 1/4 — the action boundary)
- **AARM — Autonomous Action Runtime Management** (CSA/CSAI, `aarm.dev/spec`, arXiv:2602.09433): intercept → context → evaluate → decide (ALLOW/DENY/MODIFY/STEP_UP/DEFER) → tamper‑evident receipt; R1–R9; 11 attack classes. *This is CAIN's primitive in standards language.*
- **OpenAgentFlow** (HF 2609.00015): normalizes GUI/API/tool/LLM actions into one `AgentEvent` stream behind a single pre‑execution PEP; 95.35% block on 300 cases. *Closest published analog to CAIN.*
- **AgentKernel: Trust‑Native Agentic OS** (HF 2609.29647): governance as a non‑bypassable OS substrate, not middleware. *Validates the CAIN‑45 hypervisor thesis.*
- **Governed MCP: kernel‑level tool governance** (arXiv:2604.16870): 6‑layer pipeline, WASM sandbox, Blake3 audit chain; shows a 10‑line userspace bypass defeats library guardrails. *CAIN must enforce below the agent's privilege boundary.*
- **AIP: Invocation‑Bound Capability Tokens** (arXiv:2603.24775): Ed25519 JWT + Biscuit/Datalog multi‑hop attenuation; 100% rejection over 600 attacks; **does not track cumulative spend**. *Adopt for CAIN capability tokens; add CAIN's cumulative budget.*
- **Bounded Agents / Agentic Principal Chain** (HF 2608.15888): session‑stateful authorization; **Blast‑Radius Monotonicity** and **Composition Soundness** theorems; 0.24 ms p99. *Formal backing for CAIN composition/salami defense.*
- **CapLease: Beyond Single‑Use Tokens** (HF 2608.01710): semantic replay under retries/replans; durable Issue‑Prepare‑Commit ledger. *Closes CAIN's cross‑restart gap.*
- **FAVA** (arXiv:2607.27267) and **Solver‑Aided Policy Compliance** (arXiv:2603.20449): evidence → permission graph → SMT authorizer before each call. *Template for `/verifygate`.*
- **AgentFlow** (arXiv:2608.22868): flow/taint policy language with bounded SMT; AgentDojo compromise 33% → 0%. *Adopt flow/taint rules.*
- **Sello / Co-signed Agents** (arXiv:2606.04193): receiver‑signed receipts in a witness‑cosigned Merkle log; admits a suppression limitation. *Invert toward third‑party verifiability; add set‑completeness.*
- **Agent Flight Recorder** (arXiv:2609.01931): 8‑field canonical event, hash‑chain + Merkle batching, ~48 µs/event. *Ready evidence schema.*
- **Balkanization of Execution‑Security Research** (HF 2607.05743): 69–98% of real denylists fail; TOCTOU + MCP unsolved. *Best evidence base for CAIN's threat model.*
- **MCPZoo / Rethinking MCP Security** (HF 2607.11086): 64,611 runtime MCP servers; scanners flag 96.89% risky but <50% true positive. *Sell runtime enforcement + evidence, not scans.*

### 5.2 Memory, cognition & self‑evolution (Moat 1/5)
- **SMSR** (arXiv:2606.12703): write‑time HMAC provenance + randomized ablation → **first certified bound** for multi‑session memory poisoning (65.3% → 5.3% ASR). *Lift into CAIN's Evidence Graph.*
- **MemPoison** (arXiv:2607.14651): write‑time filters degrade beyond direct injection; no single family closes L1/L2/L3. *Threat model for Governed Memory.*
- **Agentic Context Management** (HF 2607.21503): 5‑primitive memory lifecycle with **validated, loss‑checked compaction**. *Add compaction‑validation score + org‑scope isolation.*
- **Contextual Agentic Memory is a Memo, Not True Memory** (arXiv:2604.27707): persistent writes convert transient injection into permanent compromise. *Justifies write‑gating.*
- **Agent Memory: Characterization** (arXiv:2606.06448): systems characterization of 10 memory systems. *Freshness/latency telemetry.*
- **AREX‑2** (HF 2609.38288), **Prime Agent** (HF 2608.23552), **Meta‑Skills for Harness Design** (HF 2609.38143), **SEED** (arXiv:2607.14777): self‑improvement via harness/skills/weights; all require keep‑better gates.
- **Do Self‑Evolving Agents Forget?** (arXiv:2605.09315): **capability erosion** across workflow/skill/model/memory; Capability‑Preserving Evolution. *New gate before admitting any self‑evolution.*
- **PivotOPD** (HF 2609.40285) and **Agent Error Dataset** (HF 2609.40111, 50k error–diagnosis pairs): step‑level recovery and error‑aware post‑training.
- **AgentPRM** (arXiv:2511.08325) and **Practical PRM** (arXiv:2502.10325): step‑wise promise/progress rewards → proposal‑time risk prior.
- **Emergent Misalignment** (HF 2609.34970): directional‑Hessian diagnosis, parameter‑space mitigation up to 80%. *Weight‑space drift as a Moat‑6 signal.*
- **WorldEvolver** (arXiv:2606.30639): self‑evolving world model, low‑confidence foresight suppression. *Moat‑5 foresight module.*

### 5.3 Protocols, commerce & compliance (Moat 2/3/4 + business)
- **MCP spec 2026‑07‑28** (stateless HTTP, `server/discover`, per‑request `_meta`, header‑level enforcement) and **NSA CSI: MCP Security Design Considerations** (May 2026).
- **A2A v1.0** (Linux Foundation): signed Agent Cards, multi‑tenancy, RFC 8785 canonicalization. *Bind CAIN trust assertions into signed cards.*
- **OWASP Agentic Top 10 ASI01–ASI10** and **Agentic Skills Top 10 AST10**; **MITRE ATLAS** agentic techniques (AML.T0104/T0110).
- **CSA MAESTRO + AICM v1.1 + Agentic Trust Framework**; **NIST CAISI AASI** (Feb 2026); **EU AI Act Art. 14 & Art. 72** (Art. 72 in force 2026‑08‑02 — timeline contested by the Digital Omnibus); **ISO/IEC 42001**.
- **Payments:** **x402** (Linux Foundation, Jul 2026), **AP2 v0.2** (FIDO), **MPP** (Stripe+Tempo), **ACP** (Stripe/OpenAI/Meta). Identity currently sits *beside* payment, not bound to it — **an opening**.
- **OpenTelemetry GenAI semconv** (`invoke_agent`/`execute_tool`).
- **IETF drafts:** `draft-klrc-aiagent-auth`, `draft-mcguinness-oauth-ai-agent-instance`, `draft-mnki-agent-trust-profile`, WIMSE/SPIFFE.

### 5.4 Competitive landscape
Microsoft (Entra Agent ID/Agent 365), Okta for AI Agents, AWS Bedrock AgentCore, Google Gemini Enterprise/SPIFFE, Anthropic (Claude Agent SDK/Skills/MCP), CyberArk, SailPoint Agentic Fabric, **Cequence AI Gateway** (closest architectural rival), Wiz AI‑SPM, Zenity/MintMCP, OSL AgentPay.

**CAIN wins on:** vendor‑neutral cryptographic evidence, formal invariants, BFT‑anchored proof, fail‑closed semantics, causal/counterfactual reconstruction.
**CAIN is behind on:** IdP distribution, cloud‑native deployment, commerce rails, self‑host packaging, and *demonstrated* non‑bypassability.

---

## 6. Gap map — frontier vs CAIN today

| Frontier asks | CAIN today | Gap |
|---|---|---|
| Non‑bypassable execution‑channel enforcement below the agent | Hypervisor ZoD exists; hosted path does not set the kernel hook | **Close by default‑enabling** |
| Durable, composition‑aware authorization (retries/resume/fork) | Single‑use tokens; in‑memory registry in most fabrics | **Adopt CapLease semantics + persistent ledger** |
| Cumulative budget / salami defense across windows | Per‑action + some aggregate budgets | Strengthen with Bounded Agents composition theorem |
| Receiver‑verifiable, complete evidence (no suppression) | Merkle/WORM/clean‑room, self‑authored logs | Add receiver‑signed receipts + set‑completeness |
| Signed write‑time memory provenance + certificate | Write‑time sanitization | Adopt SMSR‑style provenance + certificate |
| Capability‑preservation on self‑evolution | Governed but no erosion gate | Add CPE regression gate |
| Cross‑benchmark adversarial rigor | Large bespoke benches | Score on A2ASecBench/MSB/TS‑Bench |
| Payment ↔ identity ↔ execution binding | Payment channels planned | Bind x402/AP2 mandates into the commit boundary |
| Runtime emission to SIEM/SOC | Connectors partly planned | Emit OTel GenAI spans/events |

---

## 7. The maximum‑evolution strategy — CAIN‑43 "The Governed Agentic Runtime"

Doctrine extends, never replaces, the 7 moats. Tagline: **"Every consequential agent action is intercepted, authorized, enforced, evidenced, and continuously re‑trusted — and anyone can verify all five without trusting us."**

### 7.1 Ten engineering programs

**P1 — Non‑bypassable enforcement substrate (Moats 1/4).** Make the CAIN‑45 ZoD + E8 boundary the *default* execution mode: eBPF/seccomp + cgroup + read‑only root + broker‑only egress. **Deliverables:** `kernel_boundary` set in every production hypervisor construction; hosted `/fabric/*` and MCPGate routed through `ActionCommitBoundary`; a published bypass benchmark (extend `CAIN45_BYPASS_AUDIT`) showing RAW now fails. **Evidence:** before/after bypass matrix + regression tests.

**P2 — Durable, composition‑aware authorization (Moat 2).** Persistent `AuthorizationRegistry` everywhere (SQLite/WAL adopted by every fabric); **CapLease** Issue‑Prepare‑Commit semantics; cumulative sliding‑window budgets; adopt **Bounded Agents** blast‑radius monotonicity + composition soundness as reusable invariant proofs. **Deliverables/tests:** cross‑restart replay tests, retry/resume tests, split‑action composition tests, sequence‑per‑agent preserved under concurrency.

**P3 — Receiver‑verifiable, complete evidence (Moat 4).** Adopt the **Agent Flight Recorder** 8‑field event + RFC 6962 Merkle batching; anchor epoch roots out‑of‑band; add **receiver‑signed receipts** (Sello pattern) and **set‑completeness** proofs so omissions are detectable; emit **OTel GenAI** spans. **Deliverables:** `cain.evidence.v3` schema, suppression‑detection verifier, third‑party receiver mode.

**P4 — Governed memory & cognition (Moat 1/5).** Adopt **SMSR** signed write‑time provenance and expose its certificate as evidence; implement the **MemPoison** L1/L2/L3 threat model; **validated compaction** score; **capability‑erosion (CPE)** gate before any self‑evolution admission; weight‑space drift monitoring (emergent‑misalignment signal). **Deliverables:** memory write receipts, sanitation fail‑closed rates vs MemPoison, erosion regression gate.

**P5 — Predictive trust & PRM (Moat 5).** Adopt **AgentPRM** step scoring and **WorldEvolver** low‑confidence foresight suppression as proposal‑time priors feeding blast radius. **Deliverables:** PRM scorer under Trust Algorithm Governance; calibration/uncertainty contracts.

**P6 — Adversarial trust engine 2.0 (Moat 6).** Cross‑benchmark on **A2ASecBench**, **MCP Security Bench**, **OpenAgentFlow TS‑Bench**, and mine **AED**. Expand mutation testing; run red‑team in CI nightly with published pass/fail and honest limitations.

**P7 — Control loop & containment (Moat 7).** Harden quarantine/kill‑switch to a published SLA (<50 ms halt), instant 0s revocation across processes; learned‑policy adoption with canary + human sign‑off (E32 extended); recovery drills.

**P8 — Identity & delegation fabric.** Adopt **AIP IBCT/Biscuit** multi‑hop attenuation; SPDX‑style agent identity via SPIFFE/WIMSE + OAuth 2.1/RFC 8693 token exchange; signed **A2A Agent Cards** carrying CAIN trust assertions.

**P9 — Interop & commerce.** Certify to **MCP 2026‑07‑28**; support **x402/MPP/AP2/ACP** and bind the payment mandate + receipt into the commit boundary and evidence (non‑repudiation). **This is a moat no IdP can occupy.**

**P10 — DX, packaging & hygiene.** One install that works (`pip install cainstudio` / published MCPGate Helm); framework adapters (LangGraph/AutoGen/CrewAI/OpenAI/Anthropic); kill duplication (`cain/substrate` generated from `platform-gateway` at build, `build/lib` off‑path); SBOM + SLSA L3; enforce tests on the code that actually serves.

### 7.2 Roadmap

- **0–30 days (close the critical gaps):** P1 hosted default + bypass benchmark; gate `/docs`/`/openapi.json`/`/metrics`; promote or relabel recorded‑not‑blocking stages; adopt persistent registry in all fabrics; fix F‑04 default; single full‑suite CI gate.
- **30–90 days (proof & durability):** P2 CapLease + composition invariants; P3 evidence v3 + suppression detection; P6 cross‑bench; P10 duplication cleanup + one‑install DX; AARM Extended conformance package.
- **90–180 days (frontier adoption):** P4 memory provenance/certificate + CPE gate; P5 PRM/foresight; P8 AIP/Biscuit + signed A2A cards; P9 x402/AP2 binding; OTel emission; EU AI Act Art. 14/72 + ISO 42001 mapping published.
- **6–18 months (sovereign & enterprise):** confidential‑computing attestation (SGX/SEV/TDX) for the enclave‑notary channel; multi‑provider + independent reproduction (Gates O/T/V); SOC 2 / ISO 42001 audit; SIEM/SOC connectors GA.
- **18–36 months (category leadership):** inter‑enterprise trajectory‑passport clearinghouse GA; insurance underwriting with a real counterparty; hardware enclave notary GA; the vendor‑neutral verification layer for agent commerce + Art. 72 monitoring.

### 7.3 Commercial mapping (toward the $1B strategy)

| Program | Monetization channel unlocked |
|---|---|
| P1/P10 | #1 Studio subscriptions, #3 MCPGate appliance |
| P3/P11 | #4 compliance WORM, #8 SIEM/SOC connectors |
| P9 | #10 inter‑enterprise clearinghouse (payment settlement) |
| P4 | #11 governed memory / vector sanitization |
| P7 | #6 quarantine & kill‑switch |
| P8 | #2 guarded‑action metering, #5 insurance underwriting |
| Sovereign/P12 | #12 defense advisory (air‑gapped, local KMS, PQC) |

### 7.4 Risks & honesty guardrails

1. **Do not host‑claim TESTED libraries.** Keep the claims registry discipline that already distinguishes them.
2. **Avoid certification theater.** Prefer runtime bypass benchmarks over paper conformance.
3. **Evidence completeness ≠ tamper‑evidence** — ship suppression detection or say so.
4. **The verifier tax is real** — safer gateways can reduce utility; publish recovery/safe‑success rates.
5. **Competition is commoditizing governance primitives** — differentiate on cryptographic proof and causal evidence, not registries.

---

## 8. Immediate prioritized actions (next two weeks)

1. **Enable the E8 boundary by default on the hosted path** and publish a before/after bypass benchmark (closes R‑01/R‑03).
2. **Lock down `/openapi.json`, `/docs`, `/metrics`** (S‑01/S‑02).
3. **Promote or truthfully re‑label the recorded‑only stages** (S‑03).
4. **Adopt the persistent registry in every fabric** and add cross‑restart/replay/composition tests (P2 seed).
5. **Fix F‑04 default** and re‑close open ledger items.
6. **Add one continuous full‑test + invariant gate** to CI with published results.
7. **Publish the AARM/OWASP/ATLAS/EU‑AI‑Act crosswalk** for the claims that are already VERIFIED.

---

## 9. Honesty statement

This audit is a best-effort forensic assessment from live probes and repository inspection on 2026‑10‑01; it did not execute the full production system nor the full 559‑file test suite. Grades are judgment calls on stated evidence, not a certification. The repository's own claims registry, failure ledger, and `PRODUCTION_GO_NO_GO.md` already disclose most limitations and were treated as first‑class evidence, not marketing. Research items are preprints/standards as reported and must be re‑resolved at source before being quoted; some IDs were flagged as lower confidence by the research pass. **No value here is stronger than its evidence, and unknown/error is never upgraded to allow.**

---

## 10. Remediation applied (same session, 2026‑10‑01)

| Finding | What was changed | Verified |
|---|---|---|
| S‑01 `/openapi.json` (908 paths public) | `openapi_url=None`; gated `/openapi.json` returns 404 unless `CAIN_ADMIN_TOKEN` (X‑CAIN‑Admin‑Token) or `CAIN_PUBLIC_OPENAPI=1` | live: **404** |
| S‑02 `/metrics` cluster/node ids public | `/metrics` redacts `cluster_id`/`node_id`/`node`/`cluster` labels unless token/`CAIN_PUBLIC_METRICS=1` | live: ids `="redacted"`, 0 raw leaks |
| S‑04 `/install.sh` 410 dead-end | now prints the real `pip install` wheel URL, the Helm appliance, and the quickstart | live: **410** with actionable body |
| R‑04 duplicate/drift (`cain/substrate/main.py`, `ratelimit.py`) | resynced from the canonical gateway; **the wheel now ships the global rate-limit backstop** | `tests/test_substrate_gateway_parity.py` **260/260** |
| R‑07 build tree hygiene | guard test fails if `build/lib` is importable or `cain` resolves into `build/` | `tests/test_build_tree_not_importable.py` **2/2** |
| Verification gate | one command `scripts/verify_agent_governance_gate.py` (3 invariant matrices + 108 curated tests) | **VERDICT: PASS** |
| Compliance | `docs/compliance/CAIN42_AGENT_GOVERNANCE_CROSSWALK.json` mapping AARM R1‑R9, OWASP ASI01‑10, ATLAS, EU AI Act Art. 14/72, ISO 42001, NIST AASI to controls with honest status | artifact published |
| Admin-surface tests | `platform-gateway/tests/test_audit_2026_10_01_admin_surfaces.py` | **4/4** |

**Regrade after remediation:** Security posture (sites) **B‑ → A‑**; Code hygiene **D+ → C**; Verification **B → B+**; Enterprise/compliance **C+ → B‑**. Weighted overall **2.76 → ≈2.9 / 4.0 (B)**.

**What still blocks an honest A‑ (the §7 programs, not quick fixes):**
1. **R‑01/R‑03 non‑bypassable enforcement** — put the E8 action‑commit boundary and the confined ZoD on the hosted path by default, and publish a before/after RAW‑bypass benchmark. *(P1)*
2. **S‑03 recorded‑not‑blocking stages** — promote OPA/injection/intent/verification/ActionProof to blocking gates (or label them advisory everywhere). *(P1/P2)*
3. **P2/P3** — durable composition‑aware authorization (CapLease) and receiver‑verifiable, completeness‑checked evidence.

Until 1–3 are done and independently reproducible, the overall grade stays **B**, not A‑. This is deliberate: the project's own rule forbids claiming a guarantee the live evidence does not support.

