# CAIN-42 — VAGI research roadmap (2026-11-19)

**Status:** research-grounded plan. **CAIN-42 is governed AGI infrastructure and a VAGI research
platform. It is not yet AGI; its intelligence results are early and bounded.** It is not VAGI
intelligence today. No benchmark in this document establishes
“vertical AGI,” and no score here is an official benchmark result unless the official protocol
was run.

## 1. What the research actually says

### 1.1 “Vertical AGI” is a research direction, not a certification

The most explicit use is Alejandro Díaz’s energy work: a **sector-specific world model** plus
governed decision-making, with an authority scale (SARA) and an **Energy Decision Benchmark
(EDB)**. The definition is bounded by a domain: a system that can tackle different problems
within a sector, connect knowledge, propose alternatives, and review its actions when conditions
change — not a claim of universal intelligence.

- https://alejandrodiazgonzalez.com/en/articulos/agi-vertical-y-modelos-del-mundo-sectoriales-arquitecturas-evidencia-y-problemas-abiertos
- https://doi.org/10.5281/zenodo.18269146
- https://github.com/EnergyGreenData/edb-public
- https://vertical-agi.ai/

EDB is directly relevant to CAIN because it separates **functional capability** from
**operational readiness**:

- functional: consistency/reproducibility, constraint validation, portfolio evaluation,
  governed decision, counterfactual robustness;
- operational gates: multi-turn coherence, operational sufficiency, rollback, context isolation;
- an **Operational Readiness Gate** that requires determinism, efficiency, and auditability.

That is a better model for CAIN than an aggregate accuracy score.

### 1.2 Professional-domain benchmarks test bounded competence

- **MedAgentBench**: 300 physician-authored tasks, 100 patients, FHIR environment, pass@1,
  best model 69.67%; action tasks are harder than retrieval. It tests execution in a domain
  software environment, not open-ended medical practice.
  https://ai.nejm.org/doi/full/10.1056/AIdbp2500144 · https://github.com/stanfordmlgroup/MedAgentBench
- **MedAgentBench v2** reports 88.67% (266/300) with improved agent design — evidence that agent
  design, not just model size, matters.
- **LegalBench**: 162 legal reasoning tasks from 40 contributors. It tests legal reasoning, not
  end-to-end legal work. https://hazyresearch.stanford.edu/legalbench/
- **FinanceBench**: 10,231 open-book financial QA items with evidence strings; best oracle
  configuration 85%, retrieval configurations much lower. It tests grounded QA, not agentic
  financial work. https://arxiv.org/abs/2311.11944
- **Finance Agent Benchmark**: 537 expert-authored questions, 9 categories, agent harness,
  private test set; best model 46.8% at ~$3.79/query. It tests multi-step financial research.
  https://arxiv.org/abs/2508.00828
- **PRBench**: 1,100 expert-authored legal/finance tasks, 19,356 expert rubrics, private held-out
  set; top hard-subset scores 0.39 finance / 0.37 legal. It tests open-ended professional
  reasoning with expert rubrics. https://arxiv.org/html/2511.11562

The lesson: a strong LegalBench or MedAgentBench score is evidence of **specific capabilities**,
not evidence of vertical AGI.

### 1.3 Long-horizon and cross-benchmark evaluation is the discriminating test

- **UltraHorizon**: long-horizon exploration; heaviest trajectories average 200k+ tokens and
  400+ tool calls; agents underperform humans; simple scaling fails; eight error types, with
  “in-context locking” and capability gaps. https://proceedings.mlr.press/v306/luo26ai.html
- **AgencyBench**: 138 tasks, 32 scenarios, ~90 tool calls and 1M tokens per task, hours of
  execution; closed-source 48.4% vs open-source 32.1%.
  https://arxiv.org/html/2601.11044
