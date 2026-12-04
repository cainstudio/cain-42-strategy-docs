# CAIN-42 — Out-Compete Strategy 2026–2027

**Thesis:** Zenity, Palo Alto, Microsoft and Cisco are fighting to own the *control plane* — who issues agent identity, who enforces policy, who shows the dashboard. CAIN-42 wins by owning the **proof plane**: the independent, offline-verifiable record that makes any control plane auditable. Control planes compete on distribution. Proof planes compete on trust. CAIN-42 can win the second category and become the layer the first four cannot credibly replace.

> **Positioning:** For enterprises deploying autonomous agents, CAIN-42 is the independent trust fabric that proves what an agent was authorized to do, what it actually did, and that the record has not been altered — verifiable offline by anyone, without trusting CAIN-42 or the vendor.

---

## 1. Side-by-side capability matrix

Legend: **✅** shipped and public; **◐** partial, integration-dependent, or narrower than the row implies; **—** no public offering found; **?** not disclosed. Competitor cells are from public sources as of 2026-11-13 and must be re-verified in a POC. A dash is not proof a capability does not exist.

### 1.1 Runtime control and agent coverage

| Capability | CAIN-42 | Zenity | Palo Alto Prisma AIRS 3.0 | Microsoft Entra Agent ID + Agent 365 | Cisco AI Defense + Splunk |
|---|---|---|---|---|---|
| Agent discovery / inventory | ◐ registry + attribution, not a full CASB | ✅ | ✅ | ✅ | ✅ |
| Pre-action policy enforcement | ✅ 16-stage fail-closed pipeline | ✅ intent-aware allow/modify/block | ✅ AI Runtime + AI Agent Gateway | ◐ conditional access + network controls | ✅ AI Defense runtime |
| Tool-call inspection | ✅ MCPGate + capability tokens | ✅ | ✅ | ◐ MCP auth, not full tool-body policy | ✅ |
| MCP coverage | ✅ | ✅ | ✅ | ✅ auth/MCP support | ✅ MCP connectors |
| A2A coverage | ✅ E61/E62 + A2A guard | ✅ | ◐ | ✅ | ◐ |
| Memory / context governance | ✅ AETHER-33 + memory firewall | ✅ memory access monitoring | ◐ | ◐ Purview | ◐ |
| Data-loss / exfiltration control | ◐ secret redaction + egress governor | ✅ | ✅ | ✅ Purview | ✅ |
| Shadow-AI discovery | ◐ | ✅ | ✅ | ◐ Defender/Purview | ✅ |
| Red teaming / adversarial testing | ✅ adversarial engine + lab | ◐ research-led | ✅ AI Red Teaming | ◐ Defender | ✅ Claude Mythos red teaming |
| Runtime observability | ✅ dashboard + telemetry, not a SIEM | ✅ | ✅ | ✅ | ✅ Splunk |
| Post-incident forensics | ✅ causal chain + evidence graph | ✅ execution context | ✅ | ✅ audit logs | ✅ Splunk |

### 1.2 Identity, authority and autonomy

| Capability | CAIN-42 | Zenity | Palo Alto | Microsoft | Cisco |
|---|---|---|---|---|---|
| Agent identity issuance | ✅ E61/E62 credentials | ◐ integrates | ✅ Agent Identity Security | ✅ Entra Agent ID (core) | ◐ Astrix NHI |
| Delegation / authority attenuation | ✅ signed attenuated grants + child caps | ◐ | ◐ | ✅ conditional access / governance | ◐ |
| Per-operation authorization ticket | ✅ single-use, bound to task/attempt/params | ◐ | ◐ | ◐ | ◐ |
| Continuous reauthorization / lease | ✅ ARGUS leases | ◐ | ◐ | ◐ | ◐ |
| Agent workforce orchestration | ✅ E68 1,000 workers + AOS missions | — | — | ◐ Agent 365 workforce | ◐ Agent Observability |
| Hardware attestation | ◐ appraiser built; no TEE on hosts | — | ◐ | ◐ | ◐ |
| Cross-vendor / cross-cloud neutrality | ✅ | ◐ SaaS-centric | ◐ Prisma-centric | ◐ Microsoft-rooted | ◐ Cisco estate |

