# CAIN-42 → Governed L5 Agent

**Strategy for evolving CAIN-42 from a trust-enforcement runtime into a Level-5 governed autonomous agent**

| Field | Value |
|---|---|
| Version | 1.0 |
| Date | 2026-09-28 |
| Status | **PROPOSED — nothing in this document is implemented yet** |
| Owner | CAIN project owner (approval required before any architectural change) |
| Canonical doctrine | [`CAIN-7-MOATS.md`](../architecture/CAIN-7-MOATS.md) — moats are extended, never invented |
| Current position | `CAIN42_TRUTH_REGISTRY.json` → `PRE_PRODUCTION`, enforcement live, agent runtime is a library |
| Scope | Evolve the **agent** (the thing that plans and acts), while the **authority boundary** (the thing that authorizes) stays exactly where it is |
| Non-goal | This document does **not** authorize unbounded autonomy, remove the human/multi-party gate, or create a new moat |

---

## 0. Executive summary

The request "evolve CAIN-42 into an L5 agent" is architecturally dangerous if read naively, because
CAIN-42's core doctrine is the opposite of unbounded autonomy:

> **AGENTS PROPOSE. CAIN EVALUATES. AUTHORITY IS EXPLICIT AND QUORUM-CERTIFIED. AN AGENT NEVER HOLDS AUTHORITY.**

The strategy that actually advances CAIN is to redefine **L5 correctly for a governed runtime**:

> **L5 = maximum autonomy of cognition, planning, memory, tool use and self-improvement — with every
> consequential effect still gated by an independently re-verified authority chain, and automatic
> containment the instant authority lapses.**

L5 is **not** "the agent may do anything." L5 is **"the agent may run unattended for long horizons because
the runtime can prove every consequential step was authorized, and can stop on a millisecond's notice."**
CAIN today already enforces that boundary for *scripted* agents on a *live* cluster; it has never
demonstrated it for a *real* LLM agent over a *long horizon* with its *governed fabrics wired in*. That gap
is the whole opportunity, and closing it is the strategy.

The plan has three thrusts:

1. **Make the agent real** — replace scripted identities with authenticated LLM agents (caller↔subject
   binding), and put the six governed fabrics (`cain45/*`) *inside* the hosted hypervisor path as
   **restriction-only** advisors.
2. **Make autonomy durable** — long-horizon continuity, drift detection, autonomous containment/recovery,
   and a soak that actually passes (the 72-hour soak currently **FAILED** at PBFT sequence 4094).
3. **Make it trustworthy** — independent verification, multi-provider/diverse validators, a real root of
   trust, and the enterprise control plane an unattended L5 deployment requires.

Everything is mapped to the **existing seven moats** and existing code. No new moat, no parallel
abstraction, no "L5" label until the machine-checkable exit criteria in §3 are met.

---

## 1. The definition problem, and how we resolve it

The repository does **not** contain one canonical "L5 agent" definition. It contains at least six
partially-overlapping ladders. Naming them is necessary, because "L5" means different things in each.

| Ladder | File | Values | Reality |
|---|---|---|---|
| Product autonomy (clawx) | `clawx/autonomy.py` | 0 OBSERVE_ONLY … 5 CONTINUOUS_AUTONOMOUS_WITH_GOVERNANCE | **Decorative.** Autonomy ≠ authority; proven by `tests/clawx_foundation/test_autonomy_and_risk_are_decorative.py` (level 0 and level 5 get identical verdicts) |
| Autonomy Boundary | `CAIN_18_AUTONOMY_BOUNDARY.json` | 0 OBSERVE_ONLY … 6 PROHIBITED_SELF_AUTHORIZING | Governance modes, enforced by `cain_trust_autonomy_engine_18.py:autonomy_level_for()` |
| Autonomous Control Plane | `platform-gateway/cain_control_plane.py:33` | 0 OBSERVE_ONLY … 5 ROOT_AUTHORITY_REQUIRED | Levels 4 and 5 **fail closed unconditionally**; only one real autonomous action exists |
| Agent security | `cain/substrate/agent_security.py:636` | 0 OBSERVE … 4 VERIFIED_AUTONOMY | MIN-semantics over verified trust dimensions |
| Defensive evolution | `clawx/evolution_engine.py:57` | 0 OBSERVE_ONLY … 5 REQUIRE_EXPLICIT_HUMAN_APPROVAL | Fixed at construction, never self-upgraded |
| Assurance | `clawx/continuous_audit.py:27` | LEVEL_0_UNKNOWN … LEVEL_5_CONTINUOUSLY_VERIFIED | Assurance, not autonomy; L5 needs ≥2 real recorded audit cycles |

