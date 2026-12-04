# AGENTIC 75 — 75 CAIN-42 products and services

**Status:** build of 2026-11-12. Catalog, pages, operator CLI and delivery engine are in this repository.
**Canonical catalog:** `cain_agentic_products/catalog.py` (regenerate this document with
`python3 scripts/business/build_agentic75_products.py`).
**Public pages:** `https://cainstudio.online/agentic-products` and one page per SKU.
**Governance map:** `https://cainstudio.online/agentic-75` (one page per 2026 development).

## 1. What we built

The 2026 agentic-AI list describes 75 capabilities. This build turns each one into a **fixed-scope product
or service** with a buyer, an outcome, a deliverable, a price band, explicit exclusions and an honest
delivery status. It is a commercial layer over the existing CAIN-42 engines; it adds no new moat and
renames none of the seven.

Three surfaces:

| Surface | What it is | Where |
|---|---|---|
| Governance map | 75 pages: the authority, evidence and containment each 2026 capability needs | `/agentic-75` |
| Product catalog | 75 SKUs with status, price, scope, exclusions and a related development page | `/agentic-products` |
| Operator CLI | `list`, `show`, `quote`, `deliver`, `selftest`; runs a real engine for engine-backed SKUs | `python3 -m cain_agentic_products.cli` |

## 2. The thesis

The 75 developments are demand signals, not products. Each one creates the same three buyer questions:

1. **Authority** — who allowed this agent to do that, for how long, over which resource?
2. **Evidence** — can the buyer prove what actually happened, and can a third party re-check it?
3. **Containment** — what stops it when the answer is unknown, wrong or hostile?

The SKU is the packaging of one answer. The moat map decides the substance; the catalog decides the sale.

## 3. Honest delivery status

A status that cannot be demonstrated is a marketing claim. The catalog decides status from what exists:

| Status | Count | Meaning |
|---|---:|---|
| DELIVERABLE | 75 | An engine in this repository produces a bounded, unsigned artifact from a supplied sample today. |
| PILOT | 0 | Library code or a live mechanism exists; a bounded pilot needs engineering time. |
| ADVISORY | 0 | Simulation or advisory only. No production engine is delivered. |
| DESIGN | 0 | Design-partner engagement. No engine or control is delivered. |

**DELIVERABLE does not mean** a production assessment, a signed attestation, a certification or a
customer result. It means the named engine runs on a sample and prints its result and its limits.

### The 75 DELIVERABLE SKUs

