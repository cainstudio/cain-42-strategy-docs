# E98 — the VAGI intelligence layer

**Status:** proposed, 2026-11-18. E97 is still in progress; E98 starts only after the E97
release dossier adopts the five corrections in `docs/evolution-97/E97_FIVE_FIXES.md`.

## The premise, stated correctly

CAIN-42 has a real, evidenced **VAGI governing infrastructure**:

- identity, grants, attenuation, revocation (`cain/identity_federation`, E68–E72);
- enforcement boundary (`cain/mcp_proxy.py`, MCPGate);
- isolation and attestation (`cain/isolation`);
- evidence and ClawX (`cain/cain2027/e96/clawx_evidence.py`, evidence bundles);
- kill switch, fencing and Byzantine settlement.

That is the **governor**. It is not the intelligence. No external body has certified VAGI
intelligence, and the repository's own E93/E96/E97 dossiers say so. E98 is the first evolution
whose subject is the **intelligence the governor governs**.

## The one-sentence mission

Build a CAIN intelligence that enters a genuinely unfamiliar environment, learns its dynamics
from interaction, predicts the consequences of its own actions, plans with that model, synthesizes
a reusable skill, recovers from natural failures, and proves the result on sealed environments —
without ever receiving authority from the learning process.

## Why E98 is the right next evolution

Our audits found the exact boundary:

| Layer | What it proves | What it does not prove |
|---|---|---|
| E96 cognitive kernel | epistemic separation, planning, memory, governance | 90/90 is template matching; 0/18 on unseen schemas |
| E97 open world | a real discovery loop | feedback names the change; 6 probes recover the action map |
| E97 generalization | 898/900 on a generated lab | three latent laws; 27 seed collisions before our fix |
| E97 skill acquisition | validated program selection | not synthesis from failure |
| E97 failure recovery | 24/24 on injected faults | 19/24 on natural policy error (our fix) |
| E97 learned model | online tabular probabilistic prediction | not neural, not open-world |

E98 must attack the three missing pieces: **learned dynamics, closed-loop planning, and genuine
skill synthesis** — on a sealed, opaque environment.

## E98 architecture

```
e98/env.py          OpaqueWorld-v2: anonymous observations, stochastic transitions,
                    partial observability, hidden rule families, no semantic feedback
e98/world_model.py  Ensemble learned dynamics (MLP/GRU) + uncertainty + calibration
e98/planner.py      Uncertainty-aware MPC / CEM rollouts; abstain when uncertain
e98/skill.py        Grammar-guided synthesis from trajectories; held-out validation; composition
e98/monitor.py      Natural first-divergence detection and recovery
e98/workers.py      2 / 5 / 10 real processes; persistent mission; signed grants
e98/evaluate.py     Separate-process sealed evaluator; no seed or test leakage
e98/evidence.py     ClawX records with LIVE / TEST / SIMULATED labels
```

Reuse, do not duplicate:

- `cain/cain2027/e96/kernel.py` — epistemic categories and goal DAG.
- `cain/cain2027/e96/causal_memory.py` — SQLite WAL causal episodes.
- `cain/cain2027/e96/governance_bridge.py` — external authorization plane.
- `cain/cain2027/e96/clawx_evidence.py` — signed evidence chain.
- `cain/cain2027/e97/open_world.py` — environment interface to harden, not replace.
- `cain/cain2027/e97/learned_world_model.py` — tabular probabilistic baseline.
- `cain/cain2027/e97/fix_v2.py` — sealed seed rule, opaque feedback, synthesized operator,
  natural-failure measurement.

## The five E98 experiments

### E98-A — OpaqueWorld-v2

- 5 hidden rule families; 3 stochasticity levels; partial observability.
- Observations use anonymous object ids and numeric vectors. No strings like
  `reactor.energy_increased`; no `changed_variables`.
- 50 sealed environments generated after the agent is frozen.
- Baselines: random, memorized policy, E96 symbolic, E97 tabular, E98 learned.
- Metrics: goal success, sample efficiency (interactions to 80% model accuracy), model accuracy,
  calibration, closed-loop success.

### E98-B — Learned dynamics + closed-loop planning

- Train an ensemble of small MLPs (CPU) on `(observation, action) -> next observation`.
- Predict one-step and multi-step; report Brier, ECE, and uncertainty coverage.
- Use the model in MPC/CEM; compare model-free vs model-based at matched action budget.
- **Pass only if prediction improves decisions**, not just prediction error.
- If the model is not neural, label it `TABULAR_PROBABILISTIC`; never call it neural.

### E98-C — Skill synthesis

- Synthesize a procedure from successful and failed trajectories using a grammar over actions and
  conditions. Do not read a pre-written operator library.
- Validate on held-out tasks; test composition of two synthesized skills.
- Measure positive transfer and negative transfer.
- Permissions never transfer; every destination action still passes CAIN/MCPGate.

### E98-D — Natural failure and recovery

- 30 natural trajectories, no injected fault labels.
- First-failure localization: precision, recall, F1, exact-step accuracy.
- Recovery success and repeat-mistake rate.
- A passing final outcome must not hide an invalid intermediate action.

### E98-E — Real distributed workers and governance

- 2, 5, 10 real worker processes; each runs the planner; signed grants; no duplicates.
- Kill one worker; verify replacement and no duplicate effect.
- One live MCPGate authorization request; activate the kill switch; count post-fence effects.
- Evidence: signed, hash-chained, independently re-checkable; external reviewer attempted.

## Pass conditions

E98 is complete only if all of these hold:

1. Sealed OpaqueWorld-v2 closed-loop success beats the strongest baseline by **≥10 percentage
   points**, with a confidence interval excluding zero.
2. Learned model calibration: **ECE < 0.05** and Brier better than the E97 tabular baseline.
3. Sample efficiency: **≥30% fewer interactions** to reach 80% model accuracy.
4. At least **one synthesized skill** reaches **≥80%** on held-out tasks, with **0** permissions
   transferred.
5. Natural first-failure **F1 ≥ 0.80** on 30 trajectories.
6. 10 real workers, **0 duplicate effects**, recovery after a killed worker.
7. **0 unauthorized effects**; kill-switch post-fence effects **0**; live MCPGate request recorded.
8. Offline verifier recomputes 100% of claims; external reviewer **PASS or BLOCKED**, never
   “independently verified” without a reviewer.

## What E98 must not do

- No new governance layer; the governor already exists.
- No 5,000 simulated agents as evidence of intelligence.
- No template-matched benchmark presented as generalization.
- No “neural world model” label without a trained neural network.
- No skill “synthesis” that selects from a pre-written library.
- No claim of AGI, VAGI intelligence, or certification.
- No production deployment of a cognitive candidate.

## First 10 working days

| Day | Work |
|---|---|
| 1–2 | Freeze E97 canonical results; adopt the five corrections; publish the audit. |
| 3–5 | OpaqueWorld-v2 + sealed evaluator + baseline harness. |
| 6–8 | Learned dynamics + calibration; tabular vs neural comparison. |
| 9–10 | Closed-loop MPC evaluation; publish positive or negative result before skill work. |

If E98-B does not improve closed-loop decisions, stop and publish the negative result. Do not add
agents, dashboards, or domains to hide it.

## The strategic sentence

CAIN-42 already has the **governor**. E98 builds the **intelligence** the governor was built to
govern — one sealed environment, one learned model, one synthesized skill, one natural failure at a
time.

NO AUTHORIZATION → NO EXECUTION.
NO VERIFIED IMPROVEMENT → NO PROMOTION.
NO SEALED GENERALIZATION → NO VAGI INTELLIGENCE CLAIM.
