# CAIN-42 — Recursive Self-Improvement: Technical Evidence Record
**Date:** 2026-12-02 · **Entity:** FIRME AI CORPORATION
**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED

This record contains **only OMEGA-sealed evidence**. Unsealed exploratory work is listed in §5 as method, not as a result.

## 1. What is established (sealed)

### KSR-14 — ensemble-controlled structural discovery (OMEGA-000001610, SUPPORTED 5/8)
- Pre-registered control: `ENSEMBLE(k) = max(human, restart, 2x compute)` per sealed world, frozen before the run.
- Composition-aware structure **0.930** vs ensemble **0.737**: **+0.193**, 95% CI **[0.172, 0.213]** — lower bound clears the 0.10 SESOI.
- vs 2x compute **+0.234** (CI 0.213–0.256); vs human **+0.239** (CI 0.220–0.259); no-regression gate passes on every family.
- Held-out transfer 0.768 vs 0.601.
- **Fails and stays failed:** causal credit attribution (below 0.05); multigenerational compounding; external reproduction **0**.

### KSR-11T — composition-aware diagnosis (OMEGA-000001608, PARTIAL 8/12)
- 0.922 vs KSR-8 scalar 0.671 (+0.252), undirected structure 0.714 (+0.208), 2x compute 0.729 (+0.193).
- Fixes the KSR-11S XORAND regression (+0.251); no-regression passes.
- Credit +0.000; no compounding; shuffled-label probe failed 7/12; external 0.

### KSR-11S — diagnosis-guided structural discovery (OMEGA-000001602, PARTIAL 7/12)
- 0.865 vs human library 0.678 (+0.187), undirected structure 0.688 (+0.176), 2x compute 0.726 (+0.139).
- XORAND regressed −0.057 (the finding that motivated KSR-11T).

### KSR-8 — supreme open-world ascent (OMEGA-000001598, 0/12 Holm)
- Live Claude Haiku 4.5: 83.3% → 88.9% (+0.056, ns; blind-3x also 88.9%).
- Symbolic: G0 0.2757 → G1 0.3236, then flat through G5; **non-recursive restart 0.3354 > recursive 0.3236**.
- This is the measured negative that redirected the programme to representation, not search budget.

## 2. What the sealed record supports
- A **diagnosed structural representation**, not scalar priority mutation or more compute, produces the first material, replicated gain in this line (+0.19 over a pre-registered ensemble).
- The gain is **bounded to constructed boolean families**; near-domain transfer only.
- **No compounding and no causal credit** have been demonstrated. Every attempt to claim them has failed and is published as a failure.

## 3. What the sealed record does NOT support
- No AGI, no established RSI, no Level E.
- No independent external reproduction (**0 attestations**).
- No multi-day or multi-generation compounding.
- No claim that the mechanism improves the improvement process itself (H6/H7 fail in KSR-14).

## 4. Reproduction
Each bundle ships a standalone verifier that imports no CAIN code and recomputes every contrast from per-world rows:
`https://clawx.click/evidence/ksr14-ensemble-controlled-2026-12-01/` ·
`.../ksr11t-composition-aware-2026-12-01/` · `.../ksr11s-structural-discovery-2026-12-01/` · `.../ksr8-supreme-trinity-agi-rsi-2026-12-01/`

## 5. Method work, not results (unsealed)
Instrument-gate attempts v1–v4 showed the endpoint was policy-degenerate (rule-change 0.167 / 0.333 / 0.389 / 0.000). **v5 passes**: structural near-tie (XOR tree vs AND/OR decoy agreeing on ≥12 rows), rule-change **0.833**, MDE **0.157**, 18/18 cells. Stored in `artifacts/ksr14/INSTRUMENT_GATE_*.json`. H1/H5 on that tie geometry has **not** been sealed and is therefore not claimed.

## 6. Limits
Constructed 8-feature boolean microcosms; operator-declared grammars; one host; no model calls in KSR-11/14; study keys (integrity, not identity); same team; external reviewer **NOT OBTAINED**.


## Appendix — wider sealed RSI record (8 rows in rsi-record.json; newest 8 shown)