| SKU | Product | Engine | What it actually demonstrates |
|---|---|---|---|
| CAIN-A75-001 | **CAIN LongProof** — Long-Run Engineering Attestation | `cain_a75_engines/longrun/engine.py` | A run with authority per action, an unbroken chain and an independent failing-then-passing test verifies; failure classes are refused. |
| CAIN-A75-002 | **CAIN PhysiProof** — Physical Autonomy Assurance Review | `cain_a75_engines/labpreflight/engine.py` | A simulated PCR protocol is checked step by step against authority and lab state; wrong-state refusals hold. |
| CAIN-A75-003 | **CAIN LoopTrace** — Discovery Loop Evidence Review | `cain_a75_engines/discoveryloop/engine.py` | A three-cycle discovery record is checked for fact classes, evidence, replicates, exclusions and revisions. |
| CAIN-A75-004 | **CAIN CarryProof** — Proof-Carrying Change Review | `cain_a75_engines/proofreview/engine.py` | Z3 re-proves the stated properties of the bound source/spec (PROVED/REFUTED/VACUOUS/NOT_PROVED); an overclaim is refused. |
| CAIN-A75-005 | **CAIN OriginTrace** — Research Provenance Review | `cain_a75_engines/researchgraph/engine.py` | A research ledger re-checks a Sidon set and the Paley R(4,4) graph exactly; conditional and external claims stay labelled. |
| CAIN-A75-006 | **CAIN SwarmLease** — Swarm Delegation Audit | `cain_a75_engines/swarmdelegation/engine.py` | A delegation graph is recomputed from its root: every handoff must narrow scope, resources, lifetime and budget, and no agent may merge two grants. |
| CAIN-A75-007 | **CAIN TwinSim** — Physical Action Twin Review | `cain_a75_engines/physicaltwin/engine.py` | A SIMULATED action is checked against envelope, zones, deterministic twin, human standoff and its own claims. |
| CAIN-A75-008 | **CAIN RobotGate** — Robotics Release Gate Review | `cain_a75_engines/roboticsgate/engine.py` | A release gate recomputes a Wilson lower bound, safety and regression budgets, and sign-off binding; simulated is never hardware. |
| CAIN-A75-009 | **CAIN LabDelta** — Autonomous R&D Change Review | `cain_a75_engines/rndchange/engine.py` | A change claim must clear its 95% interval, show a test that failed then passes, and not regress. |
| CAIN-A75-010 | **CAIN FailForward** — Failure-Driven Improvement Audit | `cain_a75_engines/failurefix/engine.py` | Every high-severity incident is covered by a fix whose test failed before and passes after; regressions and recurrence block. |
| CAIN-A75-011 | **CAIN FormProof** — Formal Artifact Review | `cain_a75_engines/formalartifact/engine.py` | A formal-artifact record must bind artifact, checker and statement, pass every check, have certified dependencies, no placeholders and only allowed axioms. |
| CAIN-A75-012 | **CAIN BindProof** — Research Evidence Review | `cain_a75_engines/binderevidence/engine.py` | A binder claim must pass controls, curve fit, potency, replicate CV, selectivity and independent replication before it is called validated. |
| CAIN-A75-013 | **CAIN ModelMesh** — Multi-Model Orchestration Review | `cain_a75_engines/modelorchestration/engine.py` | Cross-lab routing is recomputed: capabilities, context, provider/residency, cost, fallbacks and a different-lab review for high-risk tasks. |
| CAIN-A75-014 | **CAIN MemorySeal** — Memory Authority Audit | `cain_a75_engines/memoryauthority/engine.py` | A poisoned memory is quarantined; a benign correction is not. |
| CAIN-A75-015 | **CAIN ContextSeal** — Context Integrity Review | `cain_a75_engines/contextcompaction/engine.py` | A compaction record must keep every must-retain item verbatim and invent nothing; the summary must actually be smaller. |
| CAIN-A75-016 | **CAIN DreamGuard** — Memory Consolidation Review | `cain_a75_engines/memoryconsolidation/engine.py` | Offline consolidation must stay in one tenant, name its sources, carry corrections verbatim and never inflate confidence. |
| CAIN-A75-017 | **CAIN SkillSeal** — Portable Skill Review | `cain_a75_engines/skillreview/engine.py` | A hostile skill's capabilities and findings are listed. |
| CAIN-A75-018 | **CAIN FleetGovern** — Enterprise Agent Governance Review | `cain_a75_engines/enterprisegov/engine.py` | A governed fleet needs owners, current reviews, passing controls or scoped live exceptions, and no high-risk policy switched off. |
| CAIN-A75-019 | **CAIN RuntimeCage** — Runtime Containment Audit | `cain_a75_engines/runtimecontainment/engine.py` | Runtime containment must target every affected agent inside the SLA with verified signed receipts, and recover only after that. |
| CAIN-A75-020 | **CAIN KernelCage** — OS Containment Review | `cain_a75_engines/oscontainment/engine.py` | An OS sandbox must enable core namespaces, deny unknown syscalls by default, exclude privileged capabilities and never mount a container socket. |
| CAIN-A75-021 | **CAIN CredSeal** — Agent Credential Review | `cain_a75_engines/credentialreview/engine.py` | First use accepted; replay and expiry refused. |
| CAIN-A75-022 | **CAIN WalletLease** — Agent Wallet Mandate Review | `cain_a75_engines/walletmandate/engine.py` | Allow, look-alike domain, over-limit and gift-card refusal. |
| CAIN-A75-023 | **CAIN ProofPatch** — Vulnerability-to-Patch Proof | `cain_a75_engines/vulnpatch/engine.py` | A poisoned MCP tool definition scores 100/100 with findings. |
| CAIN-A75-024 | **CAIN CodeGate** — Coding-Agent Action Gate | `cain_a75_engines/codinggate/engine.py` | A coding agent's actions are gated by tool/workspace authority, path and command allowlists, network scope and independent approvals. |
| CAIN-A75-025 | **CAIN FleetForge** — Fleet Governance Design Review | `cain_a75_engines/fleetdesign/engine.py` | A 10,000-agent design must show capacity and headroom, per-agent identity, canary rollout, a tested global kill switch and complete inventory. |
| CAIN-A75-026 | **CAIN WORMSeal** — Signed Deliverable Pack | `cain_a75_engines/wormevidence/engine.py` | Clean package verifies; a changed decision fails the Merkle check. |
| CAIN-A75-027 | **CAIN AgentLease** — Agent Lease Review | `cain_a75_engines/agentlease/engine.py` | An always-on lease must be current, human-rooted, attenuated, renewal-limited with independent approval, and healthy on heartbeats. |
| CAIN-A75-028 | **CAIN MobileGate** — Mobile Agent Action Review | `cain_a75_engines/mobilegate/engine.py` | A mobile trace must show consent, app scope, redaction of sensitive screens, approval under the purchase limit and consistent effects. |
| CAIN-A75-029 | **CAIN PersonaScope** — Personal Context Review | `cain_a75_engines/personalcontext/engine.py` | Personal context needs a live purpose-matched consent per class, exact necessity, bounded retention and purpose-bound access. |
| CAIN-A75-030 | **CAIN ConnectGuard** — Business-System Connector Review | `cain_a75_engines/bizconnector/engine.py` | Allowed read, sensitive path refusal, unlisted tool refusal. |
| CAIN-A75-031 | **CAIN GraphScope** — Context Graph Review | `cain_a75_engines/contextgraph/engine.py` | A context-graph answer must stay in one tenant, inside depth, behind the ACL or redacted, with only allowed relations. |
| CAIN-A75-032 | **CAIN RetrieveTrace** — Research Retrieval Provenance | `cain_a75_engines/retrievalprov/engine.py` | Retrieved archive records must bind to a snapshot, carry a licence, be fresh, and use approved controlled data with located citations. |
| CAIN-A75-033 | **CAIN ClinicGate** — Clinical Tool Boundary Review | `cain_a75_engines/clinictool/engine.py` | A clinical tool definition with an exfiltration instruction is flagged. |
| CAIN-A75-034 | **CAIN RegEvidence** — Regulated Workflow Evidence Review | `cain_a75_engines/regulatedevidence/engine.py` | A regulated pack needs signed records, independent approvals, met controls, closed CAPAs and retention that meets the regulation. |
| CAIN-A75-035 | **CAIN LiveGate** — Real-Time Agent Gate Review | `cain_a75_engines/realtimegate/engine.py` | A real-time voice gate must decide inside its latency budget, act only after a final transcript with enough confidence, and match execution to its decision. |
| CAIN-A75-036 | **CAIN ThreatTrace** — Threat Investigation Evidence Review | `cain_a75_engines/threatevidence/engine.py` | A threat case must ground every finding in integrity-verified, custody-tracked evidence and close hypotheses in a high-severity case. |
| CAIN-A75-037 | **CAIN ExecGovern** — Enterprise Execution Governance | `cain_a75_engines/executiongov/engine.py` | A governed execution must never run a DENY/UNKNOWN, must carry independent approval when gated or high-risk, and must chain its audit. |
| CAIN-A75-038 | **CAIN ParallelScope** — Parallel Agent Run Review | `cain_a75_engines/parallelruns/engine.py` | Parallel agent runs need concurrency and workspace isolation, conflict-free writes or live locks, and an honest merge with no failed-run leakage. |
| CAIN-A75-039 | **CAIN FastLane** — Fast-Path Authority Review | `cain_a75_engines/fastpath/engine.py` | A fast subagent must stay inside the parent's tools, cost and expiry, inside the fast-path policy, and meet its declared audit sample. |
| CAIN-A75-040 | **CAIN StudioGate** — Creative Tool Boundary Review | `cain_a75_engines/creativetool/engine.py` | Read allowed; overwrite and shell escape refused. |
| CAIN-A75-041 | **CAIN CreativeTrace** — Creative Workflow Provenance | `cain_a75_engines/creativeprov/engine.py` | Creative provenance must chain hashed step inputs to parent outputs, licence every asset, consent likenesses and keep edits reversible. |
| CAIN-A75-042 | **CAIN NightLease** — Background Agent Lease Review | `cain_a75_engines/backgroundlease/engine.py` | A background creative lease must stay in quota and schedule, pause on repeated failure, and publish only with independent approval. |
| CAIN-A75-043 | **CAIN BuildSim** — Physical Schedule Assurance Review | `cain_a75_engines/constructionschedule/engine.py` | A construction schedule must cover every task, honor precedence and cure gaps, cover permits, and finish by the deadline. |
| CAIN-A75-044 | **CAIN ClauseProof** — Contract Evidence Review | `cain_a75_engines/contractevidence/engine.py` | A change order must foot to its item arithmetic, evidence every item with signed hashes, and carry independent role approvals within the overage cap. |
| CAIN-A75-045 | **CAIN ApprovalGate** — Approval-Gated Remediation Review | `cain_a75_engines/remediationgate/engine.py` | A remediation must cite hashed telemetry, bind human approval to the exact action digest, target and expiry, run once and verify its effect. |
| CAIN-A75-046 | **CAIN OntoPolicy** — Ontology & Policy Review | `cain_a75_engines/ontologypolicy/engine.py` | Every ontology version must hash and chain, regulated changes need independent review, and decisions bind to the version in effect and are re-evaluated after change. |
| CAIN-A75-047 | **CAIN CommerceScope** — Commerce Protocol Authority Review | `cain_a75_engines/commerceauthority/engine.py` | Each commerce phase holds only its own scopes, the mandate stays in checkout within its limits, handoffs are hash-bound and refunds never exceed payments. |
| CAIN-A75-048 | **CAIN CheckoutLease** — Agent Checkout Mandate Review | `cain_a75_engines/checkoutmandate/engine.py` | A brokered checkout log is recomputed: tokens must be single-use and bound to origin, amount and cart, and no card number may ever be visible to the agent. |
| CAIN-A75-049 | **CAIN WebToolScan** — Web Tool Definition Review | `cain_a75_engines/webtool/engine.py` | A checkout tool definition is scanned for injection and schema risk. |
| CAIN-A75-050 | **CAIN RiskMesh** — Agent Interaction Risk Review | `cain_a75_engines/agentrisk/engine.py` | A detected agent is allowed only with a valid mandate; a high trust score never replaces it and a mandate never bypasses a fraud hold. |
| CAIN-A75-051 | **CAIN IdentitySeal** — Agent Identity Review | `cain_a75_engines/agentidentity/engine.py` | An agent identity needs an accountable human, an attenuating delegation chain and attested runtime; trust decays with stale evidence and registration alone never trusts. |
| CAIN-A75-052 | **CAIN A2ASeal** — Agent-to-Agent Deal Review | `cain_a75_engines/a2adeal/engine.py` | A deal two agents agree on settles only inside both principals' mandates, from a chained on-book negotiation, with no self-dealing or shared-operator collusion. |
| CAIN-A75-053 | **CAIN ConsumerScope** — Consumer Agent Authority Review | `cain_a75_engines/consumeragent/engine.py` | Each consumer service gets its own delegated grant; every booking carries a bound receipt, a cancellation path and the accountable user. |
| CAIN-A75-054 | **CAIN TraceBench** — Deployment Trace Evaluation | `cain_a75_engines/tracebench/engine.py` | A trace-derived suite needs consent and tenant approval, no leftover secrets or personal data, a frozen hash the agent cannot edit, and honest run deltas. |
| CAIN-A75-055 | **CAIN MemoryBench** — Memory Evaluation Review | `cain_a75_engines/memeval/engine.py` | A memory evaluation scores recall, scope, freshness and authority per probe; a recall into the wrong tenant or purpose is a failure, never a hit. |
| CAIN-A75-056 | **CAIN BenchProof** — Benchmark Evidence Review | `cain_a75_engines/benchevidence/engine.py` | A benchmark score is evidence only with its record: hashed tasks and inputs, model and decoding, an independent grader, every result, and the failures published. |
| CAIN-A75-057 | **CAIN RefusalProof** — Commerce Refusal Review | `cain_a75_engines/commercerefusal/engine.py` | Authorized purchase allowed; look-alike, over-limit and gift card denied. |
| CAIN-A75-058 | **CAIN FrameworkBench** — Framework Evaluation Review | `cain_a75_engines/frameworkeval/engine.py` | A framework comparison needs a frozen independent harness, pinned model and tools, full repeated coverage, honest variance, and a leader outside the noise. |
| CAIN-A75-059 | **CAIN BrowserGate** — Browser Agent Control Review | `cain_a75_engines/browserbatch/engine.py` | Reversible browser preparation may batch; every irreversible action stands alone behind its own decision, bound to the page state it saw. |
| CAIN-A75-060 | **CAIN LabGate** — Research Toolchain Review | `cain_a75_engines/researchtool/engine.py` | Search and extract allowed; a shell command outside the allowlist refused. |
| CAIN-A75-061 | **CAIN DomainScope** — Domain Model Authority Review | `cain_a75_engines/domainmodel/engine.py` | A domain model proposes; authority decides from tenant, role, record sensitivity, delegation, consequence and approval, never from model confidence. |
| CAIN-A75-062 | **CAIN LocalCage** — Local Agent Containment Review | `cain_a75_engines/localagent/engine.py` | A local coding agent stays in a scoped sandbox: no inherited secrets, allowlisted tools, contained network, and a chained local record. |
| CAIN-A75-063 | **CAIN ChatApprove** — Chat Approval Review | `cain_a75_engines/chatapproval/engine.py` | A chat approval binds to the exact action digest, a verified independent approver and a single use; a changed parameter is a different action. |
| CAIN-A75-064 | **CAIN AgentAtlas** — Agent Inventory Review | `cain_a75_engines/agentinventory/engine.py` | Every agent joins an active owner, tools, data scope, authority and budget; unregistered agents are denied by default and every dollar is attributed. |
| CAIN-A75-065 | **CAIN MobileSeal** — Mobile Data Boundary Review | `cain_a75_engines/mobileboundary/engine.py` | Work and personal data stay apart at the data layer: tagged items, tag-filtered context, and every share, paste, capture and accessibility crossing re-decided. |
| CAIN-A75-066 | **CAIN ErrandGate** — Browser Errand Review | `cain_a75_engines/errand/engine.py` | An errand runs inside bounds a human declared first; every purchase, booking or binding term pauses for a confirmation of the exact amount. |
| CAIN-A75-067 | **CAIN CampaignScope** — Campaign Authority Review | `cain_a75_engines/campaign/engine.py` | Campaign authority is aggregated across every agent and call: split buys, daily caps and the budget are enforced as one trajectory, with a pause at exhaustion. |
| CAIN-A75-068 | **CAIN ThirdPartySeal** — Third-Party Agent Review | `cain_a75_engines/byoagent/engine.py` | A customer's agent is an untrusted workload: scoped credentials, typed tools, a spend mandate and platform-side evidence that never relies on the customer's log. |
| CAIN-A75-069 | **CAIN InteropSeal** — Interop Authority Review | `cain_a75_engines/interop/engine.py` | Two protocol-compliant agents settle only what both principals' mandates allow; authority claimed inside a message is ignored. |
| CAIN-A75-070 | **CAIN BrandScope** — Brand Agent Review | `cain_a75_engines/brandagent/engine.py` | A retailer's agent speaks only inside its mandate: every price, spec and promise equals its cited source, and anything else is refused. |
| CAIN-A75-071 | **CAIN ProactiveLease** — Proactive Agent Lease Review | `cain_a75_engines/proactive/engine.py` | A proactive assistant may propose anything inside its lease, but executes unattended only what the lease allows; anything new needs a fresh grant. |
| CAIN-A75-072 | **CAIN WorkflowSeal** — Saved Workflow Review | `cain_a75_engines/savedworkflow/engine.py` | A saved workflow's static capabilities are listed before reuse. |
| CAIN-A75-073 | **CAIN PlantWise** — Industrial Knowledge Review | `cain_a75_engines/procedure/engine.py` | A procedure agent retrieves the current revision verbatim and keeps every triggered safety exception; it never rewrites steps or invents exceptions. |
| CAIN-A75-074 | **CAIN MobileScale** — Mobile Expansion Review | `cain_a75_engines/mobileexpansion/engine.py` | One action-layer policy across every market: decisions from identity, role, locale, device and residency, re-tested per app version, with portable evidence. |
| CAIN-A75-075 | **CAIN DelegationMeter** — Delegation Measurement Review | `cain_a75_engines/delegation/engine.py` | Delegation is measured per unit: authority, observed duration, reviewed result and rework; estimated effort never passes for time saved. |

