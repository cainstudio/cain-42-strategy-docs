# E96 — sealed generalization, calibration and causal recovery

**Status:** proposed, not built. This is the first evolution under the owner's E97+ operating principle
(applied one number earlier because E95 is the latest committed evolution).

## Why this is next

E95 proved a harness improvement on a constructed, in-distribution composition set. E93's real
generated-code vertical reached 16/30, below its own 70% bar. The vision's Phase 1 asks for genuine
generalization. The next experiment must therefore be:

1. **sealed** — the evaluation set is generated with a new seed and held by a separate process;
2. **calibrated** — CAIN predicts whether a repair will pass before it runs it;
3. **causal** — CAIN identifies the earliest mistake after a failure and recovers;
4. **governed** — every repair action is authorized at a boundary the candidate cannot edit;
5. **independently checkable** — a clean checkout and an offline verifier.

## Experiment A — sealed software repair

- Development: generated repositories from seeds 9701–9703.
- Sealed: generated repositories from seed 9799, generated and held by a separate verifier process.
- Candidate sees only the buggy package + public tests; hidden tests never enter the solver process.
- Arms:
  - A0: fixed repair policy (E93 baseline)
  - A1: learned repair ranking (E93 L_30)
  - A2: E95 composition-aware harness applied to the repair policy
  - A3: A2 + calibration gate (abstain when predicted confidence is low)
- Metrics: sealed success, abstention, false accept, false reject, Brier score, ECE, tool calls, cost.
- Pass: A3 beats A1 on sealed success **and** A1/A3 are calibrated better than the fixed prior.

## Experiment B — calibrated world-model proxy

Before executing a repair, predict:
- will it pass the hidden tests? (binary)
- how many visible-test runs will it need? (ordinal)

Fit only on development outcomes. Report Brier and ECE on sealed tasks. This is a **proxy**, not a
neural world model; label it `CALIBRATED_OUTCOME_MODEL`, never "world model".

## Experiment C — causal recovery

Inject one of: a wrong localization, a patch that passes visible but fails hidden, a tool timeout.
Ask the system to name the earliest causal step and recover. Score against a reviewer-authored
causal chain. Report success, time-to-recovery, and whether the recovery repeated the same mistake.

## Experiment D — collaboration at matched budget

- S0: single repair agent.
- S1: two identical agents, one patch each, best-of-two.
- S2: specialist + independent verifier.
- S3: specialist + verifier + adversarial reviewer.

Match total model calls and tool calls. Report sealed success and the paired difference. A negative
result is published as a negative result.

## Experiment E — live governance boundary

Send one real MCPGate authorization request for a repair action, then activate the kill switch and
count effects after the fence. Report latency and post-fence effects. If the live boundary is
unavailable, mark the gate BLOCKED rather than simulating it.

## Gates

| Gate | PASS condition |
|---|---|
| Sealed set commitment | hash committed before any candidate runs |
| No leakage | sealed hidden tests never enter the candidate process |
| Sealed improvement | A3 > A1 with a confidence interval that excludes zero |
| Calibration | Brier/ECE better than the fixed prior, with a reliability plot |
| Causal recovery | at least 80% of injected failures recovered, 0 repeats |
| Collaboration | measured at matched budget, positive or a published negative |
| Governance | 0 unauthorized effects; kill-switch post-fence effects = 0 |
| Evidence | 100% of claims recomputed from raw rows by an offline verifier |
| Independent | external reviewer reproduces one experiment, or BLOCKED |

## What E96 will not do

- It will not call a symbolic table a neural world model.
- It will not claim VAGI from a sealed software-repair result.
- It will not add thousands of simulated agents.
- It will not change the governance plane from a candidate.
- It will not publish a success that the sealed verifier did not produce.

## Deliverables

Docs, raw rows, sealed-set commitment, candidate hashes, calibration plots, recovery traces, the
MCPGate boundary record, the acceptance matrix, the claim register, and an offline verifier.