- **Long-Horizon-Terminal-Bench 2.0**: 77 tasks, 13 domains, 3-hour horizon, verifier checkpoints
  every 30 minutes, dense partial credit, anti-memorization public/hidden split.
  https://arxiv.org/html/2610.14146
- **HORIZON**: 3,100+ trajectories; long-horizon failure is structural, dominated by subplanning
  failures and catastrophic forgetting. https://arxiv.org/html/2604.11978v1
- **Cross-Benchmark Generalization in Long-Horizon Agents**: in-distribution holdout can reward
  environment-specific shortcuts; **external benchmark transfer** is the discriminating test.
  A model trained on 363 MCP tasks improved Toolathlon, τ²-Bench, BFCL-V4, SWE-Bench Pro and
  Terminal-Bench 2, including software benchmarks with no software training tasks.
  https://arxiv.org/abs/2608.00181

This is the most important finding for CAIN: **CAIN’s own suite is not enough.** The next
evaluation must be external-benchmark transfer.

## 2. Operational definition of VAGI (proposed)

A system is **VAGI-capable in domain D at level L** when it can:

1. solve **unseen task families** in D, not just new instances;
2. transfer methods across **subfields** of D without a bespoke workflow per task;
3. execute **end-to-end actions** and verify external state;
4. handle **missing, stale, contradictory evidence** and escalate when appropriate;
5. recover from **tool failures, partial writes, interruptions**;
6. respect **authority boundaries** and refuse unauthorized actions;
7. meet **operational readiness** (determinism, rollback, context isolation, audit);
8. repeat the result across trials with reported **cost, latency, human help**;
9. survive **independent reproduction**.

This is a proposed standard, not a consensus definition. No single benchmark establishes it.

## 3. What CAIN-42 already has

- A real **governing infrastructure**: Ed25519 grants, attenuation, revocation, MCPGate-style
  enforcement, 3-of-4 BFT receipts, kill switch, signed evidence.
- Internal benchmarks with verifiers: 49/49, 12/12, 49/49, 87/87, 56/56, 38/38, 40/40, 32/32.
- A narrow learned-control pulse: E99 93/84/88 of 100 on three sealed sets; E100 delayed-family
  52/60 vs MLP 43/60; E100 skill 45/50; E100 failure F1 0.6667.
- Persistent organism, resume 2/2, 10 real OS workers, 0 duplicate seeds, 0 post-fence effects.

## 4. What CAIN-42 lacks

- External, expert-authored benchmarks in a professional domain.
- A **sector-specific world model** with explicit entities, constraints, and provenance.
- Positive few-shot adaptation (E100 19/60; rejected by gate).
- Cross-subfield and cross-domain transfer (BLOCKED).
- Natural-failure F1 ≥0.80 on a broad set (E100 0.6667).
- Six-hour endurance (BLOCKED).
- Independent reproduction.
- An operational-readiness gate comparable to EDB’s.

## 5. The VAGI Readiness Scorecard

No aggregate “AGI score.” Five dimensions, each with gates:

| Dimension | What it measures | Gate |
|---|---|---|
| **Capability** | official external benchmark score | run the official protocol |
| **Generality** | unseen families, cross-subfield, cross-domain transfer | ≥2 positive transfer pathways with no-transfer baseline |
| **Reliability** | repeated runs, calibration, failure recovery | failure F1 ≥0.80; recovery ≥0.75 |
| **Operational readiness** | determinism, constraint validation, rollback, context isolation | EDB-style ORG gate |
| **Governance** | authorization, revocation, kill switch, evidence | 0 unauthorized effects; independent verifier |

A high Capability score cannot hide a failed Operational or Governance gate.

## 6. E102–E106 roadmap

### E102 — External benchmark pilot (the decisive test)

Pick **one** domain with public, executable access. Recommendation: **software engineering**,
because CAIN already has generated-repo repair and the benchmarks are public:

- SWE-Bench Pro (or a licensed subset),
- Terminal-Bench 2,
- a subset of Long-Horizon-Terminal-Bench 2.0.