| study | seal | verdict | result |
|---|---|---|---|
| LEV-3 | OMEGA-000001488 | NOT_SUPPORTED | at equal compute, three worlds per candidate cut regret 0.063 → 0.023 and raised fidelity 0.608 → 0.702, but m |
| PDI-1 | OMEGA-000001486 | PRIMITIVE_DISAMBIGUATION_SUPPORTED | the missing primitive is always consistent; 32 rows leave 3.8 candidates, so the guess is wrong 27% of the tim |
| RDX-2 | OMEGA-000001506 | PARTIAL | frozen 0.583 vs every searching arm 0.771 (random ties); chain 0.000; Level E not supported |
| LVE-9 | OMEGA-000001537 | NOT_SUPPORTED |  |
| LVE-10 | OMEGA-000001545 | NOT_SUPPORTED |  |
| LVE-11 | OMEGA-000001552 | NOT_SUPPORTED |  |
| LVE-12 | OMEGA-000001571 | NOT_SUPPORTED |  |
| LEX-1 | OMEGA-000001533 | NOT_SUPPORTED |  |

Full machine-readable ledger: https://clawx.click/rsi-record.json

<!-- KSR9-ADDENDUM:2026-12-02 -->

# CAIN-42 — Recursive Self-Improvement: Technical Evidence Record

**Addendum 2026-12-02 — the KSR-9 line, provenance reconciliation, and the erratum**

**Entity:** FIRME AI CORPORATION · **Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED · **External reproduction:** 0 signed attestations

## Abstract of the addendum

This addendum records the KSR-9 line: a forensic diagnosis of KSR-8, a controlled reuse experiment, a distribution-shift boundary, a powered fresh-salt calibration, and a mismatched-calibration control that **refuted our own interpretation**. The line contains one powered positive (calibration beats no calibration), one bounded mechanism result (verified reuse changes candidate generation), and two negatives (the acceptance gate was not the bottleneck; the calibration gain is compositional coverage, not content-specific recovery). No claim of general recursive self-improvement is made.

## 1. Provenance reconciliation (authoritative seals)

The KSR-8 seal cited in the earlier paper as `OMEGA-000001598` is **superseded**. The current signed seal for bundle `ksr8-supreme-trinity-agi-rsi-2026-12-01` is:

| field | value |
|---|---|
| seal | **OMEGA-000001601** |
| verdict | ALLOWED |
| merkle root | `f7a41f38b6e528eb13f7c64a948828e60a8241da827d9fa79cd6d5df22803b87` |
| sealed at | 2026-12-01T21:26:56Z |
| bundle | https://clawx.click/evidence/ksr8-supreme-trinity-agi-rsi-2026-12-01/ |

`OMEGA-000001596`, `000001597` and `000001598` are **not current** in the signed index. They are retained here as provenance history, not as approvals. The KSR-9 line carries its own seals:

| study | seal | verdict |
|---|---|---|
| KSR-9D gate diagnostic | OMEGA-000001599 | ALLOWED |
| KSR-9E reuse generation | OMEGA-000001605 | ALLOWED |
| KSR-9F shift boundary | OMEGA-000001609 | ALLOWED |
| KSR-9G calibrated transfer | OMEGA-000001611 | ALLOWED (study INCONCLUSIVE) |
| KSR-9H powered calibration | OMEGA-000001612 | ALLOWED |
| KSR-9I mismatch control | OMEGA-000001614 | ALLOWED |

## 2. KSR-9D — the acceptance gate was not the bottleneck

Read only from the sealed KSR-8 rows: 60 generations, 6 admitted (10.0%). The dev/verify gate had **MDE80 0.009956 / 0.006620** against a SESOI of 0.05, so it was well powered. **0 of 54** rejected candidates had a sealed gain of at least 0.05; the mean rejected sealed delta was **-0.0009**. Verdict: `GATE_NOT_UNDERPOWERED_SEARCH_IS_BOTTLENECK` (3/5 diagnostic hypotheses).

## 3. KSR-9E — verified reuse changes candidate generation

Constructed 64-point unary-function microcosm; equal 200-program budget; 2 salts × 24 sealed four-step tasks.

| arm | solve rate |
|---|---|
| G0 / G1 no reuse | 0.0625 |
| restart-from-scratch | 0.0625 |
| **verified reuse** | **1.0000** |
| flat random length-4 | 0.4167 |
| half library | 0.2292 |
| mismatched library | 0.0833 |
| oracle | 1.0000 |

6/6 hypotheses. This isolates the mechanism the diagnosis named: reuse changes candidate generation.

## 4. KSR-9F — the advantage is content-specific

Equal 600-program budget, matched depth, 2 salts × 24 tasks.