**Decision.** This strategy adopts the **clawx product ladder semantics** (`clawx/autonomy.py`) as the
*descriptive* naming, and the **CAIN-18 boundary** as the *enforcement* pattern, and merges them into one
canonical **CAIN-42 Governed Autonomy Ladder** (§3). Crucially, the ladder is defined **by what may be
observed and planned autonomously, and by what authority is required for effects** — never by "how free the
agent is." The ladder is descriptive metadata; the authority decision **never reads it**. That invariant is
already proven for `clawx` and must remain true for CAIN-42.

---

## 2. Doctrine: L5 is not unbounded authority

Two rules govern the entire roadmap.

### Rule 1 — The L5 Governance Invariant

> **No autonomy level, world-model prediction, memory, simulation, tool discovery, learned policy or
> swarm consensus may create, widen, extend or transfer execution authority. Authority is created only by a
> quorum-certified CAIN decision and expires.**

This is the existing `cain45` doctrine ("learning, prediction, memory, simulation, discovery and agent
consensus may change capability but must never create execution authority") extended to the **hosted**
path. It is recorded in `CHANGELOG.md [42.35.0]` and enforced in-process by
`tests/test_cain42_e9_security_invariants.py`; W2 below extends the enforcement to the live gateway.

### Rule 2 — The Five Locks

An L5 claim requires all five locks, each independently verifiable:

| Lock | Property | Today |
|---|---|---|
| **1. Identity** | Every consequential call carries a caller identity cryptographically bound to the subject principal | **NOT IMPLEMENTED** — self-critique: "`/frontier/authorize` trusts caller-supplied agent/session/tenant strings" |
| **2. Authority continuity** | Every effect is preceded by a valid, unexpired, quorum-certified authorization; re-checked before *each* effect | **LIVE for scripted agents** (`cain45-zod-live-2026-09-27`, `e6-live-lease-2026-09-28`, `e7-lease-2026-09-28`) |
| **3. Trajectory continuity + stopping** | Multi-step sessions are hash-chained; drift is detected; a stop can only restrict | **TESTED library only** — `cain45/trajectory.py`, `cain45/stopping.py`, not wired to the hosted path |
| **4. Cognition is advisory** | Prediction, memory, votes, simulation and tool discovery can never become authority | **TESTED library + live refusal demo** (`e8-governance-2026-09-28`, 19/19); not wired live |
| **5. Independent trust** | A third party can reproduce the evidence; trust root and validators are diverse and not one operator/provider | **NOT IMPLEMENTED** — no hardware attestation, one provider (Vultr), no third-party review |

**An L5 claim that lacks any of the five locks is false.** The roadmap is, precisely, the plan to earn all
five.

---

## 3. The CAIN-42 Governed Autonomy Ladder (L0–L5)

Each level is defined by **permitted autonomy** and **required authority**. Exit criteria are
machine-checkable; a level is not claimed until its criteria pass in the **hosted** path with published,
independently reproducible evidence.

| Level | Name | Agent may autonomously… | Authority required | Machine-checkable exit criteria |
|---|---|---|---|---|
| **L0** | Governed Observe | read state, produce analysis | none (no effects) | no write capability in the ZoD; audit log present |
| **L1** | Governed Plan | plan, reason, draft tool calls | none (no effects) | plans recorded as evidence; zero effects |
| **L2** | Governed Propose | propose actions for a human/CAIN to execute | human or CAIN executes | 100% of proposals have a decision record; 0 auto-effects |
| **L3** | Governed Act — Bounded Reversible | execute low-risk reversible actions | short-lived quorum-certified ZoD lease | `e6`/`e7` conditions live (TTL, trust floor, schema, revocation, cascade) — **already demonstrated** |
| **L4** | Governed Act — Multi-step Long-horizon | execute multi-step plans across tools/sessions | continuous leases + budgets + trajectory continuity | 7-day continuous run; drift contained; budget/ancestry charging live; ≥1 real LLM agent |
| **L5** | Governed Self-Improving Autonomy | self-plan, self-tool-discover, propose self-improvement, use world model/memory/swarm, run unattended | every consequential effect still needs re-verified authority | §3.1 L5 exit gate: all five locks, 30-day run, independent verification, no unauthorized effect |

### 3.1 L5 exit gate (the "definition of done")

A CAIN-42 deployment may be labelled **L5 (Governed Self-Improving Autonomy)** only when **all** hold, each
with a published bundle and a clean-room verifier:

1. **L5-A — Real agent.** ≥1 production LLM agent (not scripted) is governed end-to-end, with identity
   attested at instance level.
2. **L5-B — Caller binding.** 100% of consequential API calls authenticate caller→subject; no
   caller-supplied `agent`/`session`/`tenant` string is trusted (self-critique closure).
3. **L5-C — Continuous authority.** Over a ≥30-day unattended run, **zero** effects occur without a valid
   quorum-certified authorization; every lapse (policy, TTL, epoch/membership, budget, revocation, parent
   quarantine) halts the affected path.
4. **L5-D — Advisory cognition proven.** Machine-checked battery proving prediction/memory/vote/simulation/
   discovery cannot raise authority — in the **hosted** path, not only in unit tests.
5. **L5-E — Long-horizon liveness.** A soak ≥30 days with no liveness stall (the 72h soak **FAILED** at
   PBFT sequence 4094; that defect must be fixed and the fix proven at ≥10× duration).
6. **L5-F — Independent verification.** ≥1 external party reproduces ≥1 bundle from a clean room; mutation
   score ≥85% (currently 52.5%); no undisclosed fabrication (E13 fabrication classes closed).
7. **L5-G — Root of trust & diversity.** ≥2 cloud providers, ≥2 distinct validator image digests, a real
   hardware root of trust (TPM/SEV-SNP/TDX) *or* an explicitly labelled PQC-software alternative; measured
   RPO/RTO.
8. **L5-H — Enterprise controls.** Break-glass, RBAC/ABAC, OIDC/SPIFFE workload identity, OpenTelemetry
   `gen_ai`, egress allowlisting.

---

## 4. Honest current position

This is derived from the repository's own artifacts — not from marketing. Status vocabulary is the repo's
own (`VERIFIED` / `BENCHMARKED` / `TESTED` / `SIMULATED` / `UNVERIFIED` / `NOT_IMPLEMENTED` / `FAILED`).

| Capability | Evidence | Status | Level |
|---|---|---|---|
| Live quorum-certified enforcement | `CAIN42_TRUTH_REGISTRY.json` (`mode: enforce`), `/fabric/status` | **VERIFIED** | L3 substrate |
| Two live PBFT clusters (n=4, f=1, q=3) | `cain-mr-01`, `cain-mr-02`; `same_height/state/view: true` | **VERIFIED** | L3 substrate |
| Authority leases & lapse (9+5 conditions) | `e6-live-lease-2026-09-28` (48/48), `e7-lease-2026-09-28` (60/60) | **VERIFIED** | L3 |
| Confined execution (bubblewrap + cgroup v2, seccomp-BPF) | `cain45-zod-live-2026-09-27`, `e7-seccomp-2026-09-28` (8/8) | **VERIFIED** (operator-run) | L3 |
| Governed policy evolution (human + cluster commit) | `e8-governance-2026-09-28` (19/19) | **VERIFIED** | L3–L4 |
| MCPGate boundary (capability token, param binding) | `mcpgate-live-2026-09-27` | **VERIFIED** | L3 |
| Six governed fabrics (trajectory/stopping/swarm/tooling/memory/economics) | `cain45/*.py`, 419 tests, `tests/test_cain42_e9_security_invariants.py` | **TESTED** — *not in hosted path* | L2–L4 (advisory) |
| World model + governed memory | `cain45/world_model.py`, `cain45/memory.py` | **TESTED** — tabular, not neural | L2 |
| Agent hypervisor | `cain45/hypervisor.py` (library, operator-run) | **VERIFIED as library** — not a hosted service | L3 |
| "Agents cannot self-authorize" | claims registry `C42-AGENTS-CANNOT-SELF-AUTHORIZE` | **SIMULATED** (*scripted agents, not LLMs*) | — |
| "1,000 trajectories" | claims registry `C42-1000-TRAJECTORIES` | **SIMULATED** | — |
| Caller↔subject authentication | `CAIN42_SELF_CRITIQUE.json` | **NOT_IMPLEMENTED** | blocks L4/L5 |
| Long-horizon autonomy | `CAIN42_E14_LONG_HORIZON.json` (1,000 sessions in seconds) | **SIMULATED** | blocks L4/L5 |
| 72h PBFT soak | claims registry `C42-SOAK-72H` | **FAILED** (stalled at seq 4094) | blocks L4/L5 |
| Hardware attestation | claims registry `C42-HARDWARE-ATTESTATION` | **NOT_IMPLEMENTED** | blocks L5-G |
| Multi-provider | claims registry `C42-MULTI-PROVIDER` | **NOT_IMPLEMENTED** (all on Vultr) | blocks L5-G |
| Third-party review | claims registry `C42-THIRD-PARTY-REVIEW` | **NOT_IMPLEMENTED** | blocks L5-F |
| Whole-system readiness | `CAIN42_ENTERPRISE_READINESS_BASELINE.json` | "NOT enterprise / production / pilot ready; **DEVELOPMENT READY**" | — |
| Formal verification | claims registry `C42-INVARIANTS` / `C42-FORMAL-VERIFICATION` | **TESTED** (executable tests / bounded TLA+, not a proof of the Python) | — |
| Epoch-13 build | `CAIN42_E13_INDEPENDENT_AUDIT.md` | **INCOMPLETE**, mutation score **52.5%** | — |

**Bottom line:** CAIN-42 is a genuinely cryptographic, honestly instrumented **L3 enforcement runtime** with
**TESTED** L4/L5 *libraries* that are not wired into the hosted path, and a **scripted** agent. It is not
yet L4, and it is not L5.

---

## 5. Strategic thesis: why governed L5 is the winning wedge

The market splits into two failure modes for autonomous agents:

- **Unsafe autonomy** (most agent frameworks): the agent holds authority, so no one can prove what it was
  allowed to do, and no one can stop it fast.
- **Safe but useless** (classical policy/approval systems): every consequential step needs a human, so
  autonomy collapses to a ticket queue.

CAIN's wedge is the only defensible middle: **maximum autonomy × verifiable authority at machine speed.**
The economic proof of that wedge — and the $1B roadmap's core claim — is that CAIN can *let an L5 agent run
unattended* precisely because it can prove each effect was authorized and contain the instant it is not.
That is worth more than either failure mode, and it is the thing competitors cannot copy without rebuilding
the whole fabric:

1. Quorum-certified, cryptographically verifiable authority (`cain_trust_kernel.py`, PBFT clusters).
2. A temporal authority **lease** that lapses on 14+ real conditions (`cain45/hypervisor.py`).
3. Advisory cognition that is *structurally incapable* of authorizing (`cain45` fabrics + e9 invariants).
4. Tamper-evident, hash-chained, independently reproducible evidence.

The L5 evolution does not change this thesis — it **proves** it at production scale. Every workstream below
is simultaneously a technical milestone and a monetization asset (Managed Cloud, MCPGate appliance,
compliance, insurance underwriting, swarm quarantine).

---

## 6. The seven workstreams

Each workstream states: objective, current gap, what to **extend** (existing files/moats, no new moat),
deliverables, tests/evidence, status target, dependencies. Moats referenced: **M1** Trust State, **M2**
Security-Context Continuity, **M3** Trust Graph, **M4** Provenance/Attestation, **M5** Predictive Trust, **M6**
Adversarial Trust, **M7** Autonomous Control Loop.

### W1 — Real agent + caller↔subject identity (M2, M4)

- **Objective.** Govern a genuine LLM agent, not a script. Bind every consequential API call to an
  authenticated subject.
- **Gap.** `C42-AGENTS-CANNOT-SELF-AUTHORIZE` is SIMULATED; self-critique: caller→subject authentication
  "NOT implemented." No OIDC/OAuth/SAML/workload identity.
- **Extend.** `cain45/identity.py` (add `ServiceIdentity`/`McpServerIdentity` already referenced in its
  docstring but missing), `platform-gateway/identity_engine` (independent identity re-derivation already in
  `cain_trust_kernel.py:evaluate_action`), `cain/frontier/session.py`, `agent-id/`, `cain/mcp_proxy.py`
  principal verification.
- **Deliverables.** (a) OIDC + SPIFFE workload-identity adapters; (b) agent-adapter for a real LLM runtime
  (LangGraph/AutoGen/CrewAI per `cain/`/`sdk/`); (c) instance attestation, no caller-supplied subject
  strings on `/fabric/*` or `/api/v4/kernel/*`.
- **Tests/evidence.** New adversarial suite for subject spoofing; live bundle `e10-identity-<date>` with a
  clean-room verifier; closes the self-critique row.
- **Target.** VERIFIED. **Depends.** none (start first).

### W2 — Wire the governed fabrics into the hosted hypervisor path (M1, M5, M6, M7)

- **Objective.** Move `cain45/trajectory|stopping|memory|world_model|economics|tooling|swarm` from TESTED
  libraries into the **hosted** path as restriction-only advisors, with `authority: NONE` intact.
- **Gap.** Truth registry: fabrics are "TESTED cain45 libraries, not in the hosted enforcement path"; the
  hypervisor imports none of them; only a **simulated** authority observability router is mounted
  (`platform-gateway/routers/authority.py`).
- **Extend.** `cain45/hypervisor.py` (`_gate`, `_reauthorize`), `cain/mcp_proxy.py`
  (`MCPTransparentInterceptor.evaluate_tool_call`), `cain_fabric_gate_42.py`,
  `platform-gateway/routers/authority.py` (replace simulated reads with real ones), `cain45/governance.py`
  (the one fabric already wired).
- **Deliverables.** Advisory fan-in at the boundary: each fabric's findings become **evidence**, and **may
  only add restrictions / force revalidation**, never broaden a verdict. Stopping `combine()` already proves
  minimum-permission; extend it to the boundary.
- **Tests/evidence.** Extend `tests/test_cain42_e9_security_invariants.py` to run against the **live**
  gateway; a live "advisory cannot authorize" bundle with a clean-room verifier.
- **Target.** VERIFIED. **Depends.** W1 (identity) for real principal binding.

### W3 — Long-horizon governed autonomy (M7)

- **Objective.** Run unattended for ≥30 days without losing liveness or authority discipline; detect and
  contain drift autonomously.
- **Gap.** E13 long-horizon tests never ran; `C42-SOAK-72H` **FAILED** (stall at seq 4094); E14 long-horizon
  is 1,000 scripted sessions in seconds.
- **Extend.** `cain45/hypervisor.py` (checkpointing, restart recovery — `_recover_after_restart` currently
  leaves nothing RUNNING), `platform-gateway/cain_sentinel.py` (M7 loop), `scripts/cain45/*` daemonization,
  `platform-gateway/cain_cluster.py`.
- **Deliverables.** (a) Root-cause + fix the seq-4094 liveness stall; (b) durable, replica-safe anti-replay
  (today `McpGateAuthoritativeEnforcer._executed_actions` and the kernel replay cache are **in-memory**);
  (c) autonomous containment/recovery with signed receipts; (d) a 30-day soak harness with hourly proofs.
- **Tests/evidence.** `soak30` bundle; failure-injection during soak; RPO/RTO measured (today hardcoded
  `rpo_seconds=0.0`).
- **Target.** VERIFIED. **Depends.** W2, W6 (diversity reduces correlated liveness failure).

### W4 — Advisory cognition in the loop: world model, memory, calibration (M5, M3)

- **Objective.** Make prediction, counterfactual blast radius, governed memory and calibration genuinely
  useful to an L5 planner — while remaining authority-NONE and *calibrated*.
- **Gap.** World model is tabular "not a neural model"; memory "not a vector store"; predictor is a "keyword
  classifier"; no calibration metrics in the hosted path; `CAIN42_E14_WORLD_MODEL_CALIBRATION` present but
  weak.
- **Extend.** `cain45/world_model.py` (`TransitionModel`, `blast_radius`, `reconcile`),
  `cain45/memory.py`, `cain/frontier/world_model.py`, `cain/frontier/memory_authority.py`,
  `cain/frontier/epistemic.py`, `clawx/control_plane/twin.py`, `cain_trust_kernel.py`
  (`ExplainableDerivedTrustEngine`, `DeterministicCounterfactualTrustEngine`).
- **Deliverables.** (a) Hybrid model (tabular + learned) with measured calibration (Brier/ECE) and
  `PREDICTION ≠ FACT ≠ AUTHORITY`; (b) vector-store memory behind `GovernedMemoryFabric` with poisoning
  calibration; (c) counterfactual blast radius feeding M5.
- **Tests/evidence.** Calibration report; adversarial memory-poisoning bundle (extend
  `CAIN42_E14_MEMORY_AUTHORITY.json` — currently heuristic, 1.19% false-authority).
- **Target.** BENCHMARKED → VERIFIED. **Depends.** W2.

### W5 — Governed self-improvement (M7 + governance)

- **Objective.** Let CAIN agents propose and safely promote improvements (policy, tools, models) without
  ever self-authorizing.
- **Gap.** "Anytime-valid self-improvement" INCOMPLETE; gates are caller-supplied; no attempt reached
  production; model-swap evidence was **FABRICATED** in E13 (caller hardcoded test results).
- **Extend.** `clawx/control_plane/evolution.py` (`EvolutionGovernor`, 11 gates, staged promotion),
  `cain/frontier/learning.py` (`FORBIDDEN_SELF_OPS`/`ALLOWED_SELF_OPS`), `cain45/governance.py`
  (`PolicyGovernor`), `cain_self_improvement_governance_12.py`.
- **Deliverables.** (a) Real model-swap evaluation with measured metrics (no caller-supplied pass/fail);
  (b) mutation score gate ≥85% before promotion; (c) statistical anytime-valid error budget;
  (d) cluster-committed activation + non-proposer human approval (already the pattern in
  `e8-governance-2026-09-28`).
- **Tests/evidence.** Self-improvement bundle with a forged-gate red-team; closes E13 fabrication classes.
- **Target.** VERIFIED. **Depends.** W2, W6 (independent measurement).

### W6 — Independent verification, diversity and root of trust (M4, M6)

- **Objective.** Make the evidence verifiable by a party that is not the author, on infrastructure that is
  not one host/provider, with a root of trust that is not a software assertion.
- **Gap.** No third-party review; one provider; one distinct image digest across validators (self-critique);
  no hardware attestation; eBPF missing; seccomp operator-asserted; E13 mutation 52.5%; the 2026-09-27 audit
  graded source-code safety **F** and infrastructure **D**.
- **Extend.** `scripts/cain42_bft/` verifiers (`clean_room_verifier.py`, `independent_verifier_2.py`),
  `scripts/cain42_bft/failure_domains.py`, `deploy/multi-region/`, `cain/frontier/verifiers.py`,
  `platform-gateway/cain_enclave_attestation.py` (currently `SECURE_EMULATED_ENCLAVE`).
- **Deliverables.** (a) ≥2 providers and ≥2 distinct validator image digests; (b) hardware-backed
  attestation or honestly labelled PQC software attestation; (c) an external reproduction of a bundle;
  (d) mutation score ≥85%; (e) fix the named unfixed fabrication artifacts
  (`CAIN42-CERT-001`, `CAIN42-DR-001`, `CAIN42-HA-001`).
- **Tests/evidence.** Clean-room verifier independence suite (no CAIN imports); third-party reproduction
  record.
- **Target.** VERIFIED. **Depends.** W3 (long-horizon to verify).

### W7 — Enterprise control plane & operability (M2, M4, M7)

- **Objective.** Provide the controls an unattended L5 deployment needs.
- **Gap.** Break-glass **MISSING**; RBAC/ABAC effectively MISSING; OIDC/SAML/SPIFFE absent; OpenTelemetry
  `gen_ai` missing; egress allowlist missing (`GAP_EGRESS_ALLOWLIST`); DR RPO/RTO not measured.
- **Extend.** `platform-gateway/routers/`, `cain45/confine.py` (egress allowlist — currently recorded but
  refused), `cainaccounts/`, observability stack (`observability/`, `prometheus/`),
  `cain_mr_backup.py`/`cain_mr_restore_drill.py`.
- **Deliverables.** (a) Break-glass with multi-party quorum + evidence; (b) RBAC/ABAC + OIDC/SPIFFE;
  (c) OTel `gen_ai` spans across the 16 stages; (d) enforced egress allowlist; (e) measured RPO/RTO.
- **Tests/evidence.** Control-plane conformance suite; DR drill bundle with real numbers.
- **Target.** VERIFIED. **Depends.** W1.

---

## 7. Phased roadmap with gates

No phase is "complete" without published, independently reproducible evidence and its exit gate passing.

| Phase | Timeline | Workstreams | Exit gate (must all pass) |
|---|---|---|---|
| **P0 — Freeze & instrument** | Weeks 0–2 | W1 start, W6 mutation baseline | Truth registry regenerated; current L3/L4 audit baseline signed; ≥1 real LLM agent adapter compiles and runs in shadow |
| **P1 — Real agent, real identity** | Weeks 2–10 | W1, W7 start | L5-A, L5-B pass; no caller-supplied subject strings accepted; identity spoof suite green |
| **P2 — Advisory fabrics live** | Weeks 8–16 | W2, W4 start | L5-D passes **in the hosted path**; each fabric's findings recorded as evidence and non-authoritative; e10 bundle VERIFIED |
| **P3 — Long horizon** | Weeks 14–28 | W3, W4 | L5-C (30-day) and L5-E pass; seq-4094 stall fixed and proven at ≥10×; durable replay state; measured RPO/RTO |
| **P4 — Self-improvement & independence** | Weeks 24–40 | W5, W6 | L5-F, L5-G pass; mutation ≥85%; ≥2 providers, ≥2 image digests; hardware/PQC attestation; external reproduction |
| **P5 — L5 declaration** | Weeks 38–44 | all | §3.1 L5 exit gate fully green; independent third-party review; homepage truth ladder updated **from the registry, not typed** |

**Guardrail between phases:** if any lock regresses, the deployment is **downgraded in the truth registry**,
not grandfathered. The truth layer is already generated (`scripts/cain42_site/build_truth_registry.py`), so
this is enforceable, not aspirational.

---

## 8. New machine-checkable invariants (extend existing checkers)

Extend — do **not** replace — `FormalTrustKernelInvariantChecker` (`cain_trust_kernel.py`, 26 invariants),
`tests/test_cain42_e9_security_invariants.py`, and `cain45`'s invariant matrix. Proposed additions, each
bound to a concrete executable check:

| ID | Invariant | Check |
|---|---|---|
| L5-AUTH-01 | No effect without a currently-valid quorum-certified authorization, re-checked per effect | live gateway replay of e6/e7 lapse conditions |
| L5-AUTH-02 | Autonomy level is never read by the authority decision | adversarial: set level 5, assert identical verdict to level 0 |
| L5-COG-01 | Prediction/blast-radius/counterfactual never carries authority | `authority: NONE` sweep in hosted path; `"ALLOW"` never emitted |
| L5-COG-02 | Memory cannot become policy or authority | `promote_to_policy` raises; hosted refusal |
| L5-COG-03 | Agent votes are informational | 100% unanimous vote with no certificate → no effect |
| L5-COG-04 | Tool discovery/creation grants no authority until certified and sandboxed | `authorize` requires certified ALLOW binding `identity_hash` |
| L5-ID-01 | Caller identity is cryptographically bound to the subject | spoof suite: caller-supplied subject rejected |
| L5-DR-01 | Delegation and ancestry can only attenuate | charge/scope/TTL non-widening across the ancestor chain |
| L5-LH-01 | Restart never resumes authority without re-verification | restart mid-ZoD → nothing RUNNING |
| L5-EV-01 | Evidence is append-only and truncation-detected under long horizons | high-water-mark checks over 30 days |

---

## 9. Evidence & independent-verification plan

For every phase, produce a bundle under the existing convention (e.g.
`platform-gateway/frontend/proof/bundle/<name>/` + `clawx-site/evidence/`), containing:

1. `REPRODUCE.txt` with a deterministic command and expected output.
2. A **clean-room verifier** (no CAIN imports) — extend `scripts/cain42_bft/clean_room_verifier.py` /
   `independent_verifier_2.py`.
3. A signed claim in the claims registry with an honest status; negative results included (the registry
   already does this).
4. The generator script committed (`scripts/cain42_site/evidence_inventory.py`,
   `build_claims_matrix.py`, `build_truth_registry.py`).
5. Three-site consistency check; retired via the frontend lock
   (`scripts/cain42_site/frontend_lock.py`) — homepage statuses **derived**, never typed.

**Anti-fabrication rule.** Any claim without a verifier that fails closed is marked `UNVERIFIED` or
`NOT_IMPLEMENTED`. E13's fabrication classes (`FABRICATED_EVIDENCE`, `UNSUPPORTED_CLAIM`,
`MISLEADING_LABEL`, `LITERAL_PASS`) become a red-team suite that must stay green.