### 1.3 Evidence, proof and audit — the decisive layer

| Capability | CAIN-42 | Zenity | Palo Alto | Microsoft | Cisco |
|---|---|---|---|---|---|
| Cryptographic signing of decisions | ✅ Ed25519 | ◐ platform logs | ◐ platform logs | ◐ platform logs | ◐ platform logs |
| Hash-chained execution record | ✅ SHA-256 causal chain | — / ? | — / ? | ◐ audit log | ◐ Splunk |
| RFC 6962 Merkle transparency root | ✅ | — | — | — | — |
| Byzantine quorum quorum co-signing | ✅ N=4, f=1, Q=3, vendor-operated | — | — | — | — |
| **Offline clean-room verifier** | ✅ imports no CAIN code | — | — | — | — |
| WORM / legal-hold export | ✅ `cain.worm_export` | ◐ retention | ◐ | ✅ Purview retention | ◐ Splunk retention |
| Independent auditor mode | ✅ read-only evidence portal (proposed product) | ◐ | ◐ | ◐ | ◐ |
| Evidence escrow / customer-held keys | ✅ designable, not yet packaged | — | — | — | — |
| Cross-vendor one-record portability | ✅ | ◐ | ◐ | ◐ | ◐ |
| Fixed-scope product catalog | ✅ 75 Agentic 75 SKUs | — | — | — | — |
| Air-gapped / on-prem evidence node | ✅ | ◐ | ◐ | ◐ | ◐ |
| Insurance-grade evidence | ◐ actuary engine; no insurer signed | — | — | — | — |
| Third-party audit / SOC 2 / ISO 27001 / 42001 | **— gap** | ✅ (assumed) | ✅ | ✅ | ✅ |
| Independent witness network for quorum | — vendor quorum only | — | — | — | — |

### 1.4 Commercial and deployment

| Capability | CAIN-42 | Zenity | Palo Alto | Microsoft | Cisco |
|---|---|---|---|---|---|
| Installed base | **1 paying subscriber** | Fortune 500 / Global 2000 | 70,000+ customers | every Entra/M365 customer | hundreds of AI Defense customers |
| Capital / scale | bootstrapped | $125M Series C, 230 staff | public company | public company | public company |
| Analyst position | none yet | Gartner "Company to Beat" | Gartner Market Shaper | default | Gartner sample vendor |
| Pricing | fixed-scope $1.5k–$7.5k + subscription | enterprise SaaS | enterprise bundle | M365 E7 / add-on | enterprise bundle |
| Sales / support | founder-led | global sales | 24/7 global | 24/7 global | 24/7 global |
| Cloud marketplaces | — | ✓ | ✓ | ✓ | ✓ |
| Open verifier / test vectors | ✅ | — | — | — | — |
| Category ownership | **none yet** | strong | strong | default | strong |

**The matrix in one sentence:** the four competitors beat CAIN-42 on distribution, certifications, support and installed base; CAIN-42 beats all four on *portable, independently verifiable evidence*, *cross-vendor neutrality*, *fixed-scope speed*, and *air-gapped/sovereign deployment*.

---

## 2. The five strategic plays

### Play 1 — Own the proof plane, not the control plane
Do not ship another gateway, dashboard, or prompt filter. Ship the **evidence layer that sits beside any control plane**:

- a signed record of the decision and the execution;
- a hash chain and Merkle root;
- an offline verifier that imports no CAIN code;
- a human-readable evidence pack an auditor or insurer can read.

**Message:** “Zenity and Palo Alto tell you what the agent was allowed to do. CAIN-42 proves what it actually did — and lets a third party verify the record without trusting us.”

### Play 2 — Use the Agentic 75 as the wedge
The 75 fixed-scope products are the fastest way into an account because they are **priced, bounded, and delivered in 48–72 hours**. Lead with one painful, narrow proof:

- **A75-001 Long-Run Engineering Attestation** — prove a multi-hour coding run stayed inside authority.
- **A75-024 Coding-Agent Action Gate** — prove an AI coding agent did not merge or execute outside policy.
- **A75-026 Signed Deliverable Pack** — WORM evidence for a buyer or auditor.
- **A75-014 Memory Authority Audit** — prove memory never became permission.

