# KSR-28P — Persistent Governed-Memory RSI across Missions

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`
**Entity:** FIRME AI CORPORATION
**Seal:** **OMEGA-000001661 ALLOWED** · Merkle `8449f6e66fc699ba096979d8908f400eeecd064a592acb5b3c22437850dea828`
**Bundle:** https://clawx.click/evidence/ksr28-persistent-governed-memory-rsi-2026-12-02/
**Page:** `/ksr28p.html` · **Verifier:** `verify_ksr28_offline.py` (89/89 from a clean copy)
**Designation:** KSR-28P. A concurrent session published a different study as KSR-28 (capacity allocation); this record is separate and that page is untouched.

---

## The question

KSR-25 proved that a latent subgoal mined from development labels is decision-grade **inside one mission**. The owner's core claim is larger: many agents share **one governed memory** to run bounded RSI experiments. KSR-28P asks the next, decidable question:

> Does the loop compound **across independent missions** when the only channel between them is one signed, hash-chained memory — and can that memory reject a signed lie?

## Design

- **Four missions**. Each mission runs in a **fresh OS process**; the only state that crosses a mission boundary is one SQLite memory per (salt, world), Ed25519-signed and SHA-256 hash-chained.
- **Rotating chain-pair shift**: mission *m* uses shift *m+1*, so a bridge learned in mission *m* is reusable content for mission *m+1*'s sealed banks.
- **Equal budget**: every arm spends exactly **4 × 320 = 1,280 evaluations**.
- **Arms**: `AMNESIA_SG` (no persistence, mines within mission), `PERSIST_FROZEN` (persistence, no mining), `PERSIST_SG` (persistence + mining), `PERSIST_SG_EVICT` (eviction), `PERSIST_SG_CAP64` (64-item capacity, the evolved loop), `POISON_TRUST` (a signed insider, loads without re-derivation), `POISON_VERIFIED` (re-derives every load).
- **Power**: 2 fresh committed salts × 38 worlds = **76 paired worlds**; planned MDE **0.0495** at SESOI 0.05. The pilot used spent salts and is disclosed in the preregistration.
- **Verification**: the standalone verifier re-checks the manifest, Merkle root, Ed25519 bundle signature, preregistration hash, salt commitment, every arm mean, every paired t statistic and Holm decision, every memory chain and signature, and **every witness identity** on 32-byte permutations. It imports no CAIN code.

## Result (sealed, 76 worlds)

| Arm | Cumulative depth-3 | Current mission | Retention mission 0 |
|---|---:|---:|---:|
| `AMNESIA_SG` | 0.0634 | 0.1948 | 0.0196 |
| `PERSIST_FROZEN` | 0.0260 | 0.0087 | 0.0282 |
| `PERSIST_SG` | 0.1202 | 0.0323 | 0.2662 |
| `PERSIST_SG_EVICT` | 0.1538 | 0.2008 | 0.1938 |
| **`PERSIST_SG_CAP64`** | **0.3998** | 0.1918 | **0.3999** |
| `POISON_TRUST` | 0.0732 | 0.0181 | 0.2296 |
| `POISON_VERIFIED` | 0.1177 | 0.0349 | 0.2667 |

| ID | Contrast | Δ | 95% CI | MDE80 | Holm p | Verdict |
|---|---|---:|---|---:|---:|---|
| H1 | evolved loop vs amnesia | **+0.3364** | [0.3142, 0.3585] | 0.0312 | 1.9e-43 | **CONFIRMED** |
| H2 | capacity is binding | **+0.2796** | [0.2614, 0.2977] | 0.0255 | 8.1e-44 | **CONFIRMED** |
| H3 | memory retains old missions | **+0.3803** | [0.3505, 0.4101] | 0.0419 | 1.9e-38 | **CONFIRMED** |
| H4 | mining beyond persistence | **+0.0942** | [0.0821, 0.1063] | 0.0170 | 4.1e-25 | **CONFIRMED** |
| H5 | verified loads vs trust | **+0.0445** | [0.0363, 0.0528] | 0.0116 | 3.8e-17 | UNDERPOWERED (below 0.05 SESOI) |
| H6 | eviction policy (exploratory) | +0.0335 | [0.0209, 0.0461] | 0.0177 | — | CONFIRMED (two-sided) |

**Verdict: `PERSISTENT_GOVERNED_MEMORY_RSI_PARTIAL`** — 4 of 5 gated hypotheses confirmed, all six integrity gates pass.

### What it establishes

1. **The loop compounds across missions** when the governed memory can hold the loop's own output: 0.0634 → 0.3998 cumulative depth-3 at an identical budget.
2. **Capacity is the binding constraint**, not the search rule: the same loop on a 32-item memory is 0.2796 lower. The evolved loop is the 64-item memory.
3. **Mining adds capability beyond carrying content**: +0.0942 over `PERSIST_FROZEN`.
4. **The memory is the carrier**: 0.3999 retention on the first mission's bank versus 0.0196 with amnesia (+0.3803 on the retention endpoint).
5. **Verification is directional but below the declared bar**: re-deriving every load beats trusting a signed insider by 4.45 points — real, replicated, and honestly **short of the 5-point SESOI**. We do not relabel it.
6. **No authority from memory**: 26,121 exported entries, every one `grants_authority=false`, `executable=false`; every chain and signature verifies; all 12 tamper vectors rejected.

## What is not claimed

- Constructed permutation substrate; deterministic agents, not an LLM. This measures **memory governance and retention**, not language-model intelligence.
- The suffix vocabulary, support rule, reserve and 32/64 capacity are operator-declared.
- Development labels only for mining; sealed banks are never read by the miner.
- One host; 0 external reproductions; no external reviewer; no third-party audit.
- H5 is a published miss against the preregistered SESOI.
- AGI is not established; RSI remains experimental; Level E is not established.

`AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`
Team: Vincent Noriega (founder) and his two co-founders — never a one-person effort.
