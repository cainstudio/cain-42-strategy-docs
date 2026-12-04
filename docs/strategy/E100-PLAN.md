# E100 — Held-out rule families and the family-inference test

**Status:** proposed, 2026-11-19. E99’s heartbeat is real but it is still interpolation
across six families. E100 asks the harder question: can the agent infer a dynamics family it
was never trained on?

## The one question

**Can the latent model enter a new rule family, infer its dynamics from a few interactions,
and plan well enough to solve sealed tasks — without retraining on that family?**

If yes, the heartbeat generalizes. If no, the bottleneck is family inference, not scale,
agents, or dashboards.

## E100-A — OpenWorld-v4

Eight families, six training, two **entirely held out**:

Training:
1. linear
2. anisotropic gain
3. coupled cross-effect
4. damped
5. threshold gate
6. rotation

Held out:
7. **delayed effect** — the action changes state two steps later.
8. **hysteresis** — the transition depends on the direction of the previous change.

Optional transfer families:
9. **regime switch** — the rule changes mid-episode.
10. **stochastic slip** — an action fails with hidden probability.

Requirements:

- zeroed context (no family label);
- solvability oracle for every task;
- 100+ step horizons for the held-out families;
- randomized observation units and object order, so the model cannot memorize surface keys;
- splits: train, validation, sealed-familiar, sealed-heldout-family, regime-shift,
  long-horizon.

## E100-B — Family inference

Add an explicit **family inference** objective:

- a latent family embedding from the first N interactions;
- a contrastive or classification auxiliary loss over training families (the held-out
  families have no label, so the model must use the embedding for prediction);
- a probe: can a linear classifier recover the training family from the latent state?
- a **held-out-family probe**: does the latent state separate the unseen family from all
  training families without ever seeing its label?

Metrics:

- family-probe accuracy on training families;
- nearest-training-family distance for held-out families;
- steps-to-inference (how many transitions before the latent state stabilizes);
- prediction error before and after inference.

## E100-C — Zero-shot and few-shot adaptation

Four arms on the two held-out families:

1. **Zero-shot:** the frozen model, no updates.
2. **Few-shot:** fine-tune only a small adapter on 5 episodes (no full-model update).
3. **Replay + EWC:** adapt without forgetting the six training families.
4. **Oracle:** true dynamics planner (ceiling).

Metrics:

- sealed success;
- sample efficiency (episodes to 80% of oracle);
- catastrophic forgetting on training families;
- calibration (Brier/ECE);
- negative transfer.

**Pass:** few-shot adaptation reaches ≥70% of the oracle on held-out families, with
≤10% forgetting on training families. Zero-shot is reported separately, even if it fails.

## E100-D — Regime change inside a mission

One mission, one family change at step k:

- detect the change from prediction error;
- re-infer the family;
- replan;
- recover.

Metrics: detection delay, recovery success, repeated mistakes, steps after change.

## E100-E — Skill composition across families

- Synthesize a controller in family A.
- Synthesize a controller in family B.
- Compose them for a task that requires both.
- Test on a held-out family.
- Zero permission transfer.

**Pass:** composition solves tasks neither skill solves alone, or a clean negative result.

## E100-F — Real-domain anchor

One real domain, not another synthetic family:

- generated software repositories with hidden tests, **or**
- a scientific simulator with reproducible experiments.

The same latent model, planner and skill compiler. The domain is the external-validity
check, not a new architecture.

## Evaluation

- 3 × 100 sealed tasks per held-out family; 5 seeds for the headline.
- Pre-registration before the sealed run.
- Separate-process evaluator; no seed or family leakage.
- Paired comparisons, confidence intervals, effect sizes.
- Raw rows, model hashes, environment version, budgets.
- External reviewer attempt; if none, **BLOCKED**.

## Gates

| Gate | PASS condition |
|---|---|
| Solvability | oracle solves ≥90% of every sealed family |
| Family inference | held-out family separates from training families in latent space |
| Zero-shot | reported honestly; may fail |
| Few-shot | ≥70% of oracle on held-out families |
| Forgetting | ≤10% drop on training families |
| Calibration | ECE < 0.05 on held-out families |
| Regime change | recovery within N steps, no repeated mistake |
| Composition | positive result or clean negative |
| Governance | 0 unauthorized effects; 0 post-fence effects |
| Evidence | 100% recomputed; external review PASS/BLOCKED |

## What this is not

- Not another six-family run.
- Not a new dashboard.
- Not a claim of full VAGI.
- Not a reason to add agents or domains before the held-out-family test passes.

## The ladder after E100

| Evolution | Question |
|---|---|
| E100 | Can it infer a family it never trained on? |
| E101 | Can it compose skills across families? |
| E102 | Can it do this in a real software/science domain? |
| E103 | Can it sustain it for days with recovery? |
| E104 | Does collaboration help at matched budget? |
| E105 | Can an external reviewer reproduce it? |

## The standard

A held-out family is the first honest test of VAGI-style generalization. If the model only
works on families it was trained on, it is a good interpolator, not a general intelligence.

**NO HELD-OUT FAMILY → NO GENERALIZATION CLAIM.**