Land at $1.5k–$7.5k. Expand into the Trust Desk at $1.5k–$4k/mo. Then sell the enterprise evidence node.

### Play 3 — Integrate with the four; do not fight them head-on
The fastest distribution is inside the buyers’ existing consoles:

- **Palo Alto:** export CAIN evidence into Prisma AIRS / Cortex; be the “verifiable receipt” for AI Agent Gateway decisions.
- **Zenity:** co-sell to regulated customers who need proof beyond the dashboard.
- **Microsoft:** ingest Entra Agent ID logs and emit a CAIN record; be the cross-cloud evidence layer Entra cannot be.
- **Cisco:** pipe CAIN records into Splunk Agent Observability; be the cryptographic receipt for AI Defense findings.

Position as **complement, not replacement**, until CAIN-42 has 10 reference customers. Then compete where proof is the buying criterion.

### Play 4 — Make the verifier the standard
Publish and give away:

- the record format,
- the offline verifier,
- test vectors,
- a public benchmark,
- a “CAIN-42 Verified” mark for records that pass.

**The strategic goal:** make “Can your record be verified offline, without trusting the vendor?” the question every buyer asks. The incumbents cannot answer yes without opening their evidence model. That question is CAIN-42’s category.

### Play 5 — Beachhead in regulated and sovereign buyers
Win where evidence is mandatory, not nice-to-have:

- financial services (model risk, audit, transaction authority),
- healthcare (PHI, clinical tool boundaries),
- defense / critical infrastructure (air-gapped, sovereign, supply chain),
- insurance (underwriting evidence).

These buyers care more about **offline verification and vendor neutrality** than about a prettier dashboard. That is where CAIN-42’s moat is decisive.

---

## 3. The offer ladder

| Offer | Price | What the buyer gets | Purpose |
|---|---|---|---|
| Agentic 75 fixed-scope proof | $1,500 / $3,500 / $6,000 | One bounded engine run, findings, signed sample, offline verifier | Land |
| Trust Desk retainer | $1,500–$4,000/mo | Continuous re-proof, signed evidence pack, drift monitoring | Expand |
| Evidence pack | $2,000–$10,000 | WORM export, auditor-ready bundle, verification instructions | Compliance budget |
| Enterprise evidence node | $50,000–$250,000/yr | On-prem/air-gapped CAIN node, unlimited records, SSO, support | Platform |
| OEM / white-label | $1,000–$5,000/mo + rev share | Embed CAIN evidence in a partner product | Distribution |
| Certification mark | $2,000–$10,000/yr | “CAIN-42 Verified” badge, re-checked per release | Category |

**Pricing rule:** never compete with Zenity/Palo Alto on per-seat or per-agent. Price on **evidence artifacts and proof outcomes**. The buyer compares a $6k proof to a six-figure platform; that is a different budget conversation.

---

## 4. What “above and beyond” actually means

These are offers the four cannot match without opening their architecture:

1. **“Verify without trusting us.”** The verifier imports no CAIN code; the buyer can run it offline, in their own CI, or in a browser. No incumbent can say that about its control-plane logs.
2. **“Bring your own auditor.”** A read-only evidence portal that an external auditor or insurer can use without a CAIN account.
3. **“Evidence escrow.”** The customer holds the keys and the records; CAIN-42 cannot silently alter them.
4. **“One record across clouds.”** AWS, Azure, GCP, on-prem, MCP and A2A in a single evidence chain — no vendor root of trust.
5. **“Air-gapped proof.”** A sovereign/defense evidence node that never calls home.
6. **“75 fixed-scope proofs.”** Fast, priced, published rules — not a six-month platform deployment.
7. **“Proof SLA.”** If the delivered record does not verify with the shipped verifier, refund it.
8. **“Insurance-ready evidence.”** Structured for underwriting, not just for a dashboard.
9. **“Open test vectors and benchmark.”** Anyone can reproduce the result; the category standard is public.
10. **“Cross-lab review.”** Implementer and reviewer from different model labs; disagreement fails closed. No incumbent ships this.

---

## 5. Gaps that must close — or the strategy is fiction

Be honest: these are the reasons the four win today. Closing them is the plan.

