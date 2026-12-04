# E99 — The Latent Generalist

**Status:** proposed, 2026-11-19. Builds on the E98 pulse and the CAIN-42 VAGI governing
infrastructure. This is an AGI-engineering research program, not an AGI claim.

## The honest diagnosis

E98 proved a pulse, not general intelligence:

- learned neural model: 6,902 transitions, state MAE 0.018, ECE 0.022;
- sealed closed-loop: 35/50 (70%) vs 4/50 random;
- skill synthesis: 7/24;
- natural-failure localization: F1 0.0;
- three hand-designed gain families, visible goal, no external reviewer.

The governor is strong. The intelligence is narrow. The bottleneck is not more agents or
more dashboards. It is **representation, credit assignment, and skill abstraction** under
partial observability and distribution shift.

## The single objective

Build an agent that enters a **procedurally generated, partially observable, long-horizon
world with hidden dynamics**, infers the dynamics from interaction, plans with a learned
latent model, adapts when the rules change, synthesizes a reusable skill, and proves the
result on **sealed rule families it has never seen**.

That is E99. One benchmark, one agent, one evidence standard.

## E99-A — OpenWorld-v3, the generalization gym

A generator, not a fixed task list:

- 10 hidden dynamics families (linear, rotational, damped, threshold, swap, delay,
  hysteresis, coupled, stochastic, adversarial).
- Partial observability: the agent sees a subset of state variables.
- 100–300 step horizons; sparse goal reward; changing goal mid-episode.
- Procedural generation with a **solvability oracle**: every task must be solvable by a
  search oracle before it enters the set.
- Splits: dev, validation, sealed-familiar, sealed-novel-family, distribution-shift,
  adversarial, long-horizon.
- 500 sealed tasks, 5 seeds, pre-registered.

**Gate:** an oracle search solves ≥90% of sealed tasks; otherwise the environment is unfair
and is not used.

## E99-B — Latent world model

Two models, compared honestly:

1. **RSSM / Dreamer-style recurrent state-space model** (latent stochastic state, learned
   transition, reconstruction + reward heads).
2. **Small transformer world model** over observation/action tokens.

Both are trained on interaction data. Include:

- ensemble uncertainty;
- one-step and multi-step prediction;
- calibration (Brier, ECE, reliability curve);
- online adaptation after a rule change;
- a tabular/linear baseline to prove the neural model earns its label.

**Gate:** neural model beats the tabular baseline on multi-step prediction and calibration
on **unseen families**, and improves closed-loop decisions.

## E99-C — Planner

- CEM / MCTS over the latent model.
- Uncertainty-aware rollouts and abstention.
- Model-free PPO/DQN baseline at matched environment steps.
- Compare: random, model-free, model-based, model-based + online adaptation.

**Gate:** model-based planner beats the strongest model-free baseline by ≥10 pp on sealed
novel families with a confidence interval excluding zero.

## E99-D — Skill compiler

Do not select from a pre-written library. Build:

- a grammar over actions, conditions, and subgoals;
- synthesis from successful **and failed** trajectories;
- abstraction/refactoring into reusable macros (DreamCoder-style);
- composition of two synthesized skills;
- held-out validation and negative-transfer detection;
- provenance, versioning, and zero permission transfer.

**Gate:** one synthesized skill ≥80% on held-out tasks; composition beats either skill alone
on a task that requires both.

## E99-E — Continual adaptation

- Rule change mid-mission.
- Replay + elastic weight consolidation or LoRA-style adapters.
- Catastrophic-forgetting test on prior families.
- Memory of verified skills and outcomes; stale knowledge is revised, not overwritten.
- No production weight updates; all adaptation in an isolated experiment.

**Gate:** after a rule change, recovery within N episodes; prior-family performance drop
≤10%; rollback works.

## E99-F — Collective intelligence at matched budget

- Single agent.
- Two identical agents (best-of-two).
- Specialist + independent verifier.
- Specialist + verifier + adversarial critic.
- Matched total model calls, environment steps, and wall-clock.

**Gate:** publish a positive effect or a clean negative result. Do not assume consensus is
truth; do not reward agreement.

## E99-G — Real-domain anchor

One real domain, not six synthetic ones:

- software repair on generated repositories with hidden tests, **or**
- a scientific simulator with reproducible experiments.

The agent must use the same world-model/planning/skill stack. The domain is the external
validity check, not a new architecture.

## E99-H — Evaluation and evidence

- Separate-process sealed evaluator; no seed leakage.
- 500 tasks × 5 seeds; confidence intervals; paired tests.
- Pre-registration before the sealed run.
- Raw rows, model hashes, environment version, prompts, budgets.
- External reviewer attempt; if none, **BLOCKED**.
- ClawX bundle with **LIVE / TEST / SIMULATED / BLOCKED** labels.

## The AGI ladder after E99

| Evolution | Objective | Pass condition |
|---|---|---|
| E99 | Latent generalist | ≥70% on sealed novel families; calibrated; skill ≥80% |
| E100 | Skill compiler + composition | Composition solves tasks neither skill solves alone |
| E101 | Open-ended curriculum | Self-generated tasks improve held-out performance |
| E102 | Real-domain missions | Verified software/science result, not a synthetic score |
| E103 | Collective intelligence | Measured collaboration gain at matched budget |
| E104 | Long-horizon persistence | Multi-day mission with recovery and verified completion |
| E105 | External evaluation | Independent reproduction of one E99–E104 result |

## What to stop doing

- No new dashboards.
- No agent-count claims.
- No template benchmarks presented as generalization.
- No "neural" label without a trained neural model.
- No skill "synthesis" that selects from a pre-written library.
- No AGI/VAGI intelligence claim from a narrow control result.
- No production deployment of a cognitive candidate.

## The first 30 days

1. Build OpenWorld-v3 + solvability oracle; publish the environment card.
2. Train RSSM and transformer baselines; publish one-step/multi-step/calibration.
3. Run a 500-task sealed pilot; publish the result even if it loses.
4. If the model-based planner does not beat model-free, stop and fix the model, not the
   story.
5. Add the skill compiler only after the planner result is real.

## The standard

**A genuinely novel, difficult result that an independent process can reproduce.**

Not a module count. Not an agent count. Not an evolution number.

NO AUTHORIZATION → NO EXECUTION.
NO SEALED GENERALIZATION → NO VAGI INTELLIGENCE CLAIM.
