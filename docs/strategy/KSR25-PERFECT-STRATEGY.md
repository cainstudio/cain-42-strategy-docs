# KSR-25 — Latent-Subgoal RSI
### The strategy that uses KSR-24 as a baseline instead of repeating it

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`
**Entity:** FIRME AI CORPORATION
**Predecessor:** KSR-24 (sealed **OMEGA-000001647 ALLOWED**, bundle `ksr24-unbounded-synthesis-rsi-2026-12-02`; the generated report's "PENDING" string is stale — see `docs/audits/KSR24-POSTRUN-DEFECTS.md`)
**This document:** strategy + preregistration draft. The prototype in `cain/ksr25/` is **development evidence, not a sealed result**.
**External reproductions:** 0 (`EXTERNAL_REPRODUCTION_PENDING`)

---

## 0. The one-sentence strategy

KSR-24 proved a structural gain over a frozen baseline but **not over a 2×-compute baseline**, and left depth-3 at 0.12 because the depth-3 bridge is **never a supervised target**. KSR-25's entire thesis is: **discover the latent subgoal, verify it on development labels only, reserve capacity for it, and prove the gain at matched compute — including against 2×.**

Everything else in this document is controls, not ambition.

---

## 1. What KSR-24 actually established

| Claim | KSR-24 number | Status |
|---|---:|---|
| IR synthesis beats the frozen baseline (primary) | +0.1030, g = 1.237, Holm p = 7.1e-14 | **Supported** |
| IR synthesis beats random IR | +0.1177, g = 1.441 | **Supported** |
| IR synthesis beats the 1120-eval no-resynthesis arm | +0.0200, p = 0.155 | **Partial** |
| IR synthesis beats the **2240-eval** arm | +0.0085, p = 0.727 | **Not supported** |
| Depth-3 improvement over frozen | +0.0342, p = 0.058 | **Partial** |
| Zero-shot transfer (boolean, grid) | +0.0562, +0.0481 | **Supported** |
| Second-order G7−G1 on fresh L0 | +0.0339 vs SESOI 0.04 | **Partial** |
| Live Claude Track 2A invention | +0.1045, g = 1.652 | **Supported** |
| Live Claude Track 2B systems tasks | 14/16 = 14/16 = 14/16 | **Not supported (saturated)** |
| Memory contamination + purge | −0.0391 | **Not supported (construct invalid — see §2.4)** |
| Adversarial probes | 12/13 | **Not supported (audit false negative — see §2.5)** |
| Paid-API truncation gate | 1/24 truncated | **Not supported** |

**Honest summary:** KSR-24 is a real result about *iterative structural search vs a frozen lookup*. It is **not** a demonstrated efficiency win over compute, and its depth-3 story is not won: the 2× no-synthesis arm scored **0.1514** depth-3 against KSR-24 FULL's **0.1206**.

---

## 2. The five defects that define KSR-25

### 2.1 D1 — The H04 compute confound
KSR-24's matched/no-resynthesis arms are **single-shot** (`single_shot_nr=True`) over a flattened 7-generation dev set with one 1120-eval meter. The organism runs **7 rounds × 160**. So H03/H04 compare *schedule + synthesis*, not synthesis alone. Worse, `exact_parity_fill` charges unused budget as `parity_idle_slot`, so "exact parity" is **charged parity**, not **useful-work parity**.

**KSR-25 fix:** every arm uses the **same 7-generation schedule**. Report both `charged_evals` and `useful_evals` (screens + verifies + subgoal verifies, excluding filler). Primary efficiency is capability per **useful** 1000 evals. H04 is a depth-3 test against the **same schedule at 2×**, not a single-shot proxy.

### 2.2 D2 — Depth-3 is unreachable by construction
Depth-3 targets are `(m_a ∘ m_b) ∘ m_c`. The bridge `m_a ∘ m_b` is **never a dev target**: the depth-2 regime samples `m1, m2` from the **same family**, while the chain pairs `(i, i+1)` cross motifs. `candidate_gain` only rewards candidates that solve a *target*, so the bridge is never admitted. The library fills with within-family pairs and depth-3 caps at ~0.12. The 2× arm does better only because more random draws occasionally hit a bridge.

**KSR-25 fix:** mine the bridge from **dev depth-3 labels** (§3). This is not leakage: it uses only development targets, and every admitted bridge is verified on dev.

### 2.3 D3 — Track 2B is saturated, so H16 cannot be supported
One-shot, blind-3× and Trinity all pass **14/16**. The two failures (T03 interval arithmetic, T06 min-cost flow) fail in every arm. With one-shot at 0.875, the maximum possible delta is 2/16 = 0.125, and the observed delta is 0.

**KSR-25 fix:** **headroom gate.** Each Track 2B task must have a measured one-shot baseline < 0.80 (or the suite is replaced). H16 is only tested on tasks where the one-shot arm actually fails sometimes. Report the baseline per task, not one aggregate.

### 2.4 D4 — H09 is a construct-invalid test
In `_eval_memory_stress`, the "clean" arm runs `good_prog` and the "contaminated" arm runs `poison_prog = Comp(P,P)`, with **different RNGs and different memories**. That is a **program comparison**, not a purge comparison. Separately, `prune_and_revise` mutates only the semantic/causal dicts, while `execute_ir_program` reads only `candidate_support` — which **pruning never touches**. The tested channel is not causal.

**KSR-25 fix:** memory is **demoted to exploratory**. If kept, it must be: same program, same dev stream, same RNG, memory differs only in the pruning policy; the memory must be the **only** channel that selects candidates; and the purge must be a re-verification of the entry (not a TTL). No gated claim until that exists.

### 2.5 D5 — ADV-12 is a false negative in the audit
The probe greps for the substring `.regime` in `ir_synthesis.py`. The file's **docstring** says "ZERO inspection of `task.regime`", which contains the substring. An AST check shows **0 attribute reads** of `regime` and **0** of `depth_class`. So the engine is clean and the audit was wrong; H19 should have been 13/13.

**KSR-25 fix:** the zero-label audit uses **AST attribute reads**, not substring search. The same instrument is applied to `cain/ksr25/` and is a gated integrity check.

### 2.6 D6 — One truncation broke a gate
`max_tokens=4096` truncated 1/24 calls, so H22 failed even though spend was $0.50 of $2.00.

**KSR-25 fix:** `max_tokens=8192`, structured chunking for long answers, a hard **0 truncations** gate, and a retry-once policy that still leaves the call in the cost ledger.

---

## 3. The mechanism: latent-subgoal mining

For a development target `t` and a known suffix `e` (a primitive, a two-primitive composition, or a library item), two identities hold:

```
t = e ∘ b   with  b = e⁻¹ ∘ t
t = b ∘ e   with  b = t ∘ e⁻¹
```

So for each dev task and each candidate suffix, derive `b`, drop it if already known, and **count how many distinct dev tasks support it**. Admit the highest-support bridges first, up to a reserved capacity.

Why this is legitimate:
- It reads **development labels only** — the same labels KSR-24 uses for training.
- It never reads a sealed target; `mine_bridges` **raises** if a non-dev hash is passed.
- It does not read `regime` or `depth_class` (AST-verified).
- Every admitted bridge is a real behaviour, checked against dev.

Why it is the right RSI step: it is **abstraction discovery**, not answer memorisation. The organism learns the reusable intermediate `m_a ∘ m_b` that makes a whole family of depth-3 targets reachable, rather than one more answer.

---

## 4. Development evidence (not sealed)

Run: `python3 -m cain.ksr25.run --worlds 4 --salts 2` → 8 worlds × 6 arms, 30 s, 0 API calls.
All arms charged exactly 1120 (2×: 2240); `useful_evals` excludes parity filler.

| Arm | Primary | Depth-2 | **Depth-3** | Transfer | Useful evals | Cap / 1k useful | Bridges |
|---|---:|---:|---:|---:|---:|---:|---:|
| `FROZEN` | 0.203 | 0.320 | 0.086 | 0.180 | 1119 | 0.181 | 0 |
| `FROZEN_2X` | 0.289 | 0.402 | 0.176 | 0.215 | 2239 | 0.129 | 0 |
| `RESERVE` (capacity only) | 0.230 | 0.344 | 0.117 | 0.180 | 1120 | 0.206 | 0 |
| **`SG`** | **0.412** | **0.480** | **0.344** | **0.328** | 1116 | **0.369** | 20 |
| `SG_RANDOM` | 0.098 | 0.172 | 0.023 | 0.086 | 1116 | 0.088 | 20 |
| `SG_2X` | 0.457 | 0.512 | 0.402 | 0.402 | 2236 | 0.204 | 20 |

Paired contrasts (n = 8 worlds):

| Contrast | Δ | 95% CI | MDE80 | p (1-sided) |
|---|---:|---|---:|---:|
| SG − FROZEN, depth-3 | **+0.258** | [0.116, 0.400] | 0.169 | 0.0018 |
| SG − FROZEN, primary | **+0.209** | [0.144, 0.274] | 0.077 | 6.1e−5 |
| SG − RESERVE, depth-3 (mechanism, not capacity) | **+0.227** | [0.064, 0.389] | 0.192 | 0.0065 |
| SG − **FROZEN_2X**, depth-3 | **+0.168** | [0.019, 0.317] | 0.177 | 0.016 |
| SG − FROZEN, transfer | **+0.148** | [0.093, 0.204] | 0.066 | 0.0002 |
| SG − FROZEN_2X, efficiency | **+0.240** | [0.180, 0.301] | 0.072 | 1.6e−5 |

**Read this honestly:** the effects are large and directionally consistent, but at n = 8 the MDE is ~0.07–0.19, so every result is `CONFIRMED_UNDERPOWERED`, **not decision-grade**. The sealed run must reach MDE ≤ SESOI.

The capacity control matters: `RESERVE` alone moves depth-3 from 0.086 to 0.117. The mechanism adds another **+0.227** over reserve. Random bridges at the same count **hurt** (0.023), so it is the *content* of the bridge, not the slot.

---

## 5. The sealed KSR-25 design

### 5.1 Arms (6)
`FROZEN`, `FROZEN_2X`, `RESERVE`, `SG`, `SG_RANDOM`, `SG_2X` — same schedule for all, same substrate, same dev stream, same RNG discipline, per-world pairing.

### 5.2 Endpoints
- **Primary:** `sealed_depth3` (32 depth-3 tasks/world) — the bottleneck KSR-24 did not close.
- **Key secondary:** `sealed_primary` (32 d2 + 32 d3), `sealed_transfer` (32 unseen-family), `efficiency_per_1k_useful`.
- **Retention:** `sealed_depth2` non-inferiority (do not trade depth-2 for depth-3).
- **Reported, not gated:** hidden sealed, bridge support distribution, per-generation depth-3 curve, wall-clock.

### 5.3 Hypotheses and SESOI
| ID | Hyp | SESOI |
|---|---|---:|
| H01 | SG > FROZEN on depth-3 | 0.05 |
| H02 | SG > FROZEN on primary | 0.04 |
| H03 | SG > RESERVE on depth-3 (mechanism beyond capacity) | 0.05 |
| H04 | SG > **FROZEN_2X** on depth-3 | 0.05 |
| H05 | SG > FROZEN on transfer | 0.04 |
| H06 | SG > FROZEN_2X on capability per 1k **useful** evals | 0.03 |
| H07 | SG non-inferior to FROZEN on depth-2 | −0.03 |
| H08 | exact charged parity (1120/2240 every row) | gate |
| H09 | zero-label AST audit (0 `.regime`, 0 `.depth_class`) | gate |
| H10 | subgoal leakage guard (sealed hash → refusal) | gate |
| H11 | offline verifier + 12-vector tamper suite | gate |
| H12 | live model: 0 truncations, headroom tasks, cap respected | gate |

### 5.4 Power (RSD-1 rule: no MDE, no seal)
KSR-24's measured paired SD on depth-3 is **0.1284** (n = 64). At **2 salts × 64 worlds = 128 worlds**:

```
MDE80 = 2.8016 × 0.1284 / sqrt(128) = 0.0318
```

That is below the 0.05 SESOI, so a null on H01 is **decision-grade**. If the observed SD is larger, the run reports the realized MDE and the verdict is `UNDERPOWERED`, not a win.

### 5.5 Decision rule (four outcomes, RSD-1)
`CONFIRMED_DECISION_GRADE` (p < .05, Δ ≥ SESOI, MDE ≤ SESOI) · `CONFIRMED_UNDERPOWERED` (p < .05, Δ ≥ SESOI, MDE > SESOI) · `INFORMATIVE_NULL` (not significant, MDE ≤ SESOI) · `NEGATIVE` (significant, Δ < 0) · `UNDERPOWERED` (not significant, MDE > SESOI). Holm–Bonferroni across H01–H07.

### 5.6 Sealed protocol order
1. Freeze `KSR25_PREREGISTRATION` + hypothesis SHA + two committed salts.
2. Run Track 1 (no API). Write rows.
3. Run Track 2 (API) under a hard cap; write the call ledger.
4. Run the **zero-import** offline verifier; run **12 tamper vectors**.
5. Run FALSEWORK (REAL expected), KEYSTONE Guard, PROOFLOOP `bwrap --unshare-all`.
6. Run the AST zero-label audit and the leakage guard.
7. Only then build the manifest, sign, and request the OMEGA seal.
8. Publish the negative rows and the limitations on the same surfaces.

---

## 6. "Fix everything": defect → control table

| KSR-24 defect | KSR-25 control | Gate |
|---|---|---|
| H04 compute confound | same schedule; charged + useful evals; 2× control | H04, H08 |
| Depth-3 unreachable | mined dev subgoals, reserved capacity | H01, H03 |
| Random capacity may look like mechanism | `RESERVE` and `SG_RANDOM` controls | H03 |
| Memory purge test invalid | memory demoted; same-program re-verification design | exploratory |
| ADV-12 substring false negative | AST attribute audit | H09 |
| 1/24 truncation | 8192 tokens, chunking, 0-truncation gate | H12 |
| Track 2B saturated | headroom filter < 0.80 one-shot | H12 |
| Parity filler hides work | `useful_evals` and per-1k-useful efficiency | H06 |
| Admission overfits dev | report admission rule; test frequency filter as an ablation | secondary |
| Single-host, no outsider | reviewer packet + signed attestation call | external |

---

## 7. Track 2 (live model) — only after Track 1 is decision-grade

- **Model:** `claude-sonnet-5-5`, `max_tokens=8192`, hard cap **$1.00** (KSR-24 used $0.50 of $2.00).
- **Task suite:** 16 systems tasks filtered by a **pilot one-shot baseline < 0.80**. If fewer than 8 survive, widen the suite; never test a saturated set and call it a null.
- **Design:** per-task paired McNemar (one-shot vs CAIN loop), 3 seeds, report per-task baseline. H16 requires a **strict** improvement on tasks the one-shot arm fails at least once.
- **Kill rule:** if the suite is still saturated, publish `NOT_TESTABLE_HEADROOM` and do **not** claim RSI on systems tasks.

---

## 8. What would falsify KSR-25

- `SG` fails to beat `FROZEN` or `RESERVE` on depth-3 at MDE ≤ 0.05.
- `SG` beats `FROZEN` but not `FROZEN_2X` on depth-3 (the KSR-24 failure repeats).
- `SG_RANDOM` matches `SG` at equal bridge count (the content is not the mechanism).
- Any sealed target reaches `mine_bridges` (leakage).
- The AST audit finds a `regime`/`depth_class` read in the synthesis path.
- The offline verifier or tamper suite fails.
- The live suite is saturated (then H12 is `NOT_TESTABLE`, not a win).

If any of the first three happens, publish a **BLOCKED** record and stop the subgoal line. Do not substitute a new microcosm.

---

## 9. Cost, runtime, stop rules

| Item | Estimate |
|---|---|
| Track 1, 128 worlds × 6 arms | ~8–12 min on this host (8 worlds ≈ 31 s) |
| Offline verifier + tamper | < 2 min |
| Track 2 API | ≤ $1.00 hard cap, ≤ 24 calls |
| Total | one afternoon, no customer data |

**Stop rules:** no sealed run until the freeze, salts and MDE are committed; no claim from the dev smoke; no OMEGA seal until the pre-sign verifier passes; no public surface until the seal.

---

## 10. Honesty invariants (do not override)

- KSR-24 is the **baseline**, not a victory lap: its H04 is not supported and its depth-3 is not won.
- The dev numbers in §4 are **development smoke**, not sealed evidence; they are `CONFIRMED_UNDERPOWERED`.
- The mechanism is **operator-declared** (suffix vocabulary, support rule, reserve size); the organism discovers *which* bridge, not a new algebra.
- Subgoal mining uses **dev labels only** and refuses sealed hashes.
- Capacity reservation is a **separate** effect and is controlled (`RESERVE`).
- Constructed substrate; one host; same team; **0 external reproductions**; no third-party audit.
- `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`.
- Team: Vincent Noriega (founder) and his two co-founders — never a one-person effort.

---

### Commands

```bash
# dev smoke (not sealed)
python3 -m cain.ksr25.run --worlds 4 --salts 2 --out artifacts/ksr25/DEV_REPORT_8.json

