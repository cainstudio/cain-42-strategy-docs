# E101 — The Persistent Organism

**Status:** proposed, 2026-11-19. Builds on E100’s held-out-family separation and integrated
organism. This is an AGI-engineering plan, not an AGI claim.

## The one sentence

Make the organism **adapt without breaking, localize failure causally, transfer one skill to a
real second domain, and survive a multi-hour governed mission** — with the evidence published.

## What E100 actually left us

Good:

- delayed-effect held-out family: GRU **52/60** vs MLP **43/60** (15 pp);
- hysteresis: **58/60** vs **56/60**;
- skill: **45/50**;
- organism **3/3**, resume **2/2**, 10 real OS workers, 0 duplicates;
- governance: **0** effects after the kill switch.

Weak:

- few-shot adaptation **19/60** — it hurts; a gate rejects it;
- natural-failure F1 **0.6667**, target 0.80;
- cross-domain transfer **BLOCKED**;
- six-hour mission **BLOCKED**;
- overall GRU 88% vs MLP 80% — a separation, not a collapse.

E101 attacks those four weaknesses directly.

## E101-A — A family where memory is unavoidable

Harder than E100’s delayed family:

- **3-step delay** (not 2), no immediate effect;
- **partial observability**: one state coordinate hidden;
- **hidden regime switch** after N steps;
- randomized observation units;
- clone-based solvability oracle; every task must be solvable before it enters the set.

Arms: GRU, transformer world model, non-recurrent MLP, random, oracle.

**Pass:** GRU beats MLP by **≥25 pp** on the held-out family, with a confidence interval
excluding zero. If the MLP is within 10 pp, the family is still too easy and is not used.

## E101-B — Positive adaptation, not destructive fine-tuning

Replace full fine-tuning with **online system identification**:

1. infer a low-dimensional dynamics parameter (gain, delay, hysteresis) from the first N steps;
2. condition the world model on that posterior;
3. adapt only a small head/adapter, never the body;
4. replay a fixed buffer of previous families;
5. validate the adapter on a disjoint adaptation set;
6. **accept only if it beats zero-shot**; otherwise fall back.

Arms: zero-shot, head-only, adapter + system-ID, full fine-tune, oracle.

**Pass:** adapter + system-ID beats zero-shot by **≥10 pp**, with **≤5% forgetting** on the six
training families. E100’s harmful 5-episode fine-tune is preserved as a negative control.

## E101-C — Causal failure intelligence

Move from “model surprise” to **counterfactual first-failure**:

- record the trajectory;
- at each candidate failure step, replay the best available action in a clone;
- if the counterfactual would have avoided the failure, that is the causal step;
- classify: wrong assumption, wrong prediction, invalid action, objective deviation,
  unauthorized attempt, irrecoverable failure;
- measure precision/recall/F1 against a reviewer-authored chain.

**Pass:** natural-failure F1 **≥0.80** on a pre-registered 50-trajectory set.

## E101-D — One real cross-domain transfer

Use two genuinely different executable domains:

1. **continuous control** (E101-A/B);
2. **relational data or generated software repair** (existing E93 environment).

Learn an abstract procedure in control:

- observe error → predict effect → apply correction → verify → stop.

Map it by **preconditions/postconditions**, not by tool names, to:

- a data pipeline: inspect a failing aggregate → correct filter/aggregation → re-run → verify;
- or a repo repair: run tests → localize → patch → re-run hidden tests.

Arms: no transfer, direct transfer, adapted transfer, negative control.

**Pass:** transferred procedure beats no-transfer by **≥10 pp** on a sealed destination set,
with **0** permission transfer. A negative result is published.

## E101-E — Multi-hour governed mission

Run the integrated organism for the longest safe duration:

- SQLite/JSON journal, checkpoint every step, lease recovery;
- kill and replace a worker mid-mission;
- inject a provider/tool outage;
- verify no duplicate effects;
- report **actual wall-clock**, not aggregate worker-hours.

Milestones: 10 minutes → 1 hour → 6 hours. A 6-hour run is **BLOCKED** if the session cannot
hold it; report the longest actual run and the blocker. Do not substitute a simulation.

## E101-F — Collective intelligence at matched budget

- single organism;
- two identical organisms (best-of-two);
- specialist + independent verifier;
- specialist + verifier + adversarial critic.

Match total model calls, environment steps, and wall-clock. **Pass:** a measurable gain or a
clean negative result. Consensus is not truth.

## E101 scorecard

| Dimension | E100 | E101 target |
|---|---:|---:|
| Delayed-family gap | 15 pp | **≥25 pp** |
| Zero-shot held-out | 88.3% | ≥90% |
| Adaptation | 31.7% (rejected) | **zero-shot +10 pp** |
| Forgetting | not measured | **≤5%** |
| Skill | 45/50 | ≥45/50 |
| Failure F1 | 0.6667 | **≥0.80** |
| Cross-domain | BLOCKED | **≥10 pp over no-transfer** |
| Long mission | BLOCKED | 1 h minimum; 6 h if possible |
| Workers | 10, 0 duplicates | 10, 0 duplicates |
| Governance | 0 post-fence | **0**, live-boundary test if possible |
| External review | BLOCKED | attempted |

## What not to do

- No new dashboards.
- No more synthetic families without a memory requirement.
- No full-model fine-tuning as “adaptation.”
- No claim that a 5-episode adapter worked when it lost 40 points.
- No 6-hour claim from a simulation.
- No cross-domain claim from a renamed copy of the same task.
- No AGI/VAGI claim from a control suite.

## The 30-day sequence

1. Build the 3-step delayed, partially observable family + clone oracle; prove solvability.
2. Train GRU/transformer/MLP; publish the zero-shot gap before any adaptation.
3. Add system-ID + adapter; publish positive or negative adaptation.
4. Add counterfactual failure; publish F1.
5. Wire one real second domain; publish transfer vs no-transfer.
6. Run 10 min → 1 h; 6 h only if the host allows.
7. Publish the proof-factory lane and the blockers.

## The standard

**A genuinely novel, difficult result that an independent process can reproduce.**

The organism is not persistent because it has a checkpoint. It is persistent when it adapts
without breaking, localizes its own causal failure, transfers one skill, and survives.

NO HELD-OUT MEMORY TEST → NO GENERALIZATION CLAIM.
NO POSITIVE ADAPTATION → NO CONTINUAL-LEARNING CLAIM.
NO CROSS-DOMAIN BASELINE → NO TRANSFER CLAIM.