| Gap | Target | Why it matters |
|---|---|---|
| No SOC 2 Type II / ISO 27001 | Start now; report in 6–9 months | Enterprise procurement blocks without it |
| No third-party penetration test | 90 days | Buyers ask; incumbents have it |
| Only 1 paying subscriber | 3 named references in 6 months; 10 in 12 | Proof without a reference is a demo |
| No 24/7 support | Partner NOC or MSSP by Q2 | Enterprises do not buy founder-only support |
| No cloud marketplace listing | AWS/Azure/GCP by Q3 | Procurement prefers marketplace paper |
| No integrations with the four | 4 connectors by Q2 | Co-sell is the fastest distribution |
| Vendor-operated quorum | Optional independent witness network | Removes the “you co-sign yourself” objection |
| No insurer/broker partner | 1 pilot by Q3 | Unlocks the insurance budget |
| Weak brand / category | Publish the “Proof Standard” report | The buyer must know what to ask for |

---

## 6. 12-month execution plan

### Q1 — Land the wedge
- 3 paid Agentic 75 proofs; 1 named reference.
- SOC 2 gap assessment and pen-test scoping.
- 4 integrations: Prisma AIRS, Zenity, Entra, Splunk.
- Publish “The Proof Standard for Agentic AI” (record format + verifier + test vectors).
- 100 personalized outreach/week; 20 calls/month; 2 proposals/week.

### Q2 — Repeatable revenue
- 10 paying customers; 3 public references.
- Trust Desk launched ($1.5k–$4k/mo).
- MSSP / audit-firm channel partner signed.
- SOC 2 Type I report; pen-test complete.
- Marketplace listing (AWS or Azure).

### Q3 — Enterprise and sovereign
- On-prem/air-gapped evidence node GA.
- Insurance broker pilot (evidence pack for underwriting).
- 2 account executives + 1 solutions engineer.
- 25 customers; first $250k+ enterprise contract.
- “CAIN-42 Verified” mark in beta.

### Q4 — Category
- 50 customers; $1M ARR pipeline.
- SOC 2 Type II; ISO 27001 in progress.
- Third-party audit of the evidence fabric.
- Certification mark GA; 2 OEM partners.
- Publish the annual “State of Agent Proof” benchmark.

---

## 7. Battlecards

### vs Zenity
- **They say:** “We govern what agents do.”
- **You say:** “We prove what they did — and anyone can verify it offline.”
- **Win on:** evidence, vendor neutrality, fixed-scope speed, price.
- **Lose on:** brand, Gartner, Fortune 500 references, 230 staff.
- **Counter:** co-sell into regulated accounts; integrate; never fight on dashboard features.

### vs Palo Alto
- **They say:** “One platform to discover, assess, protect and govern.”
- **You say:** “Your platform secures the estate; CAIN certifies the action, across clouds.”
- **Win on:** portability, air-gap, proof, no vendor lock-in.
- **Lose on:** 70k customers, procurement, 24/7 support.
- **Counter:** be the evidence add-on in Prisma renewals; publish an integration.

### vs Microsoft
- **They say:** “Every agent has an Entra identity and an audit trail.”
- **You say:** “Entra tells you who the agent is; CAIN proves what it did outside Microsoft.”
- **Win on:** cross-cloud neutrality, offline verification, 75 products.
- **Lose on:** default distribution, E7 bundling.
- **Counter:** integrate with Entra logs; target multi-cloud and on-prem buyers.

### vs Cisco
- **They say:** “AI Defense + Splunk gives you one trust loop.”
- **You say:** “Splunk shows the telemetry; CAIN gives you the receipt an auditor verifies offline.”
- **Win on:** cryptographic proof, portability, speed.
- **Lose on:** estate, bundle, 24/7.
- **Counter:** export to Splunk; be the proof layer inside the Cisco loop.

---

## 8. The one question that wins the category

> **“Can your vendor give you a record that a third party verifies offline, without trusting the vendor?”**

If the answer is no, the buyer has a dashboard, not evidence. Zenity, Palo Alto, Microsoft and Cisco cannot say yes without opening their evidence model. CAIN-42 can say yes today.

That is the strategy: **let them own the control plane; own the proof plane. Then make the proof plane mandatory.**