`python3 -m cain_agentic_products.cli selftest` runs all 75 and verifies each SHA-256 manifest. It reports
`75/75` on this build.

## 4. The 75 SKUs

The table is generated from the catalog. Price is a proposal, not an invoice. Stream is the operator
playbook's ten-stream number (1 fabrication audit, 2 AI/MCP security review, 3 trust desk, 4 evidence
pack, 5 fix+prove, 6 metered API, 7 SaaS, 8 OEM, 9 bounty, 10 benchmark).

| SKU | # | Product / service | Kind | Status | Price (proposal) | Stream |
|---|---:|---|---|---|---|---:|
| [CAIN-A75-001](/agentic-products/CAIN-A75-001) | 1 | **CAIN LongProof** — Long-Run Engineering Attestation | Assessment | DELIVERABLE | $3,500 per run audit; $1,500–$6,000 fixed audits | 1 |
| [CAIN-A75-002](/agentic-products/CAIN-A75-002) | 2 | **CAIN PhysiProof** — Physical Autonomy Assurance Review | Assessment | DELIVERABLE | $7,500–$15,000 per engagement | 2 |
| [CAIN-A75-003](/agentic-products/CAIN-A75-003) | 3 | **CAIN LoopTrace** — Discovery Loop Evidence Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-004](/agentic-products/CAIN-A75-004) | 4 | **CAIN CarryProof** — Proof-Carrying Change Review | Assessment | DELIVERABLE | $5,000–$15,000 per proof review | 5 |
| [CAIN-A75-005](/agentic-products/CAIN-A75-005) | 5 | **CAIN OriginTrace** — Research Provenance Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-006](/agentic-products/CAIN-A75-006) | 6 | **CAIN SwarmLease** — Swarm Delegation Audit | Assessment | DELIVERABLE | $3,500–$7,500 per audit | 2 |
| [CAIN-A75-007](/agentic-products/CAIN-A75-007) | 7 | **CAIN TwinSim** — Physical Action Twin Review | Assessment | DELIVERABLE | $7,500–$15,000 per engagement | 2 |
| [CAIN-A75-008](/agentic-products/CAIN-A75-008) | 8 | **CAIN RobotGate** — Robotics Release Gate Review | Assessment | DELIVERABLE | $7,500–$15,000 per review | 2 |
| [CAIN-A75-009](/agentic-products/CAIN-A75-009) | 9 | **CAIN LabDelta** — Autonomous R&D Change Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-010](/agentic-products/CAIN-A75-010) | 10 | **CAIN FailForward** — Failure-Driven Improvement Audit | Assessment | DELIVERABLE | $3,500–$7,500 per audit | 9 |
| [CAIN-A75-011](/agentic-products/CAIN-A75-011) | 11 | **CAIN FormProof** — Formal Artifact Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-012](/agentic-products/CAIN-A75-012) | 12 | **CAIN BindProof** — Research Evidence Review | Assessment | DELIVERABLE | Advisory engagement from $10,000 | 2 |
| [CAIN-A75-013](/agentic-products/CAIN-A75-013) | 13 | **CAIN ModelMesh** — Multi-Model Orchestration Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-014](/agentic-products/CAIN-A75-014) | 14 | **CAIN MemorySeal** — Memory Authority Audit | Assessment | DELIVERABLE | $2,500 per audit; pilot from $5,000 | 2 |
| [CAIN-A75-015](/agentic-products/CAIN-A75-015) | 15 | **CAIN ContextSeal** — Context Integrity Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-016](/agentic-products/CAIN-A75-016) | 16 | **CAIN DreamGuard** — Memory Consolidation Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-017](/agentic-products/CAIN-A75-017) | 17 | **CAIN SkillSeal** — Portable Skill Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 8 |
| [CAIN-A75-018](/agentic-products/CAIN-A75-018) | 18 | **CAIN FleetGovern** — Enterprise Agent Governance Review | Assessment | DELIVERABLE | $5,000–$12,000 per review; appliance from $50k/yr | 2 |
| [CAIN-A75-019](/agentic-products/CAIN-A75-019) | 19 | **CAIN RuntimeCage** — Runtime Containment Audit | Retainer | DELIVERABLE | $2,500–$5,000 per audit; $1,500–$4,000/month retainer | 3 |
| [CAIN-A75-020](/agentic-products/CAIN-A75-020) | 20 | **CAIN KernelCage** — OS Containment Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-021](/agentic-products/CAIN-A75-021) | 21 | **CAIN CredSeal** — Agent Credential Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-022](/agentic-products/CAIN-A75-022) | 22 | **CAIN WalletLease** — Agent Wallet Mandate Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-023](/agentic-products/CAIN-A75-023) | 23 | **CAIN ProofPatch** — Vulnerability-to-Patch Proof | Fix + Prove | DELIVERABLE | $2,500–$5,000 per engagement | 5 |
| [CAIN-A75-024](/agentic-products/CAIN-A75-024) | 24 | **CAIN CodeGate** — Coding-Agent Action Gate | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-025](/agentic-products/CAIN-A75-025) | 25 | **CAIN FleetForge** — Fleet Governance Design Review | Assessment | DELIVERABLE | Advisory from $10,000 | 2 |
| [CAIN-A75-026](/agentic-products/CAIN-A75-026) | 26 | **CAIN WORMSeal** — Signed Deliverable Pack | Evidence Pack | DELIVERABLE | $2,000–$10,000 per pack | 4 |
| [CAIN-A75-027](/agentic-products/CAIN-A75-027) | 27 | **CAIN AgentLease** — Agent Lease Review | Retainer | DELIVERABLE | $3,500–$7,500 per review | 3 |
| [CAIN-A75-028](/agentic-products/CAIN-A75-028) | 28 | **CAIN MobileGate** — Mobile Agent Action Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-029](/agentic-products/CAIN-A75-029) | 29 | **CAIN PersonaScope** — Personal Context Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-030](/agentic-products/CAIN-A75-030) | 30 | **CAIN ConnectGuard** — Business-System Connector Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-031](/agentic-products/CAIN-A75-031) | 31 | **CAIN GraphScope** — Context Graph Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-032](/agentic-products/CAIN-A75-032) | 32 | **CAIN RetrieveTrace** — Research Retrieval Provenance | Assessment | DELIVERABLE | Advisory from $7,500 | 2 |
| [CAIN-A75-033](/agentic-products/CAIN-A75-033) | 33 | **CAIN ClinicGate** — Clinical Tool Boundary Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-034](/agentic-products/CAIN-A75-034) | 34 | **CAIN RegEvidence** — Regulated Workflow Evidence Review | Evidence Pack | DELIVERABLE | $7,500–$15,000 per engagement | 4 |
| [CAIN-A75-035](/agentic-products/CAIN-A75-035) | 35 | **CAIN LiveGate** — Real-Time Agent Gate Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-036](/agentic-products/CAIN-A75-036) | 36 | **CAIN ThreatTrace** — Threat Investigation Evidence Review | Evidence Pack | DELIVERABLE | $2,500–$5,000 per review | 4 |
| [CAIN-A75-037](/agentic-products/CAIN-A75-037) | 37 | **CAIN ExecGovern** — Enterprise Execution Governance | Assessment | DELIVERABLE | $5,000–$12,000 per review; appliance from $50k/yr | 2 |
| [CAIN-A75-038](/agentic-products/CAIN-A75-038) | 38 | **CAIN ParallelScope** — Parallel Agent Run Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 5 |
| [CAIN-A75-039](/agentic-products/CAIN-A75-039) | 39 | **CAIN FastLane** — Fast-Path Authority Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-040](/agentic-products/CAIN-A75-040) | 40 | **CAIN StudioGate** — Creative Tool Boundary Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-041](/agentic-products/CAIN-A75-041) | 41 | **CAIN CreativeTrace** — Creative Workflow Provenance | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-042](/agentic-products/CAIN-A75-042) | 42 | **CAIN NightLease** — Background Agent Lease Review | Retainer | DELIVERABLE | $3,500–$7,500 per review | 3 |
| [CAIN-A75-043](/agentic-products/CAIN-A75-043) | 43 | **CAIN BuildSim** — Physical Schedule Assurance Review | Assessment | DELIVERABLE | Advisory from $10,000 | 2 |
| [CAIN-A75-044](/agentic-products/CAIN-A75-044) | 44 | **CAIN ClauseProof** — Contract Evidence Review | Evidence Pack | DELIVERABLE | $7,500–$15,000 per engagement | 4 |
| [CAIN-A75-045](/agentic-products/CAIN-A75-045) | 45 | **CAIN ApprovalGate** — Approval-Gated Remediation Review | Retainer | DELIVERABLE | $2,500–$5,000 per review | 3 |
| [CAIN-A75-046](/agentic-products/CAIN-A75-046) | 46 | **CAIN OntoPolicy** — Ontology & Policy Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-047](/agentic-products/CAIN-A75-047) | 47 | **CAIN CommerceScope** — Commerce Protocol Authority Review | Assessment | DELIVERABLE | Advisory from $10,000 | 2 |
| [CAIN-A75-048](/agentic-products/CAIN-A75-048) | 48 | **CAIN CheckoutLease** — Agent Checkout Mandate Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-049](/agentic-products/CAIN-A75-049) | 49 | **CAIN WebToolScan** — Web Tool Definition Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 5 |
| [CAIN-A75-050](/agentic-products/CAIN-A75-050) | 50 | **CAIN RiskMesh** — Agent Interaction Risk Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-051](/agentic-products/CAIN-A75-051) | 51 | **CAIN IdentitySeal** — Agent Identity Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-052](/agentic-products/CAIN-A75-052) | 52 | **CAIN A2ASeal** — Agent-to-Agent Deal Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-053](/agentic-products/CAIN-A75-053) | 53 | **CAIN ConsumerScope** — Consumer Agent Authority Review | Assessment | DELIVERABLE | Advisory from $10,000 | 2 |
| [CAIN-A75-054](/agentic-products/CAIN-A75-054) | 54 | **CAIN TraceBench** — Deployment Trace Evaluation | Evaluation | DELIVERABLE | $3,500–$7,500 per audit | 10 |
| [CAIN-A75-055](/agentic-products/CAIN-A75-055) | 55 | **CAIN MemoryBench** — Memory Evaluation Review | Assessment | DELIVERABLE | $3,500–$7,500 per evaluation review | 2 |
| [CAIN-A75-056](/agentic-products/CAIN-A75-056) | 56 | **CAIN BenchProof** — Benchmark Evidence Review | Evaluation | DELIVERABLE | $2,500–$5,000 per review | 10 |
| [CAIN-A75-057](/agentic-products/CAIN-A75-057) | 57 | **CAIN RefusalProof** — Commerce Refusal Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-058](/agentic-products/CAIN-A75-058) | 58 | **CAIN FrameworkBench** — Framework Evaluation Review | Evaluation | DELIVERABLE | $5,000–$12,000 per study | 10 |
| [CAIN-A75-059](/agentic-products/CAIN-A75-059) | 59 | **CAIN BrowserGate** — Browser Agent Control Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-060](/agentic-products/CAIN-A75-060) | 60 | **CAIN LabGate** — Research Toolchain Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-061](/agentic-products/CAIN-A75-061) | 61 | **CAIN DomainScope** — Domain Model Authority Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 8 |
| [CAIN-A75-062](/agentic-products/CAIN-A75-062) | 62 | **CAIN LocalCage** — Local Agent Containment Review | Assessment | DELIVERABLE | $3,500–$7,500 per review | 2 |
| [CAIN-A75-063](/agentic-products/CAIN-A75-063) | 63 | **CAIN ChatApprove** — Chat Approval Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-064](/agentic-products/CAIN-A75-064) | 64 | **CAIN AgentAtlas** — Agent Inventory Review | Retainer | DELIVERABLE | $5,000–$12,000 per review | 3 |
| [CAIN-A75-065](/agentic-products/CAIN-A75-065) | 65 | **CAIN MobileSeal** — Mobile Data Boundary Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-066](/agentic-products/CAIN-A75-066) | 66 | **CAIN ErrandGate** — Browser Errand Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-067](/agentic-products/CAIN-A75-067) | 67 | **CAIN CampaignScope** — Campaign Authority Review | Assessment | DELIVERABLE | Advisory from $10,000 | 8 |
| [CAIN-A75-068](/agentic-products/CAIN-A75-068) | 68 | **CAIN ThirdPartySeal** — Third-Party Agent Review | Assessment | DELIVERABLE | Advisory from $10,000 | 8 |
| [CAIN-A75-069](/agentic-products/CAIN-A75-069) | 69 | **CAIN InteropSeal** — Interop Authority Review | Assessment | DELIVERABLE | Advisory from $10,000 | 2 |
| [CAIN-A75-070](/agentic-products/CAIN-A75-070) | 70 | **CAIN BrandScope** — Brand Agent Review | Assessment | DELIVERABLE | Advisory from $7,500 | 2 |
| [CAIN-A75-071](/agentic-products/CAIN-A75-071) | 71 | **CAIN ProactiveLease** — Proactive Agent Lease Review | Retainer | DELIVERABLE | $3,500–$7,500 per review | 3 |
| [CAIN-A75-072](/agentic-products/CAIN-A75-072) | 72 | **CAIN WorkflowSeal** — Saved Workflow Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 2 |
| [CAIN-A75-073](/agentic-products/CAIN-A75-073) | 73 | **CAIN PlantWise** — Industrial Knowledge Review | Assessment | DELIVERABLE | Advisory from $10,000 | 2 |
| [CAIN-A75-074](/agentic-products/CAIN-A75-074) | 74 | **CAIN MobileScale** — Mobile Expansion Review | Assessment | DELIVERABLE | $5,000–$12,000 per review | 2 |
| [CAIN-A75-075](/agentic-products/CAIN-A75-075) | 75 | **CAIN DelegationMeter** — Delegation Measurement Review | Assessment | DELIVERABLE | $2,500–$5,000 per review | 4 |

