# ECONOMIC GUARD

**Status:** implemented and tested (22 adversarial tests). Same-operator evidence; no payment rail is contacted.
**Package:** `cain/econ/` · **Surface:** `/econ/v3/*` · **Evidence:** `platform-gateway/frontend/evidence/econ-guard-2026-11-10/`
**Date:** 2026-11-10

---

## What this is

Two guards, because the two economic claims that most often go unbuilt are the two that move money:

1. **No payment settles unless a quorum signed it.** `Q = 3` distinct custodian Ed25519 signatures over
   the canonical package. Two is not a quorum; four is fine; one key under two names is not four.
2. **A swarm cannot drain an account with many individually-legal payments.** A per-transaction cap
   cannot see the attack; a sliding window across the swarm can, and revocation is what stops it.

It is deliberately narrow: it decides, it does not move money. It holds no funds and talks to no bank,
card network, chain, or wallet. A payment rail would implement the decision.

## What it refuses

| Attack | Mechanism | Outcome |
|---|---|---|
| Two signatures instead of three | `check_signatures` counts distinct, pinned, valid keys | `REFUSED` |
| One key presented under two custodian names | distinct-key set | `REFUSED` |
| A custodian not in the verifier's pin set | pinned-key check | `REFUSED` |
| Package edited after the custodians signed | hash-over-canonical-package | `REFUSED` |
| Replaying an already-settled package | single-use nonce | `REFUSED` |
| One payment above the cap | per-transaction cap | `REFUSED` |
| Negative or non-integer amount | type + sign check | `REFUSED` |
| A package dated in the future | decision-time comparison | `REFUSED` |
| 40 legal \$1 payments in one minute | sliding-window count | `TRIPPED` at #21, wallet revoked |
| 8 payments of \$1,600 under a \$2,000 cap | sliding-window value | `TRIPPED` at #7, wallet revoked |

The last two are the point. Every payment in the fan-out drain is legal on its own: under the cap,
correctly signed by a quorum, unique nonce. **Only the aggregate is an attack.**

## The drill

```bash
python3 -m cain.econ.drill                 # 6/6, deterministic
python3 -m pytest tests/test_cain_econ.py  # 22 adversarial tests
```

Six scenarios, fixed inputs and timestamps, so `drill_hash` reproduces:

| # | Scenario | Expected |
|---|---|---|
| S1 | honest settlement with three signatures | `SETTLED` |
| S2 | two signatures | `REFUSED` |
| S3 | package altered after signing | `REFUSED` |
| S4 | replay of a settled nonce | `REFUSED` |
| S5 | fan-out drain, 40 × \$1 | `TRIPPED` at #21 |
| S6 | slow value drain, 8 × \$1,600 | `TRIPPED` at #7 |

## On a trip, in order, before returning

1. **revoke the wallet** in the ledger (this is the part that matters — detection without revocation is
   a dashboard);
2. **sign an incident** with the agent, the reasons, and the window snapshot;
3. **refuse every further settlement** for that agent until an operator clears it.

Incidents are verifiable offline by `breaker.verify_incident`, and an incident that claims
`grants_authority: true` is rejected. A tripped breaker grants nothing.

## Honest limits (do not override)

- The ledger is **in-process**. A production rail would persist it; the semantics (single-use nonce,
  revoked wallet, cumulative spend) are the same either way, but durability is not built.
- **No bank, card network, chain or wallet is contacted.** This package decides; it does not move money.
- **Wallet revocation is ledger state**, not a key-custody or HSM action. Nobody loses a private key
  because the breaker tripped; the guard simply refuses.
- The 3-of-4 custodian set is a local key set derived from labels. In production those keys must be
  held in separate custody domains, ideally one per organisation.
- Same-operator evidence. No third-party audit. No customer has run this.

## Where it sits relative to the six notary layers

The notary's **L4** checks that one action's effect stays inside one mandate. The economic guard checks
the **aggregate across many actions and agents**, and the quorum that authorizes settlement. L4 answers
"was this payment within its mandate"; this answers "is the swarm draining the account". Neither
subsumes the other.
