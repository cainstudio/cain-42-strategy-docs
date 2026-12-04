# The four external gates that would complete the name

**Date:** 2026-12-04
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

The name has two parts. The record supports one of them:

- **"superorganism"** — supported, narrowly: a governed collective is correct under
  Byzantine error at matched label cost. E356 (2026-11-26) and its fresh-salt replication
  **E356R** (2026-12-04, 43/48 vs 0/48 on both salts, exact McNemar p = 1.14e-13).
- **"AGI"** — not supported. This is not a wording preference; it is the measured state.

Four external facts would change that. None is a constructed microcosm.

## Gate A — an external, non-saturated benchmark, or a paying customer's workload

**Attempted.** Official **ARC-AGI-2 public evaluation: 0 / 120** solved (training 47/1,000),
official zip, SHA-256 recorded, 0 model calls.
Evidence: `artifacts/frontier_arc2/` (ARC2-1), cited in `artifacts/name_docket/NAME_DOCKET.json`.

State: **FAILED**. A second, different external benchmark or a customer workload is still
open; one attempt does not exhaust the gate, but it is the honest present result.

## Gate B — a paying customer runs the harness on their own data

The harness already exists and runs on the customer's machine:
`python3 -m cain.customer_harness.run --db <their.db> --table <t> --policy <p> --out <dir>`.
Only aggregates, decisions and hashes leave the machine; every read is authorized by the
production MCPGate interceptor with a single-use JIT capability.

State: **0 customer runs**. A local dry run on this host's traffic is *not* a customer run.

## Gate C — one signed independent review

Self-contained packet, ~15 minutes, Python 3 only, no network, no CAIN code:
`clawx-site/evidence/name-review-packet-2026-12-04/`
`python3 verify_packet.py .` → runs the E356R, ARC-2 and docket verifiers, then the packet
manifest and Merkle root. Attestation schema `cain42.external-review.v1` ships with it.

State: **0 attestations**. A FAIL is published as readily as a PASS.

## Gate D — a third-party audit of the evidence chain

State: **0**. This is a procurement/relationship gate, not a code change.

## What each gate would do

| gate | if it passes | what it does not prove |
|---|---|---|
| A external benchmark | the capability travels beyond constructed worlds | AGI; one benchmark is not general intelligence |
| B customer workload | real, paid, operational use | general capability beyond that workload |
| C independent review | the record is checkable by someone outside the team | that the claims are true |
| D third-party audit | the evidence chain is independently examined | AGI |

Even all four would establish **external, independently checkable capability and evidence**.
"AGI" would still be a further, separate claim. The docket keeps that distinction explicit.

## The sentence that is true today

> CAIN-42 is a governed collective intelligence whose collective-correctness property
> replicates under Byzantine error — and AGI is not established.

Any surface, deck or reply that drops the second clause is overclaiming, and the first
external reviewer will find it.
