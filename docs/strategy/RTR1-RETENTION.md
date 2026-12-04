# RTR-1 — Retention, not search, gates multi-generation RSI

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`
**Seal:** OMEGA-000001918 ALLOWED
**Bundle:** https://clawx.click/evidence/rtr1-retention-rsi-2026-12-04/
**Page:** `/rtr.html` · **Claim:** `C-RTR1` · **Entity:** FIRME AI CORPORATION

## The question

KSR-34 left a wall: its six-generation improver beat FROZEN and 2×-compute but only tied the
strongest fixed operator, and it kept `lib[-cap:]` — recency truncation. KSR-28P independently
found capacity binding. **Is the multi-generation wall in the search, or in what a bounded
memory keeps?**

## The answer

At an identical mining budget and substrate, an unconstrained library reaches sealed primary
**0.576** while recency-64 reaches **0.188** (paired **+0.388**, 95% CI 0.371–0.404, MDE 0.024).
The 32/64/128/unbounded capacity curve rises monotonically. A greedy held-out-coverage policy
beats recency (**+0.086**) but recovers only part of the loss; keeping the *earliest* 64 beats
keeping the newest (**+0.125**). Doubling the mining budget does not help (1× utility is
+0.109 *better* than 2×).

**The loop is not blocked by search power; it is blocked by deleting what the loop learned.**

## Scale

10,368 generation-experiments (2 committed salts × 96 worlds × 9 arms × 6 generations),
~1.82M sealed task evaluations, 192 paired worlds, 742 s, 0 model calls, $0 API.

## The trinity, run together

| gate | result |
|---|---|
| FALSEWORK | REAL, 0 findings over 7 files |
| KEYSTONE | fix-safety ok; reference test fails on the original, passes on the fix |
| PROOFLOOP | clean copy verifies 93/93; a semantic tamper is rejected |

The before/after statistics sources are withheld under the IP rule; SHA-256 in `TRINITY_GATES.json`.

## Real fixes shipped with this phase

`cain/ksr34/core.py`: the as-shipped analysis had a zero-width 95% CI (the `_t_ppf` tail trap)
and an unreachable `NEGATIVE` (upper-tail p). Both are fixed at the source and pinned by
`tests/test_rsi_stats_fixes.py`. The per-generation governed-memory path was silently disabled by
a `tenant=None` guard and silent `except: pass`; it now writes under the memory's tenant and counts
rejected writes.

## What is not claimed

Constructed permutation substrate; deterministic mechanisms, not LLM agents; one host; no external
reviewer, no third-party audit; capacity is counted in items, storage/latency unpriced; Level E not
established. Team: Vincent Noriega (founder) and his two co-founders.