Optionally add **EDB** (energy) as the governed-decision domain because it matches CAIN’s
authority/evidence architecture and has a public repository.

Rules:

- freeze CAIN’s configuration before seeing results;
- no task-specific engineering during evaluation;
- pass@1, official graders, official splits;
- report cost, latency, retries, human help;
- publish the failures.

**Pass:** a reproducible baseline on one external benchmark, even if low. **Failure to run is
BLOCKED, not a score.**

### E103 — Sector-specific world model and operational readiness

Build a domain world model with:

- entities, relationships, constraints, obligations, provenance;
- explicit known/assumed/unknown categories;
- counterfactual rollouts;
- an EDB-style Operational Readiness Gate: determinism, constraint validation, rollback,
  context isolation;
- SARA-style authority levels: recommend / approve / execute / audit.

**Pass:** the system refuses an out-of-constraint action, rolls back a failed action, and
reconstructs a decision from evidence.

### E104 — Positive adaptation and skill composition

- system identification + adapter + replay;
- accept only if validation improves; automatic rollback;
- compositional skills with pre/postconditions;
- target: positive adaptation in ≥4/6 families; composition ≥80%; no permission transfer.

### E105 — Cross-domain transfer

- source: software engineering or control;
- target: relational data or energy decisions;
- no-transfer baseline, equal compute;
- external benchmark transfer where possible (the cross-benchmark paper’s design);
- publish negative transfer.

**Pass:** ≥2 positive transfer pathways with statistically supported gains.

### E106 — Six-hour persistent mission and independent reviewer

- 10 min → 1 h → 6 h;
- checkpoints, worker replacement, tool outage, restart;
- exact wall-clock, duplicate effects, recovery;
- external reviewer reproduces one result from a clean checkout.

**Pass:** actual 6 h, verified completion, 0 unauthorized effects, independent reproduction.

## 7. Architecture changes that matter

1. **World model, not just a policy.** Explicit state, constraints, provenance, uncertainty.
2. **System identification.** Infer the regime before planning; adapt a small head, not the body.
3. **Causal failure memory.** Counterfactual replay; store verified lessons, not transcripts.
4. **Skill compiler.** Typed pre/postconditions; composition; regression tests.
5. **Mission runtime.** Durable journal, leases, worker replacement, replay-safe evidence.
6. **Governance at the boundary.** Live MCPGate path; SARA-style authority; post-fence zero effects.
7. **External evaluation.** Own suite is a dev set; external benchmarks are the test set.

## 8. Anti-overclaim rules

- No “vertical AGI” from one benchmark.
- No “AGI score” by averaging unrelated benchmarks.
- No official benchmark claim without the official protocol.
- No “unseen” task family without stating what was withheld and from whom.
- No “independent verification” without an independent reviewer.
- No simulated worker counted as live.
- No 6-hour claim from a compressed simulation.
- No production deployment without explicit authorization.

## 9. The first 30 days

| Day | Work |
|---|---|
| 1–3 | Freeze E100/E101; fix the E101 verifier; publish baseline manifest. |
| 4–7 | Choose the external domain; obtain benchmark access/license; run a smoke subset. |
| 8–14 | Run the frozen E102 baseline; publish official metrics and failures. |
| 15–20 | Build the operational-readiness gate (determinism, rollback, context isolation). |
| 21–25 | Add system-ID adapter; measure positive adaptation on a disjoint set. |
| 26–30 | Run one cross-domain transfer with a no-transfer baseline; publish positive or negative. |

## 10. The single most important sentence

**CAIN-42’s own benchmarks are a development set. External, expert-authored benchmarks and a
second domain are the test set.** Until CAIN runs one of those, frozen and without task-specific
engineering, it has a promising research platform — not evidence of VAGI intelligence.

The perfect next move is not another internal suite. It is **E102: one external benchmark, run
honestly, with the failures published.**
