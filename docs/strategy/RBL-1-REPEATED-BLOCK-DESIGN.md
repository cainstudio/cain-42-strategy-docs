# RBL-1 — repeated-block design for the CMP/XGR questions

**STATUS: DRAFT. NOT RUN. NO RESULT IS CLAIMED IN THIS FILE.**
Nothing here is sealed evidence. It is the design the record now needs, written so the next
session does not restart from guesswork.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

## 1. Why this study

Three sealed results converge:

- **RSD-1** (995): 80% of the row-level RSI contrasts cannot detect a 5-point effect.
- **BID-1** (1071): only 26 of 50 contrasts have repeated blocks. The 24 CMP-1/XGR-1 contrasts
  have **one pair per block**, so τ² and σ² are unidentifiable and their "block budget" is an
  artifact. They need a median of **678 plain pairs** for 80% power at 5 points.
- **SIA-11R** (1077): on real data a more precise estimator did **not** improve the decision.
  Precision is not decision quality when the plain decision is already easy.

The open question is therefore a **design** question, not an estimator question:

> Once the design is powered, does any estimator improvement matter — and what SESOI is
> honestly achievable on a heterogeneous question like CMP/XGR?

## 2. The arithmetic that constrains the design

Cluster-robust variance for J independent blocks of n pairs:
`Var(mean) = τ²/J + σ²/(J·n)`, `MDE80 = 2.801585 · SE`. With σ² = 0.09, n = 6:

| τ² | J | SE | MDE80 | J for MDE 0.05 | J for MDE 0.15 |
|---|---|---|---|---|---|
| 0.125 | 48 | 0.0540 | 0.151 | 440 | 49 |
| 0.25 | 48 | 0.0743 | 0.208 | 832 | 93 |
| 0.25 | 192 | 0.0372 | 0.104 | 832 | 93 |
| 0.50 | 48 | 0.1036 | 0.290 | 1,617 | 180 |
| 0.50 | 192 | 0.0518 | 0.145 | 1,617 | 180 |
| 0.50 | 384 | 0.0366 | 0.103 | 1,617 | 180 |

CMP/XGR's measured τ² is 0.25–0.50. **48 blocks buys MDE ≈ 0.21–0.29, not 0.05.** A 5-point
claim on these questions is not reachable at any feasible block count.

## 3. Three viable designs (choose one, do not mix)

**A. Declare a larger SESOI.** J = 192 blocks × 6 pairs (1,152 pairs), SESOI = 0.15.
Detects τ² = 0.25 at MDE 0.104 and τ² = 0.50 at 0.145. Cheap enough to run; the claim is
"the effect is above 15 points", not 5.

**B. Remove τ² by pairing inside the block.** Compare the two arms **within the same block and
the same task** so the block effect cancels; the estimand becomes a within-block mean
difference. This is the only design that can reach 5 points at a feasible size, and it is a
different estimand from the one RSD-1 audited. State that explicitly.

