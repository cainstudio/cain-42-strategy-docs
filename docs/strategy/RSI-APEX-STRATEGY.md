# RSI-APEX — the strategy to make the RSI record decidable, then external

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

## The state we start from (2026-11-30)

| class | studies |
|---|---|
| VERIFIED_BOUNDED | 259 |
| NEGATIVE | 105 |
| PARTIAL | 39 |
| REPORTED | 52 |
| MEASURED | 11 |
| UNCLASSIFIED | 40 |

The RSI-specific record is narrower than the count:

- **First-order RSI is real and replicated** (inheritance): PRS-1 +25/+24 verified capabilities; SYNTH-2 +0.103 at B=2; COE-1 0.81→1.000; ACE-2 0.144→0.652.
- **Second-order RSI is contested**: PRS-1 `NOT_SUPPORTED`; SYNTH-2 H2 failed; META-1 compounding not supported; IOP-2/ORG-1 RSI-3 plateau; CLW H2/H3 failed at equal budget. ACE-2/COE-1/CIC-6 are positive but single-step.
- **Collective advantage is a measured FAIL**: E425-L, CLR and META-1 all equal an equal-content single.
- **External validity is thin; independence is zero**: 0 external reproductions, 0 reviewer attestations.

## The diagnosis (measured, not argued)

**RSD-1 — the RSI Decidability Docket** (OMEGA-000000995) re-analysed 50 matched contrasts
over 1,952 paired units from the four row-level RSI studies:

- **80.0%** are **UNDERPOWERED** to detect a 5-point effect at the n used.
- **Median MDE = 16.4 points.**
- 13 CONFIRMED, **7 decision-grade**, 4 INFORMATIVE_NULL, 1 SIGNIFICANT_BELOW_SESOI,
  4 IDENTICAL_BY_CONSTRUCTION.

Consequences:

1. PRS-1's inheritance effect is decision-grade and replicated (+0.300 / +0.313).
2. PRS-1's **structure-vs-random control was never decidable** (+0.0125 / −0.0625, MDE 0.080 / 0.092).
   The published "random is at least as good" reading is not a decisive test.
3. Two PRS-1 "moves" are **identical by construction** (sd=0, d=0), so their nulls are structural.
4. META-1's later moves are small, not absent: G3 vs G2 is underpowered per lineage and
   significant but below 5 points pooled (+0.041); G4 vs G3 is an informative null (−0.004).
5. Most CMP-1/XGR-1 contrasts cannot decide a 5-point effect at 24–36 units.

**Therefore: the binding constraint is decision quality, not search power.** Adding capability
without adding resolution produces ties and winner's-curse artefacts, then reads them as
"negative" or "positive" when the design could not tell.

## The four tracks

### A. Decidability layer (done: RSD-1; keep it as a gate)
Every future RSI study must state, before freezing:
- the SESOI on its metric,
- the paired unit,
- the MDE at its planned n,
- the n required for 80% power,
- the four-outcome rule: `CONFIRMED / INFORMATIVE_NULL / UNDERPOWERED / NEGATIVE`.

**Rule: no MDE, no seal.** A tie is a design failure, not a result.

### B. One decisive, powered second-order test
Settle "does the improvement process improve?" with:
- paired common random numbers across arms (same worlds),
- **equal total evaluations** (not equal per-generation),
- a random-generalisation control and a compute-matched arm,
- fresh salts and the n from Track A for 80% power at δ=0.05,
- a pre-registered four-outcome decision.

If negative, publish a decisive negative. That is worth more than ten microcosm wins.

### C. External validity on a real benchmark
`data/frontier_benchmarks/` already holds CLADDER (10,560 questions), HumanEval,
ARC-AGI-1/2 and LiveCodeBench. Run the ACX/ORG-1 cycle on the **official CLADDER test
split**, sealed and held out, with the real-benchmark score as the endpoint. Then HumanEval
if a code actor is available.

### D. Independence (parallel, cheap)
One-hour reproduction packet; three named external reviewers; publish attestations
unedited, including "failed to reproduce." One external signature changes the status of
everything above it.