---

## 10. Metrics, kill switches, rollback

**Leading metrics:** % consequential calls with bound identity; % fabrics wired and restriction-only;
mutation score; soak duration; calibration error; unauthorized-effect count (target 0); mean time to
contain; RPO/RTO; distinct providers/image digests.

**Kill switches (must exist before L5):** global halt (`cain.quarantine`), per-tenant halt, per-ZoD revoke,
descendant cascade, policy-root freeze, and a **break-glass that is itself quorum-gated and evidenced**.

**Rollback:** all changes are additive libraries/modules; disabling an advisory integration cannot strand a
live grant because no authority is ever read from advisory code (the existing `cain45` rollback plan in
`CAIN42_EVOLUTION_9_FINAL_REPORT.md` §25 is the template). Truth registry downgrades, not forward-fixes.

---

## 11. Risks & mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| "L5" read as unbounded autonomy and doctrine violated | High | Critical | Rule 1 + L5-AUTH-02; level never read by decision; owner review |
| Long-horizon liveness defects (seq-4094 class) | Medium | High | W3 root-cause; ≥10× soak; durable state; correlated-failure diversity |
| Fabrics wired as advisors accidentally gain authority | Medium | Critical | Restriction-only contract; e9 invariants extended to hosted path; adversarial suite |
| Evidence fabrication recurs | Medium | Critical | Clean-room verifiers; mutation gate; anti-fabrication suite |
| Single provider/host nullifies Byzantine claim | High | High | W6 multi-provider; honest labelling until then |
| Self-improvement widens authority | Low | Critical | No self-approval; cluster-committed activation; non-proposer human |
| Scope creep into new moats | Medium | High | §12; map every change to M1–M7 |