## 5. Seven product lines and who buys them

| Line | Promise | Buyer | Entry offer |
|---|---|---|---|
| Code & Proof (12) | Prove the fix, not just the diff. | Platform engineering, AI coding-tool vendors, security engineering | Fabrication audit or long-run engineering attestation |
| Memory & Context (8) | Memory that cannot launder authority. | Agent-platform teams, enterprise AI governance, regulated data owners | Memory authority audit; hosted memory-sanitisation pilot |
| Identity & Authority (13) | Every agent, every delegation, every boundary. | CISO, IAM, platform security, agent-tool vendors | Agent authority review; MCP/A2A boundary review |
| Commerce & Payments (13) | Delegated spending with a ceiling and a receipt. | Fintech, commerce platforms, marketplaces, treasury teams | Payment-mandate review; browser-agent checkout review |
| Physical & Lab (9) | A validity check between the plan and the machine. | Lab automation, robotics, industrial operations, construction technology | Physical-action assurance review (advisory, simulation-first) |
| Swarm & Multi-Agent (5) | Delegation you can follow across every hop. | Agent orchestrator vendors, research labs, enterprise platform teams | Swarm delegation audit; collusion and drift review |
| Runtime Containment & Evidence (15) | Contain first, then prove what happened. | SOC, incident response, compliance, enterprise IT | Runtime containment review; signed evidence pack |

