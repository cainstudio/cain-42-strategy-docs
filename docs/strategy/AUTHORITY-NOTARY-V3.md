# AUTHORITY NOTARY v3

**Status:** implemented, tested, committed as evidence. Same-operator evidence; no third-party audit.
**Package:** `cain/notary/` · **Surface:** `/notary/*` · **Evidence:** `platform-gateway/frontend/evidence/notary-v3-2026-11-10/`
**Date:** 2026-11-10

---

## What this is, and what it is not

CAIN-42 is a Byzantine trust fabric. The Authority Notary v3 is the **independent verification surface**
over it: six layers that answer five questions and refuse everything they cannot answer.

It is **not** a new moat. The 7-moat doctrine is unchanged and nothing here renames or replaces a moat.
These six layers are verification surfaces — each one packaged as a *refusal* — over capabilities the
existing moats already provide.

It is **not** a firewall. A firewall competes on enforcement breadth against silicon and $15B of funded
vendors. A notary competes on cryptographic truth, standards conformance and independence — the one seat
every enforcement vendor is structurally unable to take.

**A quorum co-signing is never an authorization.** No layer, record or receipt reports `grants_authority:true`.

---

## The six layers

| # | Layer | The question it answers | What it refuses |
|---|---|---|---|
| **L0** | Root of trust | Did a quorum of independent replicas attest this digest? | below-threshold receipts, one key under two names (Sybil), a receipt that does not commit to its own votes, equivocation across heights |
| **L1** | Delegation conformance | On whose authority is this, how far back, and can a stranger check it offline? | capability widening at any hop, a swapped parent, a changed principal, expiry outliving the parent, a revoked ancestor, an action outside the leaf's capabilities |
| **L2** | Admission | May this specific call proceed, given the completed history? | unknown operators, empty permit sets, missing fields, evaluator exceptions, violated past-time obligations |
| **L3** | Co-signed long-horizon state | Is the agent's belief about the world still the one that was verified? | rewritten checkpoints, chain gaps, cross-tenant checkpoints, silently trusting unverified facts |
| **L4** | Intent ↔ effect | Did what happened stay inside what was authorized? | parameter widening, value widening, cumulative-budget overrun, replayed nonce, expired mandate, undeclared side effects, settlement mismatch |
| **L5** | Evidence spine | Can one signed record prove the stack, and can a stranger re-check it? | a composed verdict kinder than its strictest layer, a record that does not bind its layer document, a receipt that grants authority |

**Composition rule:** the strictest layer wins. Layers are never averaged. A missing layer is named,
never assumed to pass.

---

## Why these six, and why now

The 2026 literature settled the architecture question: mediate the tool call, fail closed, keep
provenance server-side. That is consensus, so the mechanism is no longer a moat. Three things remain
unclaimed, and the six layers target exactly those:

1. **Did what happened match what was authorized?** A Tamarin analysis of x402 / MPP / AP2 / ACP found
   40 previously undocumented consistency findings in this gap. L4 exists to close it locally.
2. **Was the agent's world still true when it acted?** Long-horizon failure is mostly bookkeeping
   failure; a re-executed authorized action is a salami attack in the state dimension. L3 exists for it.
3. **Who can I trust to check the proof?** The enforcer cannot certify itself. L5 makes the check
   independent, offline and free.

L1 conforms to the converging identity standards rather than inventing a dialect: PEDIGREE
(`draft-rampalli-pedigree-00`), APS (`draft-pidlisnyi-aps-04`), AIP (`draft-prakash-aip-02`), and the
WIMSE agent delegation chain (`draft-asor-wimse-agent-delegation-chain-03`). The winning profile in a
standards race is the one with the best verifier, not the best prose.

---

## Honest boundaries (read these before quoting anything)

- **L2 proof scope.** The decision algebra is proved with **Z3 over a bounded symbolic model** — five
  theorems, each UNSAT of its counterexample. The **Lean 4 equivalence theorem between the evaluator and
  an independent LeanLTL semantics is PENDING**: Lean is not installed on the build host, so it is not
  written and not claimed. Say "bounded symbolic proof", never "machine-checked Lean proof".