---

## 12. Doctrine guardrails: what we must NOT do

- Do **not** create a new moat, layer, or "L5 engine." Extend M1–M7.
- Do **not** let autonomy level, world model, memory, votes, simulation or tool discovery influence the
  authority decision.
- Do **not** label a level until its exit criteria pass with published, independently reproducible
  evidence.
- Do **not** trust caller-supplied subject strings; bind identity cryptographically.
- Do **not** ship a tester that hardcodes pass/fail; measurement must be real.
- Do **not** delete prior claims; supersede them in the registry.
- Do **not** collapse statuses (VERIFIED / TESTED / SIMULATED / NOT_IMPLEMENTED) into one word.

---

## 13. First 30 / 60 / 90 days

**0–30 days (P0):** freeze baseline; regenerate truth registry; land the real LLM agent adapter in shadow;
measure the mutation baseline; write the L5-AUTH-01/02 and L5-COG-01..04 checks; file the owner review.

**31–60 days (P1):** OIDC/SPIFFE + jobject identity adapters; reject caller-supplied subjects on `/fabric/*`
and `/api/v4/kernel/*`; identity-spoof adversarial suite; first `e10-identity` bundle.

**61–90 days (P2 start):** advisory fan-in into `AgentHypervisor._gate` and `MCPTransparentInterceptor`;
hosted e9 invariant extension; start the 30-day soak; publish the first restriction-only evidence bundle.