| family | restart | learned library | targeted library | full library | flat |
|---|---|---|---|---|---|
| in-distribution | 0.000 | **1.000** | — | — | 0.250 |
| held-out macros | 0.000 | 0.021 | **1.000** | 1.000 | 0.563 |

6/6 hypotheses. Two pre-seal corrections are recorded in the bundle: a three-composition shift target tested depth rather than content, and the full library was truncated by a 200-item ordering. No seal existed for either superseded design.

## 5. KSR-9G — a promising but underpowered calibration result

Fresh salts; 120 tasks per salt; 12-task calibration. CALIBRATE **0.717** vs learned-only **0.096**, restart **0.000**, flat **0.733**. Paired +0.621, but **MDE80 0.0878 > 0.05**. Verdict: **INCONCLUSIVE**. The study was not promoted.

A design defect was also disclosed: 120 *distinct* targets cannot exist in a 30-target family; sampling with replacement was substituted before sealing.

## 6. KSR-9H — the powered fresh-salt test

Scaled to 10 primitives and 28 held-out macros (756 ordered pairs) so 740 **independent** held-out tasks exist; 370 unique per salt.

| arm | solve rate |
|---|---|
| restart | 0.003 |
| learned-only | 0.104 |
| **calibrate (14 tasks)** | **0.892** |
| targeted oracle | 1.000 |
| flat | 0.578 |

Paired CALIBRATE − learned-only **+0.788**, **MDE80 0.0421 ≤ 0.05**, n=740. H05 **SUPPORTED**. One control failed and is published: learned-only transfer was **+0.1014**, above the 0.10 no-transfer bar, so the shift is a gradient.

## 7. KSR-9I — the control that refuted the interpretation

Three fresh salts; 1,110 independent tasks. A **behaviour-disjoint** 28-macro library (same universe, not the held-out set) was compared with the matched library.

| arm | solve rate |
|---|---|
| restart | 0.003 |
| matched calibration | 0.802 |
| behaviour-disjoint mismatch | 0.789 |
| targeted oracle | 1.000 |
| flat | 0.614 |

MATCH − MISMATCH **+0.0126** (MDE80 0.0446, n=1,110). Verdict: **`CONTENT_SPECIFICITY_REFUTED`**. The calibration gain is **compositional coverage**, not recovery of the specific held-out macros. The first mismatch design (different primitive basis) shared accidental macro behaviours and was discarded before sealing.

## 8. Erratum

KSR-9H remains a valid powered result for **calibration vs no calibration**. Its claim that calibration works because it recovers the specific held-out macros is **withdrawn**. The sealed KSR-9H bundle is not rewritten; the erratum is published beside it and in KSR-9I.

## 9. What the sealed record supports

- A diagnosed **candidate-generation** mechanism, not a stricter acceptance gate, is the lever in this line.
- Verified reuse produces a large generation-2 advantage in a constructed microcosm.
- A small in-domain calibration produces a large, powered gain over no calibration at n=740.
- The gain is **coverage-driven**; content specificity is refuted.
- Prior sealed line: KSR-11S/11T/14 report a structural representation gain over a pre-registered ensemble (KSR-14: 0.930 vs 0.737, +0.193, CI [0.172, 0.213]); no compounding and no causal credit.

## 10. What the sealed record does not support

- No AGI, no established RSI, no Level E.
- No general recursive compounding, no open-world transfer, no multi-day endurance.
- No causal credit assignment.
- No independent external reproduction (**0 attestations**).
- The KSR-9 gains are constructed-microcosm results, not customer workloads.

## 11. Reproduction

Each bundle ships a standalone verifier that imports no CAIN code:

- https://clawx.click/evidence/ksr9d-gate-diagnostic-2026-12-01/
- https://clawx.click/evidence/ksr9e-reuse-generation-2026-12-01/
- https://clawx.click/evidence/ksr9f-shift-boundary-2026-12-01/
- https://clawx.click/evidence/ksr9g-calibrated-transfer-2026-12-01/
- https://clawx.click/evidence/ksr9h-powered-calibration-2026-12-01/
- https://clawx.click/evidence/ksr9i-mismatch-control-2026-12-01/
- https://clawx.click/evidence/ksr8-supreme-trinity-agi-rsi-2026-12-01/

The canonical RSI record (`/rsi-record.json`) lists 99 sealed records; the 15 squares carry the public evidence tiles. External reproduction remains **0**.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

## Status 2026-12-02