## 6. First 90 days: sell only what is demonstrable

The operator playbook forbids running more than three streams at once. This catalog does not change that.
In months 1–3, sell **Streams 1, 2 and 9 only**, led by the engine-backed SKUs.

### Week 1–2: the five easiest paid conversations

| Priority | SKU | Why it sells now | Ask |
|---:|---|---|---|
| 1 | CAIN-A75-023 | MCP tool poisoning is visible and the scanner is deterministic. | $2,500 scan + written findings |
| 2 | CAIN-A75-014 | Memory poisoning is a named 2026 problem; the sanitizer is real. | $2,500 memory authority audit |
| 3 | CAIN-A75-030 | Every enterprise has a connector; the proxy refusal is demonstrable. | $2,500 connector boundary review |
| 4 | CAIN-A75-022 | Payment mandates are a live buyer problem; refusal is demonstrable. | $3,500 mandate review |
| 5 | CAIN-A75-057 | “Know when not to buy” is the trust wedge in commerce. | $2,500 refusal review |

### Week 3–4: attach proof to every audit

Sell **CAIN-A75-026** ($2,000–$10,000) with any audit where the buyer needs a package their own reviewer
can verify. The manifest is unsigned; say so. If the buyer needs a signed record, scope KEYSTONE separately
and do not pretend this package is it.