# record-level offline verification
python3 -I cain/ksr25/verify_ksr25_offline.py artifacts/ksr25/DEV_REPORT_8.json

# tests
python3 -m pytest tests/test_ksr25.py -q

# isolation proof
bwrap --unshare-all --ro-bind / / --dev /dev --proc /proc --tmpfs /tmp \
  /usr/bin/python3 -I cain/ksr25/verify_ksr25_offline.py artifacts/ksr25/DEV_REPORT_8.json
```

---

## 11. Sealed result (added after the run)

**OMEGA-000001653 ALLOWED** · bundle `ksr25-latent-subgoal-rsi-2026-12-02` · Merkle `dbb7d181ab9fc9a74dabf654baee98f50a6e16b2b91d516e2d917d5357f881a5` · verifier **89/89** · tamper **12/12** · FALSEWORK **REAL** · KEYSTONE **clean** · PROOFLOOP **bwrap 89/89** · API **$0.00**.

Frozen confirmatory campaign: 2 salts × 64 worlds = **128 worlds**, 6 arms, **768 rows**, exact charge parity 1120/2240, freeze SHA `b122cccf…`.

| Arm | Primary | Depth-2 | **Depth-3** | Transfer | Cap/1k useful |
|---|---:|---:|---:|---:|---:|
| `FROZEN` | 0.2001 | 0.3032 | 0.0969 | 0.1924 | 0.1787 |
| `FROZEN_2X` | 0.2708 | 0.3699 | 0.1716 | 0.2439 | 0.1209 |
| `RESERVE` | 0.1818 | 0.2913 | 0.0723 | 0.1787 | 0.1623 |
| **`SG`** | **0.3956** | **0.4556** | **0.3357** | **0.3274** | **0.3545** |
| `SG_RANDOM` | 0.0992 | 0.1772 | 0.0212 | 0.1099 | 0.0889 |
| `SG_2X` | 0.4254 | 0.4878 | 0.3630 | 0.3633 | 0.1903 |

| Hypothesis | Δ | 95% CI | MDE80 | Verdict |
|---|---:|---|---:|---|
| H01 SG − FROZEN, depth-3 | **+0.2388** | [0.2079, 0.2697] | 0.0438 | **CONFIRMED_DECISION_GRADE** |
| H02 SG − FROZEN, primary | **+0.1956** | [0.1746, 0.2165] | 0.0296 | **CONFIRMED_DECISION_GRADE** |
| H03 SG − RESERVE, depth-3 | **+0.2634** | [0.2357, 0.2912] | 0.0393 | **CONFIRMED_DECISION_GRADE** |
| **H04 SG − FROZEN_2X, depth-3** | **+0.1641** | [0.1300, 0.1981] | 0.0482 | **CONFIRMED_DECISION_GRADE** |
| H05 SG − FROZEN, transfer | **+0.1350** | [0.1129, 0.1571] | 0.0313 | **CONFIRMED_DECISION_GRADE** |
| H06 SG − FROZEN_2X, efficiency | **+0.2336** | [0.2178, 0.2494] | 0.0223 | **CONFIRMED_DECISION_GRADE** |
| H07 depth-2 non-inferiority | **+0.1523** | [0.1306, 0.1741] | 0.0308 | **CONFIRMED_NONINFERIOR** |

**The KSR-24 failure is closed:** at 1× charge, mined subgoals beat a 2× no-subgoal arm on depth-3 by **+0.164**, with MDE below the 0.05 SESOI. Capacity reservation alone (`RESERVE`) does **not** explain it (0.0723); random bridges at the same count are far worse (0.0212).

**What remains unestablished:** constructed substrate; one host; deterministic agents, not LLM agents; the suffix vocabulary/support rule/reserve size are operator-declared; near-transfer only; **0 external reproductions**; no third-party audit; Track 2 (live model) was not run (API cap $0). `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`.

---

## 12. Post-seal live bound (KSR-25-L) — the claim is conditional

One `claude-sonnet-5-5` call (388 input / 976 output tokens, estimated **$0.0158**, cap $0.50) was asked to critique the record and author 12 held-out depth-3 targets whose motif pair need not appear in development. CAIN validated every triple and evaluated 16 worlds.

**Result: `UNSEEN_BRIDGE_TRANSFER_NOT_SUPPORTED`.** SG **0.0052**, FROZEN 0.0000, FROZEN_2X **0.0052**, SG_RANDOM 0.0000.

The model's own falsifier was right: the gain is a **dev-exposed bridge lookup**, not an arbitrary compositional rule. KSR-25's sealed result therefore holds for the target distribution KSR-24/KSR-25 generate, and **not** for unseen bridges. This is a bound on the claim, published on the page, snapshot, RSI record and SQ10.

**Next loop (KSR-26):** self-generated bridge curriculum. Generate pseudo depth-3 targets from primitive compositions, mine bridges for **all** 90 motif pairs (not only the dev-exposed 8), admit under a diversity objective, and test transfer to model-authored/unseen pairs against a matched-compute control. Pass condition: the unseen-bridge lift over the matched control is positive at MDE ≤ SESOI; otherwise publish the bound and stop the line.

**Honesty:** no "maximum" or "ultimate" RSI is claimed. The measured state is: one decision-grade depth-3 mechanism, bounded to its training distribution, with 0 external reproductions.

## 13. Post-seal bound 2 and the KSR-26 loop

Using the sealed SG libraries, a **full bridge basis** `{m_a∘m_b}` over every motif already in the library, with capacity ignored, solves **0.385** of the 12 model-authored targets (SG measured 0.0052; 2× 0.0052). Mean motifs per world **7.88**, mean bridges **63.38**.

**Reading:** storing every bridge does not fix unseen targets, because the target also needs `m_c` and the library does not contain every motif. The binding constraint is **motif coverage**, not bridge storage.

**KSR-27 (next loop; KSR-26 is a concurrent peer’s model-invented-miners study):** motif coverage + a two-level closure. Store prims and a broad motif set, compose a bridge on demand from two stored motifs, then compose again with the suffix. Pre-register the closure depth and the matched-compute control. Pass condition: positive lift on unseen pairs at MDE ≤ SESOI; otherwise publish the bound and stop.

**Honesty:** KSR-25 now has two measured bounds (unseen-bridge transfer 0.0052; full-basis ceiling 0.385). No "maximum" or "ultimate" RSI is claimed.

## 14. Post-seal bound 3: information present, budget binding

Two-level closure over primitives (64 motifs, up to 4,096 bridges) solves **12/12 (1.0)** model-authored targets on all 8 sealed SG worlds. The sealed 1,120-evaluation budget cannot precompute that basis; the failure is **budget/storage**, not missing information.

**KSR-27 design (budgeted two-level closure; renamed to avoid the concurrent KSR-26):** arms at 1,120 / 2,240 / 4,480 evaluations; each builds as much of the motif/bridge basis as its budget allows under a deterministic order, then searches; controls are SG and random at the same budget. Primary endpoint: solve rate on unseen-pair targets. Report the solve-rate-vs-budget curve and the break-even. No claim beyond the curve.

## 15. Budget curve (KSR-27 premise), measured

Structural two-level solver over 8 worlds × 12 model-authored unseen targets:

| Evaluations | Solved rate |
|---:|---:|
| 1,120 | **0.50** |
| 2,240 | **0.74** |
| 4,480 | **1.00** |
| 8,192 | 1.00 |

Full basis = 64 motifs + 4,096 bridges = **4,160** evaluations. At KSR-25's own 1,120 budget this solver solves 0.50 where SG solves 0.0052.

**This is a structural solver, not learned RSI.** It enumerates and looks up. KSR-27's actual question is whether the basis can be built or compressed far below 4,096 enumerations (learned motif coverage, hierarchical closure) with a matched-compute control. Until that exists, the honest claim is a budget bound, not “maximum RSI.”

## 16. Frontier: two decompositions per target, 4,096 is the guarantee

Each of the 96 measured (world, target) pairs has exactly **2** valid `(bridge, motif)` decompositions. Exact random-order coverage is `1 - C(4094,N)/C(4096,N)`: 0.449 at 1,056, 0.780 at 2,176, **1.000** at 4,096. The measured deterministic order is 0.50 (above 0.449) and 0.74 (slightly below 0.780); order helps early but is **not a guarantee** below the full basis.

**Conclusion of the loop:** under the materialized protocol, 4,160 evaluations is the minimum for a guarantee on arbitrary unseen targets; 1,120 buys 0.50 and 2,240 buys 0.74 with a favourable order. Beating this requires **new information** (a learned prior or external labels), not more repetitions of the same experiment. That is the only honest path to a larger effect.

## 17. Space-time frontier: store 64, compose 4,096 at inference

| Protocol | Stored evals | Inference per target | Unseen solve |
|---|---:|---:|---:|
| Materialized | 4,160 | 64 lookups | **1.00** |
| Compressed | **64** | 4,096 bridge compositions + 64 lookups | **1.00** |
| Materialized at KSR-25 budget | 1,120 | 64 lookups | **0.50** |

The compressed protocol is not a free gain: it moves the 4,096 compositions from storage to query time. If inference is unpriced, 64 stored motifs suffice for 1.00; if inference is priced, the 1,120/2,240/4,480 curve is the bound. Any claim must state which cost is counted.

**This closes the measured frontier of the KSR-25 line.** The remaining path to a larger effect is new information (learned prior or external labels), not another repetition.

## 18. KSR-27: powered replication on 48 model-authored targets

One API call (236 input / 1,265 output tokens, estimated **$0.0197**, cap $0.30) authored 48 fresh unseen targets; CAIN validated them; 8 worlds × 3 budgets; three orderings.

| Evaluations | Lexicographic | Model prior | Random |
|---:|---:|---:|---:|
| 1,120 | **0.4219** [0.3735, 0.4718] | 0.3958 | 0.4115 |
| 2,240 | **0.7839** | 0.7344 | 0.7318 |
| 4,480 | **1.0000** | 1.0000 | 1.0000 |

H1 replication **true**; H2 ceiling **true**; H3 monotone **true**; **H4 model prior false**. Verdict `BUDGET_CURVE_REPLICATED_PRIOR_NULL`.

**The model prior does not beat lexicographic**, and random order is within 0.01. The curve is structural. The maximum measured effect is still **1.00 at 4,480**; a larger effect needs external data or a new information source, not another ordering. This is an unsealed development result.

## 19. Cross-lineage convergence (KSR-26) and the final ceiling

KSR-26 (concurrent session) had `claude-sonnet-5-5` write and revise a latent-subgoal miner for 3 generations, scored on 128 sealed worlds. Final generation depth-3 **0.3469**; SG **0.3357**; difference **−0.0032** (MDE 0.0506, `UNDERPOWERED`). The model-written miner does **not** beat the deterministic miner; its gain over frozen is the same bridge mechanism.

Three independent lines now agree:

| Line | Result |
|---|---|
| KSR-25 deterministic subgoal miner | 0.3357 depth-3; +0.1641 vs 2× |
| KSR-26 model-invented miner | 0.3469; −0.0032 vs SG, underpowered |
| KSR-27 powered budget curve, model prior | 0.4219 / 0.7839 / 1.0000; prior null |

**Final measured ceiling:** 1.00 at 4,480 stored evaluations, or 64 stored motifs + 4,096 inference compositions. No model invention, ordering, or prior tested here moves it. A larger effect requires external data or a new information source — not another local loop.

## 20. KSR-28: the cap was allocation, not information

The KSR-25 library was capped at 32 entries and filled with mined macros. Native depth-3 actually needs **8 primitives + 10 motifs + 8 bridges = 26 entries**.

| Basis | Entries | Native depth-3 |
|---|---:|---:|
| KSR-25 SG | 32 | 0.3164 |
| KSR-28 dev-fitted (bridges mined from dev, motifs greedy on dev) | **26** | **0.9707** |
| Oracle (hidden motifs) | 26 | **1.0000** |

At the **same 1,120 charge**, the dev-fitted compact basis solves **0.9707** of native depth-3, a **+0.654** absolute gain over SG. The remaining 0.0293 gap is motifs that never appear in dev.

**This is the strongest measured effect in the line.** It is a 16-world measurement, not a sealed campaign, and it is bounded to the native generator. The KSR-25 sealed claim remains unchanged; KSR-28 explains why it plateaued.

## 21. KSR-29: universal basis — 0.9824 discovered, 1.0000 oracle

Holding all 64 primitive-pair motifs plus 16 dev-mined bridges (88 entries) solves **0.9824** of native sealed depth-3 across 16 worlds at only **88 charged compositions** (budget 1,120). SG solves 0.3164. The last 0.0176 is one world whose bridge never appeared in dev; the oracle basis (true motifs + bridges) is 1.0000.

This is the maximum **discovered** effect measured in the line, and it is a 16-world measurement, not a sealed campaign. The 32-entry cap was the binding constraint; 88 compositions are affordable.
