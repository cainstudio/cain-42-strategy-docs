# Superorganism Real-World Pilot — Protocol

**Question.** On a real labeling task, does a governed 2-of-3 colony plus an independent audit improve **verified label correctness per label dollar** over a single labeler at matched cost?

**Scope.** This is a pilot of the E356 mechanism (majority over three label sources + an independent audit), not a general-intelligence claim. A negative result is published.

## Design

- **Items:** N items supplied by a design partner (start N = 300), drawn from the partner's real workflow with PII removed or replaced.
- **Sources:** three independent label sources. Acceptable configurations: three human labelers; two humans + one model; three models with independent prompts/providers. The sources must be genuinely independent (different people or different providers), recorded.
- **Colony:** 2-of-3 majority on each item, then an independent audit of a random 20% against a gold standard (partner expert or adjudicated consensus). A rule is **accepted** only if the audit passes.
- **Single (cost-matched):** one labeler per item, but on **3× the items** (same total label budget), with the same 20% audit rate. This is the honest matched-cost control; do not give the single the colony's per-item budget.
- **Primary metric:** verified accuracy per label dollar = (accepted-and-correct labels) / (total label cost).
- **Secondary:** false accepts (wrong majority accepted by the audit), liveness (correct items accepted), audit cost, wall-clock.

## Success / failure rule (fixed before labeling)

- **Supported** if the colony's verified accuracy per label dollar is higher than the single's with a paired 95% CI whose lower bound is > 0, and the audit finds **0** false accepts in the colony arm.
- **Not supported** if the colony is not better, or if the audit finds a false accept.
- **Inconclusive** if N or the audit sample is too small; report the interval.

## Data handling

- No PII; partner approves the items and the redaction.
- Aggregate results only; raw items are deleted after the audit unless the partner asks to keep them.
- The partner may review the report before publication; the verdict is not edited.
- No payment is claimed until a real invoice exists.

## Deliverables

- A signed pilot report with the raw rows (or a privacy-preserving digest), the audit sample, the cost table, and the interval.
- A standalone verifier for the aggregate; the partner's data is never required to check the arithmetic.
- A public page with the scope and the result, positive or negative.

## Falsifiers

- The colony is not better at matched cost.
- A false accept survives the audit.
- The three sources are not independent (same person, same prompt, same provider) — then the pilot tests nothing and is void.
- The audit is not independent of the colony (the same labeler adjudicates).

## Timeline

Week 1: partner + item selection + redaction. Week 2: labeling. Week 3: audit. Week 4: report and publication. A negative result is still a completed pilot.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**
