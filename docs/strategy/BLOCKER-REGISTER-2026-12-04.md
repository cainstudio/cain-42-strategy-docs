# Blocker register — 2026-12-04

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Every blocker the RSI line has measured, with its state after this cycle. "FIXED" means a
code or evidence change is on the branch and re-verifiable. "EXTERNAL" means no amount of
code can clear it; the owner action is named. A blocker is never marked fixed by relabelling.

| # | blocker | measured evidence | state | what clears it |
|---|---|---|---|---|
| B1 | the RSI loop is capacity-limited | RTR-2: 64 → 256 → 1024 items gives 0.125 → 0.517 → 0.795, but the "1024" arm only stored **480** | **ADDRESSED** — CAPX-1 fills 1,440 items (K=192 × 5 gens) and measures 256/1024/2048/uncapped; RTR-2's 480-item gap is disclosed | a filled ≥2,048-item run completing (in progress) |
| B2 | better selection is not the lever | RSI-CAP-1: selection INFORMATIVE_NULL; RSI-LOOP-1: H3 INFORMATIVE_NULL | **MEASURED (negative)** — stop funding selectors; fund capacity | a selector that beats random *and* capacity at equal budget |
| B3 | deeper macros do not help | RSI-REP-2: chunks 5.30 vs pairs 8.22 at cap 24 | **MEASURED (negative)** | a representation that beats pairs at matched size |
| B4 | external benchmark | ARC-AGI-2 official public eval **0/120**, training 47/1000 | **EXTERNAL — FAILED** | a non-saturated external benchmark or a customer workload |
| B5 | independent review | **0** attestations | **EXTERNAL** | a reviewer runs `name-review-packet-2026-12-04/verify_packet.py` and signs |
| B6 | third-party audit | **0** | **EXTERNAL** | a contracted audit of the evidence chain |
| B7 | customer workload | harness exists, **0** customer runs | **EXTERNAL** | a paying customer runs `python3 -m cain.customer_harness.run` |
| B8 | PROOFLOOP live execution | status readable; an on-demand round returned **HTTP 503** | **EXTERNAL (service)** | the live endpoint returns 200; recorded, never converted to a pass |
| B9 | closure computation at scale | the reference closure is O(n²); 2,000 items timed out | **FIXED** — exact vectorised inverse-composition check (hash + byte verify), validated against the reference on every world | a larger independent run |
| B10 | evidence not discoverable | new studies only in the main repo | **FIXED** — four focused GitHub repos published, each with its own verifier and INDEX | — |
| B12 | model-test campaign | Anthropic returned **HTTP 400: credit balance too low** after the 240-repair campaign spent $0.2484 | **EXTERNAL (billing)** | top up the key; the pipeline is built and smoke-tested |
| B11 | name overclaim | "AGI" asserted from constructed microcosms | **GUARDED** — NAME-1 docket `NAME_AS_AGI_NOT_SUPPORTED`, four gates named | all four gates true, with external evidence |

## The four external gates, restated

1. an external non-saturated benchmark **or** a paying customer's real workload;
2. one signed independent reviewer attestation;
3. a third-party audit;
4. replication of an AGI-scale capability outside this repository.

Gates 1–4 are **not code**. The packet (`cain-42-name-evidence`), the harness
(`cain/customer_harness`) and the verifiers are the maximum this side can prepare.

## What this cycle changed

- 34,560 + 15,360 + 46,080 sealed evaluations across REP-2, CAP-1 and LOOP-1.
- A fresh-salt replication of the scoped superorganism property (**43/48 vs 0/48**, p = 1.14e-13).
- An external benchmark result at **0/120**, published rather than hidden.
- An exact, vectorised closure that makes a ≥1,440-item memory measurable.
- Six focused GitHub repositories with the evidence and its verifiers.
- A model-backed repair campaign: 240 tasks, **240 verified by an independent hidden test**,
  0 rejected, **$0.2484** spent under a $2.00 hard cap (never unbounded).

**Nothing here changes the AGI verdict.** The intelligence results remain early and bounded,
and that sentence travels with every artifact.