- **L0 is a local quorum.** N=4, Q=3, correct arithmetic, equivocation detection. It does **not** claim
  the production cross-region cluster is fault-free.
- **L4 is a local profile.** It follows AP2's open-mandate idea. It is **not** AP2 certification and not
  an implementation of any payments protocol.
- **No third-party audit, no SOC 2, no customer run.** All evidence is same-operator.
- **Nothing here grants authority.** That is a property of the design, tested in `test_no_layer_or_receipt_grants_authority`.

---

## Reproduce

```bash
python3 -m cain.notary.run                 # deterministic: record hashes reproduce
python3 -m pytest tests/test_cain_notary.py -q   # 53 adversarial tests
python3 platform-gateway/frontend/evidence/notary-v3-2026-11-10/verify_notary.py \
    platform-gateway/frontend/evidence/notary-v3-2026-11-10/bundle.zip \
    --pinned-pub <key you pinned>
```

The verifier imports no CAIN code. Without a pinned key it refuses (exit 3) and prints the fingerprint
the bundle claims, so the pin can be compared out of band. The browser verifier at `/notary/verify`
re-derives the same checks with WebCrypto in one tab.

---

## Files

```
cain/notary/__init__.py            package identity
cain/notary/core.py                canonical JSON, SHA-256, Ed25519, verdicts, attenuation
cain/notary/layer0_root.py         L0 quorum quorum co-signing + equivocation detection
cain/notary/layer1_delegation.py   L1 delegation invariants (PEDIGREE/APS/AIP/WIMSE)
cain/notary/layer2_admission.py    L2 fail-closed temporal admission
cain/notary/proof.py               L2 Z3 bounded proof + certificate
cain/notary/layer3_state.py        L3 co-signed long-horizon state
cain/notary/layer4_intenteffect.py L4 intent -> effect receipt
cain/notary/layer5_evidence.py     L5 evidence spine
cain/notary/run.py                 deterministic six-layer run + bundle
cain/notary/verify_offline.py      standalone verifier (no CAIN imports)
platform-gateway/routers/notary_v3.py   /notary/* routes and pages
platform-gateway/frontend/notary.html       the full page
platform-gateway/frontend/notary-verify.html  in-browser verifier
platform-gateway/frontend/notary-v3.js       homepage demo (calls the real routes)
tests/test_cain_notary.py          53 adversarial tests
```

---

## Addendum (same day): capability matrix + economic guard

Two things were added after the six layers, both to convert prose into checkable artifacts.

**Capability matrix** — `cain/notary/capabilities.py` derives `REAL / PARTIAL / SIMULATED / ABSENT` for
every published subsystem from the tree, and each row names the file that decides it. A row is `REAL`
only when production code exists *and* a test exercises it. Served at `GET /notary/v3/capabilities` with
a live staleness check; committed at `deploy/notary-v3/capabilities.json`; `--check` exits non-zero when
the document and the code disagree. A test pins the important gate: **the matrix cannot report
`tee: REAL` while `VENDOR_VERIFIED_PROVIDERS` is empty and no TEE device node exists.**

**Economic guard** — `cain/econ/` adds three-signature settlement (Q=3 of 4 custodian keys, single-use
nonce, per-transaction cap) and a velocity breaker that trips on payment **count** or aggregate
**value** inside a sliding window, then revokes the wallet and signs an incident. The deterministic drill
(`python3 -m cain.econ.drill`) passes **6/6**, including a 40 × $1 fan-out drain that trips at payment
#21 — every payment legal on its own, only the aggregate an attack. See `docs/strategy/ECONOMIC-GUARD.md`.

**Deploy profile** — `deploy/notary-v3/` holds a reference compose/k8s topology with the hardening the
architecture described (128Mi / 200m = 20 % of one core, read-only rootfs, `drop: ALL`,
`no-new-privileges`, pid ceiling, no validator egress) placed where the kernel enforces it, plus
`TEE-READINESS.md`: the ordered five-gate checklist that must pass before a hardware root of trust can
be claimed. `bash deploy/notary-v3/verify.sh` runs the whole set.