### Month 2–3: the higher-value pilots

**CAIN-A75-001** (long-run engineering attestation), **CAIN-A75-021** (credential review),
**CAIN-A75-017/072** (skill review), **CAIN-A75-033/040/049/060** (tool-boundary reviews).
Each is a PILOT or DELIVERABLE; none requires a certification or a vendor partnership.

### Do not sell yet

- **Retainers** (19, 27, 42, 45, 64, 71): gate on three referenced audits.
- **Evidence packs at enterprise scale** (34, 44): gate on two named case studies.
- **OEM/licensing** (61, 67, 68): gate on two named case studies and a written support boundary.
- **Any DESIGN SKU** as a control. Sell it as a design engagement only.

### Illustrative arithmetic (not a forecast)

Two paid audits a week at a $2,500 average is $5,000/week, about $260,000/year if sustained. Add one
$5,000 evidence pack a month and the illustrative run rate is about $320,000/year. This is arithmetic on
proposed prices, **not** a projection, not ARR, and not a customer count. Revenue remains founder-attested
and small until a processor record exists.

## 7. Delivery SOP (one page per engagement)

1. **Qualify** — the buyer names one system, one sample and one decision they must defend.
2. **Scope** — pick the SKU; send the one-page SOW with inputs, outputs, exclusions and price.
3. **Intake** — collect the sample. Refuse secrets and production credentials; ask for redacted copies.
4. **Run** — `python3 -m cain_agentic_products.cli deliver <SKU> --out work/<client>/<SKU>`.
5. **Review** — a human reads `report.md`. If the engine result is weak or ambiguous, say so.
6. **Verify** — `manifest.json` must verify before anything is sent.
7. **Package** — `report.md`, `findings.json`, `manifest.json`. State that the manifest is unsigned.
8. **Send** — one email, one link, one limitation paragraph. No certification language.
9. **Debrief** — offer the next SKU only if it follows from the finding.
10. **Record** — log the run locally; do not publish a customer result without written permission.