**C. Fixed-block estimand.** Report the effect **in these blocks only**, with the fixed-effects
variance (BLC-1's original), and state that no inference to new blocks is claimed. This is
legitimate but narrow; it must not be described as a general RSI result.

## 4. Common protocol (whichever design)

- **Arms:** incumbent, candidate, an equal-cost random control, and an oracle ceiling.
- **Blocks:** independent salts/lineages, not repeats of one seed.
- **Primary endpoint:** the block-level contrast on held-out tasks; two committed salts.
- **Decision rule (RSD-1 four-outcome):** `CONFIRMED / INFORMATIVE_NULL / UNDERPOWERED / NEGATIVE`
  at the declared SESOI and the pre-computed MDE for the planned n. **No MDE, no seal.**
- **Pilot discipline (SIA-12M):** the pilot is a design screen. Budget a ~10% hypothesis flip
  in advance; do not explain it afterwards.
- **Pre-registered falsifiers:** state what result would refute the claim before the run.

## 5. Controls that must be present

1. A random-block placebo (same sizes) to show the gain is structure, not degrees of freedom.
2. A matched-compute control at 2× budget (the "it was just more compute" confound).
3. An all-null world for type-I error.
4. A power simulation of the planned design before the sealed run, reported in the prereg.

## 6. Honesty invariants

- A larger SESOI is a **weaker claim**, and must be stated as such; do not compare it to the
  5-point claims in RSD-1 without saying so.
- Design B changes the estimand; it does not settle RSD-1's question.
- Design C is a statement about the observed blocks only.
- The block is the unit in the pair id; no new covariate may be invented post hoc.
- One host, no external reviewer, no third-party audit; `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL`.

## 7. Recommendation

Run **A at J = 192, SESOI = 0.15** first: it is the cheapest design that is honestly powered at
a stated effect size. Run **B** only if the 5-point question on CMP/XGR is worth a new estimand.
Do not run another estimator comparison on the current singleton design — it will tie again.

---

## 8. Measured inputs and the projected decision (2026-11-30, DRAFT)

Extracted read-only from `artifacts/cmp/CMP_RUN_REPORT.json` (CMP-1, sealed):
COMPOSED_SPLIT vs GRAMMAR, 6 observed blocks (3 reps × 2 salts), 24 paired tasks each.

- block-level effects: 0.292, 0.125, 0.500, 0.417, 0.167, 0.208
- mean **0.285**; between-block variance of the block means **0.022** (sd 0.148)
- at 6 blocks: SE ≈ sqrt(0.022/6) = 0.0606, MDE80 ≈ 0.170 — the original study was
  underpowered at 5 points and marginal at 15.

Projection for the proposed design (192 blocks × 24 pairs; τ² = 0.022; a conservative
within-block variance of 0.25 for binary differences):

- SE ≈ sqrt(0.022/192 + 0.25/(192·24)) ≈ **0.0130**
- MDE80 ≈ **0.036** → adequate for a 5-point SESOI
- observed mean 0.285 vs 0.05 → the projection is **CONFIRMED (projected)**

**This is a projection, not a run.** It uses six observed blocks as the population model;
the within-block variance is assumed, not estimated. It says the design is adequate and the
effect is large enough to decide — it does not produce a new measurement of the CMP effect.

Next action if approved: build the 192-block run with the CMP engine (or a faithful
reimplementation), freeze, and seal. Until then this section claims no result.

---

## 9. Orientation note (2026-11-30) — do not read the two studies as disagreeing

RSD-1 stored each pair as `[id, a, b]` and took `b − a`. For CMP-1 that yields
**−0.285** for the COMPOSED_SPLIT vs GRAMMAR contrast, i.e. it is `GRAMMAR − COMPOSED_SPLIT`.
RBL-1 ran the engine directly and reports `COMPOSED_SPLIT − GRAMMAR` = **+0.2595**.
Same effect, opposite label; the magnitudes agree. Any figure that quotes RSD/PWR means must
state the orientation.

Consequence for the next runs (projections from the observed singleton block effects):

| contrast | mean (RSD orientation) | sd | projected MDE at 192 blocks | decision at 0.05 |
|---|---|---|---|---|
| XGR-1 EXTEND_vs_FIXED | −0.083 | 0.455 | 0.092 | UNDERPOWERED |
| XGR-1 EXTEND_vs_ADAPTIVE | −0.019 | 0.528 | 0.107 | UNDERPOWERED |
| CMP-1 COMPOSED_SPLIT_vs_MEMO | −0.076 | 0.356 | 0.072 | UNDERPOWERED |

So RBL-1's success is specific: it decided a **large** effect (0.26). The XGR and MEMO
contrasts have small effects and high block variance; 192 blocks is not enough at 0.05.
A follow-up must either declare SESOI ≈ 0.10–0.15 honestly, or run ≈ 400+ blocks.
**These are projections, not runs.**