Instrument gate v5 passes (rule-change 0.833, MDE 0.157, 18/18). H1/H5 on that geometry is **not sealed**; no RSI claim is added. Sealed record unchanged: KSR-14, KSR-11T, KSR-11S, KSR-8.

## KSR-23R — Wave-0 correction of KSR-23 (2026-12-02T15:56:57Z)

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED. **External reproductions:** 0. **Sealed KSR-23 root:** `6e348f928af269fe42a27dbeb80317de06fd22bd3b20dce66f944dd6c4c52265` (unchanged).
**Correction bundle:** `ksr23r-correction-2026-12-02`, Merkle `273614dada6f11ee1d82633d7099af7c7ee0a6349adf966fc7926d8663d91aef`, verifier 17/17, tamper 10/10.

This section is a correction, not a new capability. It fixes eight defects found in the sealed KSR-23 record and re-runs the affected arms:

1. **Track 2A never executed.** The sealed run reported `0.0000 vs 0.0000` over **n = 0** worlds. The extractor returned empty code and KEYSTONE was called with an empty baseline, so the task's required `numpy` import was always refused. Corrected: a validating extractor, a typed BLOCKED state, a truncation repair path, and a guard baseline declaring the task contract. Re-run on live `claude-sonnet-5-5`: **16 worlds**, Claude **0.254883** vs frozen **0.148438** (**+0.1064**), decision **CONFIRMED** with MDE80 **0.057758** (design underpowered for a 4-point effect).
2. **Parity was not exact.** `NR_MATCHED` averaged 1,112.2 evaluations, so the "exact 1,120" control was starved. Corrected: every static control now spends exactly its offered budget. **64/64** rows are exact for all static arms, **64/64** for FULL at 1,120.
3. **H13 was not budget-matched.** The original non-composition arm spent 359 evaluations. Corrected: a control offered 40 generations (up to 5.7× the budget), realized spend 168–4866. The composition gain falls from **+0.1697** to **+0.0720**, decision **UNDERPOWERED**.
4. **ADV-08 was a ratio.** Corrected to equality; adversarial probes now **13/13**.
5. **"Invention" is a diagnosis→operator map.** A map-ablation arm still yields **+0.0925**, so the map's contents contribute and the word "invention" is too strong.
6. **The endpoint is a depth-2 closure.** A depth-3 diagnostic gives FULL **0.0503** vs frozen **0.0156** and 2× **0.0225** — modest generalisation beyond the objective, not a capability claim.
7. **A Track-2B "fixed SyntaxError" lesson claimed a repair for a task that still FAILs.** Corrected by tying lesson text to the final verdict.
8. **KEYSTONE baseline.** See item 1; the guard is correct, its baseline was wrong.

### Corrected contrasts (SESOI 0.04, Holm within the family)

| ID | Control | Delta | MDE80 | Power for SESOI | Decision |
|---|---|---:|---:|---|---|
| H01R | FROZEN_KSR21 | +0.3271 | 0.0465 | UNDERPOWERED | **CONFIRMED** |
| H02R | STRONG_FIXED_LIB | +0.2290 | 0.0563 | UNDERPOWERED | **CONFIRMED** |
| H03R | RANDOM_INVENTION | +0.2512 | 0.0483 | UNDERPOWERED | **CONFIRMED** |
| H04R | HUMAN_BASELINE | +0.3196 | 0.0478 | UNDERPOWERED | **CONFIRMED** |
| H06R | NR_MATCHED | +0.2258 | 0.0513 | UNDERPOWERED | **CONFIRMED** |
| H07R | NR_2X | +0.1941 | 0.0527 | UNDERPOWERED | **CONFIRMED** |
| H13R | KSR23_NO_COMPOSITION_MATCHED | +0.0720 | 0.0584 | UNDERPOWERED | **UNDERPOWERED** |
| H11R | KSR23_MAP_ABLATED | +0.0925 | 0.0354 | ADEQUATE | **CONFIRMED** |

**Reading.** The large contrasts (H01R–H07R) are confirmed against the SESOI. **H13R is UNDERPOWERED** and does not survive a fair compute-matched control. **H11R confirms that the regime→operator map contributes**, which bounds the "autonomous invention" interpretation. **H19R is positive but the live arm is underpowered at n = 16.**

**What is not claimed.** This is still a constructed substrate; the depth-3 probe is a diagnostic; external reproduction remains **0**; no sealed KSR-23 artifact was modified. The OMEGA seal on KSR-23 remains valid for what it measured; KSR-23R publishes the correction beside it.
