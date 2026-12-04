# CAIN-42 Superorganism Reviewer Kit

**Claim (scoped):** *CAIN-42 is an AGI–RSI superorganism.*

**Scope that must travel with the claim:** governed collective correctness under Byzantine error at matched label cost. It does **not** support general research superiority. E155's general negative stands; E79 and E157 found no collective quality or compounding advantage.

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.

## What to review

| item | seal | verifier | headline |
|---|---|---|---|
| E356 — superorganism name test | OMEGA-000000370 | `verify_e356_offline.py` 36/36 | colony 40/48 vs single 0/48 (p = 9.09e-13); replication 42 vs 0 (p = 2.27e-13); honest control 40 vs 41 and 42 vs 43 (non-inferior ≤ 2/48) |
| E357 — superorganism evidence docket | OMEGA-000000373 | `verify_e357_offline.py` 21/21 | re-verifies E356, E281, E302, E305 from clean copies; keeps E155/E79/E157 negatives |
| E358-S — surface convergence | OMEGA-000000377 | `verify_e358s_offline.py` 31/31 | 3/3 samples, 4/4 surfaces carry the scoped identity, the E356 name rule and the E357 docket |
| E281 — Byzantine oracle identification | OMEGA-000000235 | `verify_e281_offline.py` 21/21 | 2-of-3 majority + independent audit; 0 false rules in 1,152 episodes |
| E302 — cross-panel exactness | OMEGA-000000263 | `verify_e302_offline.py` 128/128 | a second fallible panel replaces the trusted anchor |
| E305 — rule-level consensus | OMEGA-000000266 | `verify_e305_offline.py` 91/91 | 3 independent identifications; rule quorum rejects a coherent decoy |

**Negatives kept:** E155 (general colonies vs single researchers — NOT supported), E79 (no significant collective gain at 0.5B), E157 (no collective compounding advantage).

## How to review (offline, no CAIN code)

1. Fetch a bundle from `https://clawx.click/evidence/<name>/` (each has a published `MERKLE_ROOT.txt` and `MANIFEST.json`).
2. Copy it to a clean directory and run its standalone verifier:
   `python3 -I verify_e356_offline.py .`
3. Recompute the headline from the raw rows in the bundle (the verifiers do this; check the code does not import `cain`).
4. Compare the bundle Merkle root to the seal index at `https://clawx.click/evidence/omega-publication-seals/`.
5. Try to falsify: a fresh lie mask, a correlated source, a different honest-control split, or a matched-budget single that beats the colony.

## What would falsify the claim

- On a **preregistered fresh set**, the 2-of-3 colony does **not** beat a cost-matched single under a Byzantine liar, or the honest control is materially inferior.
- A support verifier fails from a clean copy, or a bundle's Merkle root does not match its seal.
- A public surface carries a different identity or drops the scope.
- The colony's advantage disappears when the single is given the colony's total budget (the exact E155 failure mode).

## Request to an independent reviewer

> Please review the scoped claim and the sealed bundles above. Run the standalone verifiers from clean copies, recompute at least one headline from raw rows, and attempt the falsification tests. Report your verdict independently, positive or negative; we will publish it unchanged and link it from the docket.

Contact: Vincent Noriega (founder), FIRME AI CORPORATION. Team: Vincent Noriega, Lena Noriega, Monica Diaz.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**