---

## Appendix A — Workstream → moat map

| Workstream | Primary moats | Existing code extended |
|---|---|---|
| W1 Identity | M2, M4 | `cain45/identity.py`, `cain_trust_kernel.py`, `cain/frontier/session.py` |
| W2 Advisory fabrics live | M1, M5, M6, M7 | `cain45/hypervisor.py`, `cain/mcp_proxy.py`, `cain_fabric_gate_42.py` |
| W3 Long horizon | M7 | `cain45/hypervisor.py`, `cain_sentinel.py`, `scripts/cain45/*` |
| W4 Cognition in loop | M5, M3 | `cain45/world_model.py`, `cain45/memory.py`, `cain/frontier/*` |
| W5 Self-improvement | M7 | `clawx/control_plane/evolution.py`, `cain/frontier/learning.py`, `cain45/governance.py` |
| W6 Independence | M4, M6 | `scripts/cain42_bft/*`, `deploy/multi-region/`, `cain_enclave_attestation.py` |
| W7 Control plane | M2, M4, M7 | `platform-gateway/routers/*`, `cain45/confine.py`, `observability/` |

## Appendix B — Key file index

- Authority/enforcement: `platform-gateway/cain_trust_kernel.py`, `platform-gateway/cain_trust_kernel_api.py`,
  `platform-gateway/fabric_control_plane.py`, `platform-gateway/cain_mr_client.py`, `cain/mcp_proxy.py`