## 8. Pricing rules

- **Published band is the floor.** Discount only for a written multi-SKU scope, never for speed.
- **Samples are free to scope, not free to assess.** The paid unit starts when the sample is accepted.
- **No success fee on a DENY.** We are paid for the assessment, not for a finding.
- **No certification markup.** There is no certification to sell.
- **Retainers require a named reviewer and a response window**; otherwise sell a second audit.
- **Bounty work is separate** (Stream 9) and is not a product SKU; do not bundle it into an audit price.

## 9. Engineering map

| Engine | Module | Used by |
|---|---|---|
| a2a_deal | `cain_a75_engines/a2adeal/engine.py` | 052 |
| agent_identity | `cain_a75_engines/agentidentity/engine.py` | 051 |
| agent_inventory | `cain_a75_engines/agentinventory/engine.py` | 064 |
| agent_lease | `cain_a75_engines/agentlease/engine.py` | 027 |
| agent_risk | `cain_a75_engines/agentrisk/engine.py` | 050 |
| background_lease | `cain_a75_engines/backgroundlease/engine.py` | 042 |
| bench_evidence | `cain_a75_engines/benchevidence/engine.py` | 056 |
| binder_evidence | `cain_a75_engines/binderevidence/engine.py` | 012 |
| business_boundary | `cain_a75_engines/bizconnector/engine.py` | 030 |
| brand_agent | `cain_a75_engines/brandagent/engine.py` | 070 |
| browser_batch | `cain_a75_engines/browserbatch/engine.py` | 059 |
| byo_agent | `cain_a75_engines/byoagent/engine.py` | 068 |
| campaign_authority | `cain_a75_engines/campaign/engine.py` | 067 |
| chat_approval | `cain_a75_engines/chatapproval/engine.py` | 063 |
| checkout_mandate | `cain_a75_engines/checkoutmandate/engine.py` | 048 |
| clinical_tool_review | `cain_a75_engines/clinictool/engine.py` | 033 |
| coding_gate | `cain_a75_engines/codinggate/engine.py` | 024 |
| commerce_authority | `cain_a75_engines/commerceauthority/engine.py` | 047 |
| commerce_refusal | `cain_a75_engines/commercerefusal/engine.py` | 057 |
| construction_schedule | `cain_a75_engines/constructionschedule/engine.py` | 043 |
| consumer_agent | `cain_a75_engines/consumeragent/engine.py` | 053 |
| context_compaction | `cain_a75_engines/contextcompaction/engine.py` | 015 |
| context_graph | `cain_a75_engines/contextgraph/engine.py` | 031 |
| contract_evidence | `cain_a75_engines/contractevidence/engine.py` | 044 |
| creative_provenance | `cain_a75_engines/creativeprov/engine.py` | 041 |
| creative_boundary | `cain_a75_engines/creativetool/engine.py` | 040 |
| JIT credentials | `cain_a75_engines/credentialreview/engine.py` | 021 |
| delegation_measure | `cain_a75_engines/delegation/engine.py` | 075 |
| Discovery loop | `cain_a75_engines/discoveryloop/engine.py` | 003 |
| domain_model | `cain_a75_engines/domainmodel/engine.py` | 061 |
| enterprise_governance | `cain_a75_engines/enterprisegov/engine.py` | 018 |
| browser_errand | `cain_a75_engines/errand/engine.py` | 066 |
| execution_governance | `cain_a75_engines/executiongov/engine.py` | 037 |
| failure_fix | `cain_a75_engines/failurefix/engine.py` | 010 |
| fast_path_authority | `cain_a75_engines/fastpath/engine.py` | 039 |
| fleet_design | `cain_a75_engines/fleetdesign/engine.py` | 025 |
| formal_artifact | `cain_a75_engines/formalartifact/engine.py` | 011 |
| framework_eval | `cain_a75_engines/frameworkeval/engine.py` | 058 |
| interop_authority | `cain_a75_engines/interop/engine.py` | 069 |
| Lab preflight | `cain_a75_engines/labpreflight/engine.py` | 002 |
| local_agent | `cain_a75_engines/localagent/engine.py` | 062 |
| Long-run attestation | `cain_a75_engines/longrun/engine.py` | 001 |
| memory_eval | `cain_a75_engines/memeval/engine.py` | 055 |
| Memory authority | `cain_a75_engines/memoryauthority/engine.py` | 014 |
| memory_consolidation | `cain_a75_engines/memoryconsolidation/engine.py` | 016 |
| mobile_boundary | `cain_a75_engines/mobileboundary/engine.py` | 065 |
| mobile_expansion | `cain_a75_engines/mobileexpansion/engine.py` | 074 |
| mobile_gate | `cain_a75_engines/mobilegate/engine.py` | 028 |
| model_orchestration | `cain_a75_engines/modelorchestration/engine.py` | 013 |
| ontology_policy | `cain_a75_engines/ontologypolicy/engine.py` | 046 |
| os_containment | `cain_a75_engines/oscontainment/engine.py` | 020 |
| parallel_runs | `cain_a75_engines/parallelruns/engine.py` | 038 |
| personal_context | `cain_a75_engines/personalcontext/engine.py` | 029 |
| Physical action twin | `cain_a75_engines/physicaltwin/engine.py` | 007 |
| proactive_lease | `cain_a75_engines/proactive/engine.py` | 071 |
| industrial_knowledge | `cain_a75_engines/procedure/engine.py` | 073 |
| Proof review | `cain_a75_engines/proofreview/engine.py` | 004 |
| realtime_gate | `cain_a75_engines/realtimegate/engine.py` | 035 |
| regulated_evidence | `cain_a75_engines/regulatedevidence/engine.py` | 034 |
| remediation_gate | `cain_a75_engines/remediationgate/engine.py` | 045 |
| Research provenance | `cain_a75_engines/researchgraph/engine.py` | 005 |
| research_boundary | `cain_a75_engines/researchtool/engine.py` | 060 |
| retrieval_provenance | `cain_a75_engines/retrievalprov/engine.py` | 032 |
| Autonomous R&D change | `cain_a75_engines/rndchange/engine.py` | 009 |
| Robotics release gate | `cain_a75_engines/roboticsgate/engine.py` | 008 |
| runtime_containment | `cain_a75_engines/runtimecontainment/engine.py` | 019 |
| saved_workflow | `cain_a75_engines/savedworkflow/engine.py` | 072 |
| Skill static analysis | `cain_a75_engines/skillreview/engine.py` | 017 |
| swarm_delegation | `cain_a75_engines/swarmdelegation/engine.py` | 006 |
| threat_evidence | `cain_a75_engines/threatevidence/engine.py` | 036 |
| trace_bench | `cain_a75_engines/tracebench/engine.py` | 054 |
| vuln_patch | `cain_a75_engines/vulnpatch/engine.py` | 023 |
| Payment mandate | `cain_a75_engines/walletmandate/engine.py` | 022 |
| web_tool_review | `cain_a75_engines/webtool/engine.py` | 049 |
| WORM evidence | `cain_a75_engines/wormevidence/engine.py` | 026 |

