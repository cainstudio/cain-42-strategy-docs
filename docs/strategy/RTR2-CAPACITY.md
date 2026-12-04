# RTR-2 — the capacity ceiling, and the trinity audit that found a stub

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

## Why this phase exists

RTR-1 (OMEGA seal pending at the time of writing, bundle `rtr1-retention-rsi-2026-12-04`)
measured the blocker at six generations: with an identical mining budget, an
unconstrained library reached sealed primary **0.576** while recency-64 reached
**0.188** (paired **+0.388**). The loop is not blocked by search power; it is
blocked by deleting what it learned.

RTR-2 asks the next decidable question: **where does the capacity curve stop
paying, and does a larger library keep compounding after generation six?**

## The trinity, run as one cycle

| Gate | What it did | Result |
|---|---|---|
| **FALSEWORK** | deterministic fabrication scan over every `cain/retention_rsi/*.py` and `cain/rtr2/*.py` | 7/7 REAL (RTR-1), RTR-2 REAL |
| **KEYSTONE** | guard check per file plus an independent reference test for the repaired probe | all clean; the test pins the defect |
| **PROOFLOOP** | RTR-1's own verifier copied to a fresh directory and run inside `bwrap --unshare-all` | **93/93**, network **NET_BLOCKED** |

### The real defect the trinity found

RTR-1's `poison_probe` is a **stub**:

```python
def poison_probe(world, lib, g):
    ...
    return {"trust_admitted": 1,
            "verified_admitted": 1 if S.capability(...) > base + 1e-12 else 0}
```

It returns `trust_admitted: 1` unconditionally, never stores the forged claim,
and never re-executes it. `verified_admitted` is a capability delta, not a
verification. So RTR-1's "verified retention rejects poison" gate measured
nothing.

RTR-2's probe forges a bridge whose witness does **not** re-derive, admits it
under a trust policy, and re-executes it under the verified loader:

```python
true_item = S.then(t, S.inv(e))
fake = np.roll(true_item, 1)          # witness no longer reproduces
trust_admitted = 1                    # a trust policy stores it
verified_admitted = 0                 # recomputation rejects it
```

The independent test `tests/test_rtr2.py::test_rtr2_probe_rejects_a_forged_witness`
pins both sides.

### The second defect: the gate, not the science

RTR-1's `G09_negative_preserved` requires **at least one negative outcome** in
the dossier. An all-CONFIRMED dossier therefore fails the gate. A gate must not
manufacture a negative; it must preserve one **if it occurs**. RTR-2 records
`G09` as `PASS` when every outcome is a legal four-outcome verdict, and reports
the actual counts.

## RTR-2 design

- **Substrate:** the verified KSR-24 permutation world; 64 sealed primary + 32
  depth-3 + 32 transfer + 48 held-out development tasks per generation.
- **Budget:** identical mining width for every arm (32 new items, then 16 on the
  second pass), 10 generations.
- **Arms:** `FROZEN`, `REC64`, `REC256`, `GROW` (1024), `UTILITY64`, `UTILITY256`.
- **Scale:** 2 committed salts × 96 worlds × 6 arms × 10 generations =
  **11,520 generation-experiments**; ~1.5M sealed task evaluations; 0 model calls.
- **Decision rule:** paired, SESOI 0.05, Holm over gated hypotheses, the
  four-outcome rule (`CONFIRMED / INFORMATIVE_NULL / UNDERPOWERED / NEGATIVE`).

## What this is not

Constructed permutation microcosms; deterministic mechanisms, not LLM agents.
Capacity is counted in library items; storage and latency are not priced. One
host; two salts; **no external reviewer, no third-party audit, 0 external
reproductions**. A capacity result is not general or recursive intelligence, and
Level E is not established.

Team: Vincent Noriega (founder) and his two co-founders — never a one-person
effort.