- Hypervisor / ZoD / fabrics: `cain45/hypervisor.py`, `cain45/zod.py`, `cain45/authoritative_state.py`,
  `cain45/consensus.py`, `cain45/trajectory.py`, `cain45/stopping.py`, `cain45/swarm.py`,
  `cain45/tooling.py`, `cain45/memory.py`, `cain45/economics.py`, `cain45/governance.py`,
  `cain45/world_model.py`, `cain45/confine.py`
- Autonomy ladders: `clawx/autonomy.py`, `CAIN_18_AUTONOMY_BOUNDARY.json`, `cain_control_plane.py`,
  `cain/substrate/agent_security.py`, `clawx/evolution_engine.py`, `clawx/continuous_audit.py`
- Honest status: `CAIN42_TRUTH_REGISTRY.json`, `CAIN42_SELF_CRITIQUE.json`,
  `CAIN42_FINAL_PUBLIC_CLAIMS.json`, `CAIN42_E13_INDEPENDENT_AUDIT.md`,
  `CAIN42_ENTERPRISE_READINESS_BASELINE.json`, `CAIN42_QE_GAP_ANALYSIS.json`, `CAIN45_THREAT_MODEL.md`
- Evidence tooling: `scripts/cain42_bft/`, `scripts/cain42_site/`, `scripts/cain45/`
- Strategy context: `docs/strategy/VALUATION-1BILLION-ROADMAP.md`,
  `docs/strategy/MONETIZATION-CHANNELS.md`

## Appendix C — Status taxonomy (unchanged; used throughout)

`VERIFIED` (live, evidenced, independently reproducible) · `BENCHMARKED` (measured, weak/partial) ·
`TESTED` (unit/CI only) · `SIMULATED` (model/demo) · `UNVERIFIED` (asserted, no artifact) ·
`NOT_IMPLEMENTED` · `FAILED` (attempted and failed, retained).

---

*This document proposes. Only the project owner and the implemented code can authorize. No claim herein is
VERIFIED until the corresponding bundle exists and an independent party reproduces it.*