## Sequencing

| when | what | gate |
|---|---|---|
| week 1 | Track A (RSD-1) and the study gate | done: 995 ALLOWED |
| weeks 2–3 | Track B powered meta test | a decision, not a tie |
| weeks 3–5 | Track C real CLADDER test split | one real-benchmark number |
| parallel | Track D reviewer packet | ≥1 external attestation |

## Stop rules

- No new constructed family unless the mechanism cannot be tested on a real benchmark.
- No single-salt claim.
- No "RSI" label on a single-step gain.
- No unpowered null presented as evidence against.
- No new dashboard/page until B or C produces a number.

## What "maximum" honestly means

There is no unbounded "ultimate limit" to claim. The maximum defensible version of a
fully evolved RSI programme is: **a claim that survives a real benchmark, a pre-registered
powered design, and an independent reviewer.** We now have the decision layer that tells
us which claims can reach that bar. The next three tracks buy the bar itself.

## Update 2026-11-30 — RSD-1 → SIA-1, and speed

- **RSD-1 (seal 995):** 80.0% of 50 matched RSI contrasts are underpowered to detect 5 points; median MDE 16.4. First-order inheritance is decision-grade; the structure-vs-random control was never decidable; two PRS moves are identical by construction.
- **SIA-1 (seal 1001):** adaptive allocation shifts the 80% frontier from **0.194** (fixed) to **0.159** (SIA) at an equal 960-evaluation budget. At δ=0.10, SIA has 0.408 power, precision 1.000 and 0 false promotions; halving is best at δ=0.20 (0.988). No policy dominates — the next cycle composes the two regimes.
- **Speed:** the exact SIA kernel is **986× cold / 1,782× warm** with **0 mismatches**; record verification is **616×**; RL-2D exact repeat is **0.38 s** (cold 28.0 s). Warm reuses frozen inputs; cold includes 20.7M paired draws.
- **Squares:** SQ04 = SIA-1, SQ07 = RSD-1; all 15 `VERIFIED`; the speed-cycle block is on all nine changelog pages.
- **Next:** SIA-2 on a sparse K=40 regime (three real changes), then the official CLADDER test split.

## Update 2026-11-30 — SIA-2, sparse discovery

At K=40 with three real changes and a fixed 2,400-evaluation budget, **sequential halving finds 1.71/3 at δ=0.20** (fixed 1.05, screen 0.96) at **99.5% precision**, and **2.56/3 at δ=0.25**; δ=0.15 remains below the frontier (0.61/3). Seal **1004**, 6/6 hypotheses. The sparse recall instrument is halving; the screen is precise but under-spends. Next: same design on the official CLADDER test split, then a reviewer.


## Update 2026-12-02 — KSR-28P, one governed memory across missions

**KSR-28P (OMEGA-000001661)** asks whether the loop compounds across four independent
missions when the only channel is one signed, hash-chained memory. At an identical
1,280-evaluation budget per arm, 76 paired worlds (MDE 0.0495):

- **Evolved loop (64-item memory) 0.3998** cumulative depth-3 vs **0.0634** amnesia
  (**+0.3364**) and **0.1202** for the same loop on a 32-item memory (**+0.2796**).
- **Capacity is the binding constraint**, not the search rule.
- **Mining adds +0.0942 beyond carrying verified content**; retention on mission 0 is
  **0.3999** vs **0.0196** with amnesia (**+0.3803**).
- **Verified loads beat a signed insider by +0.0445** — real, replicated and **below the
  0.05 SESOI**; published as UNDERPOWERED, not relabelled.
- 26,121 signed memory entries, all chains and signatures verified, all entries grant no
  authority; tamper 12/12 rejected; clean-copy verifier 89/89.

Verdict **`PERSISTENT_GOVERNED_MEMORY_RSI_PARTIAL`** (4/5 gated). The next binding question
is no longer "does memory help" but **how much capacity and which retention policy** the
loop needs before it compounds without a frontier trade.

`AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`