Each artifact carries the engine's method and limits. The manifest is a local integrity record: it detects a
changed file, not who produced it. Engine-backed SKUs whose engine signs its own run also ship
`verify_offline.py`, which imports no CAIN code.

### Where the Byzantine cluster fits

CAIN-42's live fabric is a Byzantine cluster (`cain-mr-02`, N=3f+1, Q=2f+1). The cluster **co-signs evidence
hashes; it never authorizes an action**. These 75 sample deliveries do **not** call the cluster: a local
SHA-256 manifest needs no quorum and must not be described as one.

An anchored evidence offer is a separate scope: submit the artifact digest to the cluster, receive a
quorum receipt bound to that digest, and verify the receipt independently. That is a different product with
a different price and a different claim. Do not silently upgrade a local manifest into a quorum-certified
record. The public cluster status is at `/api/v1/live-cluster/status`.

## 10. How to add a DELIVERABLE SKU

1. Add the rank to `ENGINE_BY_RANK` in `cain_agentic_products/catalog.py`.
2. Add a profile mapping in `engines.run()`.
3. Implement the engine call if it does not exist; return `engine`, `module`, `profile`, `scenarios`,
   `summary`, `limits`.
4. Run `python3 -m cain_agentic_products.cli selftest`.
5. Regenerate this document and the artifact JSON.
6. Add a test that proves the artifact and the limits. Never mark DELIVERABLE without a passing selftest.

## 11. What is not claimed

- No customer, revenue, ARR, partnership, endorsement or vendor integration.
- No patent, third-party audit, SOC 2, ISO certification or regulatory approval.
- No production assessment from a sample run.
- No signed attestation from the manifest.
- Several adjacent CAIN-42 engines remain prototypes; the status labels say which.
- Built by a **three-person team**. Never describe this as a one-person effort.
