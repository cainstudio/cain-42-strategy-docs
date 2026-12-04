# RTR-2 — Distillation does not recover a bounded library

**Seal:** OMEGA-000001957 ALLOWED · **Bundle:** https://clawx.click/evidence/rtr2-distillation-2026-12-04/
**Page:** `/rtr2.html` · **Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

## Question

RTR-1 showed capacity is the binding constraint on multi-generation RSI. Can **composition**
compress a 144-item library into 64 items without losing capability?

## Answer — no

At an identical search budget and substrate:
**DISTILL64 0.191**, recency-64 **0.199**, utility-64 **0.275**, unbounded **0.581**.
Distillation at 128 reaches **0.297**. Non-inferiority to the unbounded library fails on both
bounds. Composing two items does not preserve the two distinct capabilities a sealed task may need.

**A sealed negative.** The law: *capability lives in the diversity of the library, not in its count;
composition is not compression.*

## Scale

8,064 generation-experiments, ~1.24M sealed task evaluations, 192 paired worlds, 0 model calls.

## What this rules out and what it points at

It rules out naive pairwise composition as the repair. The next mechanism must preserve
**distinct behaviours** at the bound — hierarchical memory, a behaviour index over an unbounded cold
store, or a partitioned store with per-partition capacity — not merge items into one.

Team: Vincent Noriega (founder) and his two co-founders.
