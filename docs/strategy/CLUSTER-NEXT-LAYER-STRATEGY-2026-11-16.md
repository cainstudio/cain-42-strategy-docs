# CAIN-42 — Cluster Diagnosis & Next-Layer Strategy

**Date:** 2026-11-16
**Basis:** live measurement of the running fleet at 21:08 UTC, repository evidence, and external research (sources at the end).
**Evidence class:** live probe output is reproducible with the commands in §2. Cost figures are the operator's reported spend plus a visible-fleet estimate; no Vultr invoice is in the repository.

> **Execution status (2026-11-16 22:30 UTC):** Phase 0 (stop the bleeding), Phase 1 (honest status), Phase 2 (log the live cluster) and the pacemaker fix behind §5 are **done and live**. Phase 3 code is **done and tested** (C2SP witness client + offline verifier, 18 tests passing); its only remaining step is a human sending the Witness Network application, so **independent witnesses are still 0**. Phase 4 (hardware root) and Phase 5 (productise) are not started and are gated on revenue. The engine fix was rolled one replica at a time; all four run `cain-cluster-node:mr-e8df8998f`. Details: `docs/evolution-82/STATUS.md`.

---

## 1. Answer in one page

1. **The cluster is degraded because of our own operations, not because it needs more clusters.** The live PBFT cluster `cain-mr-03` fails its own strict health check: `DEGRADED`, views `[68, 69]`, one replica holding a stale primary view. No safety violation (all four report the same application state hash), but four replicas on three small hosts are competing for memory with **three other cluster generations that are still running**, including the quarantined `cain-mr-02` whose replicas are crash-looping with restart counts of 49, 61 and 69.

2. **There is not one cluster. There are four PBFT generations plus a separate membership cluster** — 20 node containers on one Vultr account: `cain-mr-01`, `cain-mr-02` (quarantined), `cain-mr-03` (current), `cain-sbx`, and `cluster-cain-001` (the gateway's heartbeat ring, which is what the public `/api/v1/cluster/status` actually reports).

3. **They are not "fully evolved".** The honest scorecard is C. The consensus code is unusually well hardened; the *trust model* around it is not: zero independent witnesses, zero hardware attestation, one provider, one admin domain, a known safety incident on `cain-mr-02`, no completed 72 h soak, no third-party audit.

4. **Do not make more clusters, and do not build a super cluster.** Replica count is not independence. Seven replicas on one Vultr account and one operator identity are still one trust domain, with quadratic message cost. More clusters would multiply the exact failure mode that is degrading us today.

5. **A hypervisor is the layer *below* a PBFT cluster, not above it.** The layer above consensus is the **evidence plane** (Merkle log → signed checkpoint → *independent witness quorum*) and the **authority plane** (identity → grant → ticket → decision). We have built a lot of the authority plane in Python but never bound it to consensus, and the evidence plane is running with **0 witness cosignatures**.

6. **The next layer to build is the Witnessed Evidence Plane**, not another agent hypervisor. "Agent hypervisor" is already a crowded, well-funded category (Microsoft ships one free; sv-pro and AgenticHypervisor exist; Zenity raised $125M, HiddenLayer $100M, Bay $50M). Nobody in that category can prove their control plane to a third party. That gap — *externally cosigned, offline-verifiable receipts* — is ours, it is nearly free, and it is defensible.

7. **Spend:** hold the $500. Do not go to $750 for capacity. Release extra money only when it buys a **category**, not a replica: first an independent witness/validator in someone else's admin domain (~$20–40/mo), later one hardware-rooted signer (SEV-SNP confidential VM, ~$70–244/mo). Consolidating the second large host pays for both without raising the bill.

---

## 2. What is actually running (measured 2026-11-16, 21:08 UTC)

### 2.1 Live PBFT verdict

```
$ python3 scripts/cain42_bft/byzantine_health.py \
    --nodes http://10.88.0.1:29811,http://10.88.0.2:29812,\
http://10.88.0.3:29813,http://10.88.0.4:29814

CAIN-42 Byzantine health: DEGRADED  (N=4 f=1 Q=3)
  cain-mr3-node-1: view=68 commit=31945 app=425c24de9cc4 health=HEALTHY quorum=HEALTHY evidence=OK
  cain-mr3-node-2: view=69 commit=31943 app=425c24de9cc4 health=HEALTHY quorum=HEALTHY evidence=OK
  cain-mr3-node-3: view=68 commit=31946 app=425c24de9cc4 health=HEALTHY quorum=HEALTHY evidence=OK
  cain-mr3-node-4: view=68 commit=31947 app=425c24de9cc4 health=HEALTHY quorum=HEALTHY evidence=OK
  [DEGRADED] LAGGING_REPLICAS: commit_index spread 31943..31947
  [DEGRADED] VIEW_SPREAD: views [68, 69]
```

Reading it precisely:

- **Not UNSAFE.** All four replicas report the same `application_state_hash` (`425c24de9cc4`). No proven Byzantine node, no quarantine, no equivocation proof, evidence chains verify. The commit lag is 4 sequences and self-correcting.
- **DEGRADED.** `node-2` sits in view 69 and reports itself as primary of that view while the other three advance under `node-1` in view 68. Earlier in the same hour it was **18 commits behind**; it caught up, but the view label never converged.
- **This is the same class of defect as the 2026-11-15 safety incident** (`docs/audits/PBFT-SAFETY-INCIDENT-2026-11-15.md`): per-replica view/sequence metadata diverging while effects agree. Last time it ended in two conflicting 3-of-4 certificates. Today it is only liveness, but the detector is telling us the invariant is still weak.

### 2.2 The fleet has four cluster generations, not one

| Logical cluster | Containers | State | Notes |
|---|---|---|---|
| `cain-mr-01` | `cain-mr-node-1..4` | running | the original 4-node cluster, still consuming RAM |
| `cain-mr-02` | `cain-mr2-node-1..4` | **quarantined, still restarting** | node-1 exited; nodes 2/3/4 have restart counts **49 / 61 / 69**; still being written to by cron every 30 min |
| `cain-mr-03` | `cain-mr3-node-1..4` | **live, DEGRADED** | the only cluster that should exist |
| `cain-sbx` | `cain-sbx-node-1..4` | running | sandbox cluster on the ATL host |
| `cluster-cain-001` | `cain-node`, `cain-node-001` ×4 | running | gateway heartbeat/membership ring — a different subsystem |

Host layout:

| Host | Size | Containers | Disk | Role |
|---|---|---:|---|---|
| ATL `45.76.60.231` | 8 vCPU / 30 GB / 600 GB | 114 | 59% | gateway, 42 services, build host, `mr3-node-1` |
| SJC `149.28.193.50` | 8 vCPU / 30 GB / 600 GB | 31 | **90% (513 GB used)** | `mr3-node-4`, `mr2-node-4`, `cain-node-001` |
| LAX `45.76.169.191` | 2 vCPU / 3.4 GB / 75 GB | 6 | 82% | `mr3-node-2`, `mr-node-2`, `mr-node-3`, `mr2-node-2` |
| MIA `207.246.66.130` | 2 vCPU / 3.4 GB / 75 GB | 4 | 64% | `mr3-node-3`, `mr2-node-3`, `mr-node-4` |

**LAX runs four cluster containers in 3.4 GB of RAM.** That is the mechanism behind the view churn: `mr2` replicas crash-loop, the kernel reclaims, and the `mr3` pacemaker sees delayed messages and requests view changes (`view_changes_requested` = 340 on node-1 vs 152 on node-2).

### 2.3 The public status endpoint reports the wrong thing

`GET https://cainstudio.online/api/v1/cluster/status` returns:

```json
{"cluster_id":"cluster-cain-001","node_count":4,"healthy_nodes":4,
 "quorum":3,"is_quorum":true,"can_tolerate_byzantine":true,
 "byzantine_f1_readiness":"TOPOLOGY_ONLY","pbft_view":0,"pbft_sequence":0}
```

That is the **gateway's own membership ring**, not `cain-mr-03`. It reports `view 0 / sequence 0` while the real PBFT cluster is at `view 68 / sequence 31945`. One replica of that ring (`149.28.193.50:19023`) even reports `quorum=2` for `N=4`, which is internally inconsistent.

Consequences:

- A customer or auditor who checks the public status page is told **4/4 healthy** while the cluster's own verifier says **DEGRADED**. That is a claim-integrity defect, and it is worse than the outage, because it is the one thing this company sells.
- `can_tolerate_byzantine: true` is still derived from membership count. The field name promises a fault test that has not been run.

### 2.4 The evidence plane is alive but unwitnessed and pointed at retired clusters

- `scripts/cain42_site/build_proof_tlog.py` produces a real RFC 6962 tree, a C2SP signed-note checkpoint, an append-only checkpoint history, and **RFC 3161 timestamps from FreeTSA and DigiCert**, verified with `openssl ts -verify`. This is genuinely good work.
- It logs `cain-mr-01` (2,355 leaves) and `cain-mr-02` (2,436 leaves). **It does not log `cain-mr-03`, the only live cluster.**
- `logs.json` reports `witness_cosignatures: 0` for both logs. The mechanism is ready; the last mile is missing.

---

## 3. Why it is degraded — root causes, ranked

| # | Root cause | Evidence | Fix cost |
|---|---|---|---|
| 1 | **Zombie cluster.** `cain-mr-02` was quarantined but never torn down. Its replicas are `restart: unless-stopped` with restart counts 49/61/69, and `hourly_proof.py --cluster mr02` still writes to it every 30 minutes. | `docker inspect` on all hosts; `crontab -l` | 5 minutes |
| 2 | **Memory contention.** Four cluster containers share 3.4 GB on LAX. Duplicate clusters evict each other's page cache; message latency spikes; the pacemaker requests view changes that only some replicas install. | LAX `free -m`; `view_changes_requested` 340 vs `view_changes_installed` 7 | 30 minutes |
| 3 | **No view-convergence repair.** A replica that installs a NEW_VIEW the others never adopt keeps advertising itself as primary of that view forever. Anti-entropy catches it up on commits but not on view. | live `VIEW_SPREAD [68,69]`; `anti_entropy_actions=731` on node-2 | 1 day |
| 4 | **No honest health surface.** The public endpoint reports a different, static cluster with `view 0`. | §2.3 | 1 hour |
| 5 | **No alerting on `DEGRADED`.** The verifier that would have caught this has existed since the incident; nothing runs it on a schedule and pages. | no cron entry for `byzantine_health.py` | 1 hour |
| 6 | **Disk headroom.** SJC is at 90% (61 GB free). The 2026-10-15 Miami failure was exactly this. | `df -h` on SJC | 1 hour (retention) |

None of these are fixed by adding a cluster. All six get *worse*.

---

## 4. Are they "fully evolved"? — honest scorecard

| Dimension | Grade | Why |
|---|---|---|
| Consensus protocol correctness | **B** | Real PBFT with signed QCs, view-change QC, equivocation proofs, WAL, anti-entropy, 144+ tests. But a live safety incident and an unresolved view-divergence defect. |
| Operational discipline | **D** | Four cluster generations running, a quarantined cluster still crash-looping, no convergence alert, 90% disk on one host. |
| Independence of the trust root | **F** | Every validator, every witness, the log key and the evidence key are operated by one person on one provider account. |
| Hardware root of trust | **F** | No TEE, no TPM, no measured boot. Keys live on the filesystem. |
| Evidence plane | **B−** | Real RFC 6962 + C2SP checkpoints + two external TSAs. Zero witnesses, and it does not cover the live cluster. |
| Authority plane (E61/E63/E66/E74) | **C+** | Substantial code and tests, but not wired to the consensus cluster; `C+` overall from E75's own scorecard. |
| Product/commercial | **C−** | 2,185 modules, 30 products, 3 founder-attested customers, $193. |

"Fully evolved" would require, at minimum: one cluster, one honest status surface, one externally witnessed log covering the live cluster, one hardware-rooted signer, and one completed soak. We have none of those today.

---

## 5. Should we make more clusters, or a super cluster?

**No, and no.**

### Why more clusters is the wrong answer

- **BFT resilience is not additive in replica count.** PBFT is `N = 3f + 1`; each additional fault tolerance costs 3 more replicas and quadratic message growth. Going from `f=1` (4 nodes) to `f=2` (7 nodes) roughly doubles message volume and adds three more failure domains — for a workload that currently commits at about one write per second.
- **All replicas share one operator, one provider account and one billing relationship.** That is the actual single point of failure. Today's outage was a **payment lockout**, not a Byzantine fault. Four more replicas on the same account would have gone down with it.
- **The live evidence says the bottleneck is operations, not fault tolerance.** The cluster degraded with `f=0` real faults. Adding replicas adds surface for the same defect.
- **Cost of a second real cluster:** 4 small VPS ≈ $72–96/mo plus the ops time; benefit ≈ 0, because there is no second operator and no second customer demanding it.

### Why a "super cluster" is the wrong answer

A "super cluster" usually means one larger logical cluster spanning many nodes/regions. It is a **capacity** move. We are not capacity-bound: the cluster handles ~1 write/s and the gateway is the busy component. A super cluster would:

- increase consensus latency (geographic quorum rounds dominate),
- make the view-divergence bug *more* likely, not less,
- look impressive while changing nothing about trust, which is the only thing customers pay us for.

**The correct shape is: one 4-node PBFT cluster, plus one independent witness, plus one hardware-rooted signer.** Small, honest, checkable.

---

## 6. The next layer — correcting the hypervisor assumption

### 6.1 The stack, bottom to top

```
L6  PRODUCT SURFACES          audits · packs · scanners · SKUs
L5  AUTHORITY PLANE           identity → grant → ticket → decision        [built, not bound]
L4  EVIDENCE PLANE            Merkle log → checkpoint → witness quorum    [built, 0 witnesses, wrong cluster]
L3  CONSENSUS PLANE           PBFT N=4 f=1                                [live, DEGRADED]
L2  EXECUTION SUBSTRATE       container · seccomp · cgroup · microVM      [weak]
L1  HARDWARE ROOT             TPM · AMD SEV-SNP · Intel TDX               [MISSING]
L0  PROVIDER / ADMIN DOMAIN   Vultr, one account, one operator            [single point]
```

A **hypervisor sits at L1/L2** — it virtualizes hardware *underneath* the OS that runs the consensus node. So "the next layer above PBFT is a hypervisor" inverts the stack.

### 6.2 But the hypervisor instinct is right about one thing

There is a real, new product category called an **agent hypervisor** — a runtime that mediates every agent action with execution rings, resource ceilings, a kill switch and a hash-chained audit trail. Microsoft ships one in its Agent Governance Toolkit; `sv-pro/agent-hypervisor` and `AgenticHypervisor` do the same. That is the layer that actually *controls* agents.

The problem: **it is crowded and commoditized.** Microsoft's is free. The market around it is funded at roughly $6bn (Zenity $125M Series C, HiddenLayer $100M Series B, Bay $50M, Armadin $255M). Building a fifth agent hypervisor would be the 2,186th module problem.

### 6.3 What is actually missing, and is actually ours

The entire agent-governance category shares one weakness: **you have to trust the vendor's own log.** The control plane says allow/deny; the audit trail is the vendor's database; the evidence bundle is signed with the vendor's key. A customer cannot prove to *their* auditor that the record was not rewritten.

CAIN already owns every ingredient to close that, and almost nobody else does:

1. an RFC 6962 log with **C2SP signed-note** checkpoints and **two external RFC 3161 timestamp authorities** — already live;
2. an offline verifier that imports no CAIN code — already shipped 18 times;
3. a PBFT quorum that can co-sign the checkpoint — already running.

The only missing piece is **someone other than us cosigning the checkpoint.** That is a solved, standardized problem: the C2SP `tlog-witness` protocol and the public Witness Network ([witness-network.org](https://witness-network.org/)). Joining it costs **$0** and the protocol is short enough to implement in a day.

**Thesis:** don't compete on *control*. Compete on *proof*. Sell the one thing the $6bn category cannot claim: "our receipts are cosigned by witnesses we do not operate, and you can verify them offline."

---

## 7. Strategy — Evolution 82: Witnessed Authority

**One sentence:** collapse four clusters into one, make its status honest, point the transparency log at it, get independent witnesses to cosign it, then sell the resulting artifact.

**Doctrine:** `NO VERIFIED AUTHORITY → NO EXECUTION. NO WITNESS → NO PROOF.`
Do not invent a new moat; this extends Moat 4 (Execution Provenance & Attestation).

### Phase 0 — Stop the bleeding (today, ~2 hours, $0)

| Action | Command / artifact | Done when |
|---|---|---|
| Freeze the zombie cluster | `docker update --restart=no cain-mr2-node-*` on LAX/MIA/SJC; comment out the `hourly_proof.py --cluster mr02` cron line | restart counts stop growing for 1 hour |
| Keep the evidence | snapshot `cain-mr-02` WALs + the signed checkpoint before touching anything | tarball hash recorded |
| Free disk | retention script on SJC + ATL (WAL copies, docker logs, build cache) | SJC < 70% |
| Converge the view | rolling restart of `cain-mr3-node-2` only (quorum survives 3/4) | `byzantine_health.py` → `SAFE` |
| Schedule the detector | cron every 15 min: `byzantine_health.py --json`, alert on `DEGRADED`/`UNSAFE` | alert fires on a synthetic failure |

**This phase alone removes the degradation.** Nothing else in the plan matters until it is done.

### Phase 1 — Make the status honest (~1 day, $0)

1. `/api/v1/cluster/status` must either (a) proxy `cain-mr-03`'s `/api/v1/cluster/pbft/status` and report the real view/sequence, or (b) be renamed and marked `scope: gateway_membership_only`. It must never say `healthy_nodes: 4` while `byzantine_health.py` says `DEGRADED`.
2. Add `GET /api/v1/cluster/pbft/health` that runs the same logic as `byzantine_health.py` and returns `SAFE | DEGRADED | UNSAFE` with the reasons.
3. Remove `can_tolerate_byzantine: true` from any surface that did not run a fault test. Keep `TOPOLOGY_ONLY`.
4. Update `docs/audits/CAIN42-REMEDIATION-STATUS-2026-11-16.md` with the result.

*Why this is a moat and not housekeeping:* the first thing a technical buyer does is curl the status endpoint and compare it to the claim. Today that comparison fails. Fixing it is the cheapest credibility purchase available.

### Phase 2 — Cover the live cluster with the log (2–3 days, $0)

1. Add `cain-mr-03` to `build_proof_tlog.py` (leaves from its hourly-proof chain; origin `clawx.click/tlog/cain-mr-03`).
2. Serve the checkpoint at the same stable paths already used for the other logs (`/evidence/tlog/cain-mr-03/checkpoint.txt`, indexed from `/evidence/tlog/logs.json`). Those routes already return 200 for `cain-mr-01` and `cain-mr-02`, so this is a generator change, not new serving work.
3. Publish the vkey out of band (GitHub commit, DNS TXT record, and the `security.txt` file). Today the vkey is only in `/evidence/tlog/logs.json`, i.e. served by the same host whose log it signs — which is exactly the trust assumption a witness is supposed to remove.
4. Ship `verify_tlog_offline.py` (stdlib + `cryptography`, no CAIN imports) that checks: signature, RFC 6962 inclusion + consistency, both RFC 3161 tokens against the pinned TSA roots, and the checkpoint history.

**Done when:** an outsider can clone the two files and prove the log did not rewrite history — without our help.

### Phase 3 — Get independent witnesses (1–2 weeks, $0)

This is the actual moat, and it is standardized:

1. Implement the C2SP `tlog-witness@v1.0.0` **client**: `POST /add-checkpoint` with `old <size>\n<consistency proof lines>\n\n<checkpoint>`, then append the returned cosignature line to the served checkpoint. Store witness vkeys in the verifier's pinned policy.
2. Apply to the public Witness Network by email to `participate@lists.witness-network.org` with exactly what their page requires:
   - origin line: `clawx.click/tlog/cain-mr-03`
   - vkey in `name+keyid+base64` form, key type `0x01` (Ed25519) — we already emit this
   - `qpd` (add-checkpoint requests per day) — start at **24/day**, hourly
   - list: **staging**
   - contact and purpose
   *(Their guidance says maintainers may ignore requests from AI agents; a human must send this.)*
3. Verify with 3 independent witnesses and a **2-of-3 quorum** policy. Then state, truthfully, "cosigned by N witnesses we do not operate", with the names and vkeys published.

**Why this cannot be copied in a week:** a competitor can copy a log. They cannot copy an accumulated cosigned history, and they cannot retroactively witness the past.

### Phase 4 — Hardware root (only after first paid audit; ~$70–244/mo)

Move **one thing** into a confidential VM: the evidence-root signer (and later the log signer). Not the whole cluster.

- Architecture: `report_data = SHA-256(signer public key)` inside an AMD SEV-SNP or Intel TDX guest; the attestation report is shipped inside every evidence bundle; the offline verifier checks the report against the vendor root and binds it to the signing key.
- This converts "a vendor-operated quorum with a file-based key" into "a quorum plus a hardware-sealed signer" — a claim an auditor can actually test.
- Vultr does not sell confidential instances. Comparable list prices: Azure `DCasv5` confidential VM (~$140/mo at 2 vCPU), VoltageGPU confidential CPU (~$245/mo at 4 vCPU / 54 GB), Phala/HF for confidential GPU only. **Do not buy until Phase 3 has a paying artifact behind it.**

### Phase 5 — Productize, one SKU (not ten)

Sell **"Witnessed Evidence Pack"** as an add-on to the existing audit stream:

- Input: the customer's CI run, agent trace, or MCP tool log.
- Output: a sealed bundle containing the decision receipts, the RFC 6962 inclusion proof, the checkpoint with **witness cosignatures**, and the offline verifier.
- Price: **$1,500–$3,000** per pack on top of the $1,500–$6,000 audit (existing Streams 1 and 4 in `CAIN-AS-A-BUSINESS-OPERATOR-PLAYBOOK.md`).
- The pitch is one sentence and it is not a claim competitors can make: *"Your auditor can check this without trusting us."*

Do not build a second SKU until this one has been delivered to a paying counterparty.

---

## 8. Spend plan — $500 now, $750 only on a gate

### 8.1 Where the $500 goes (visible fleet estimate)

| Item | Estimate | Assessment |
|---|---|---|
| ATL 8 vCPU / 30 GB / 600 GB | ~$160 | justified — gateway, 42 services |
| SJC 8 vCPU / 30 GB / 600 GB | ~$160 | **underused** (6 GB RAM used, 90% disk) — candidate to downsize/redeploy |
| LAX 2 vCPU / 3.4 GB | ~$20 | needed for the 4-node quorum |
| MIA 2 vCPU / 3.4 GB | ~$20 | needed for the 4-node quorum |
| Auto-backups / snapshots | ~$60–100 | **audit this**; Vultr backups cost ~20% and buy little here |
| **Total** | **~$420–460** | consistent with the reported ~$500 |

**Immediate action:** pull the Vultr invoice and confirm the last two lines. The repository has no Vultr API key, so this cannot be verified from inside. A 20% backup charge on two $160 hosts is ~$64/mo for snapshots we already replicate ourselves.

### 8.2 The $250 increment — release rule

Do **not** spend it on replicas. Release it only when a phase produces a checkable artifact:

| Gate | Artifact that unlocks spend | Spend | Trust model change |
|---|---|---|---|
| G1 | `byzantine_health.py` → `SAFE` for 72 h, plus the honest status route | $0 | none — prerequisite |
| G2 | active cluster logged + offline verifier published | $0 | none — prerequisite |
| G3 | **≥2 independent witness cosignatures** on the live checkpoint | **up to $40/mo**: one validator or witness in a different provider/account/jurisdiction | **yes — first real independence** |
| G4 | one paid Witnessed Evidence Pack delivered | **up to $160/mo**: one SEV-SNP/TDX confidential VM for the signer | **yes — hardware root** |

Until G3, the extra $250 stays unspent. This is the discipline the playbook already demands: *revenue requires a paying counterparty, and building is not selling.*

### 8.3 What to do with the SJC host

It is a $160/mo machine at 6 GB used and 90% disk. Two options, decide after the invoice audit:

- **Downsize** to 4 vCPU / 16 GB / 320 GB (~$80/mo) once WAL/backup retention brings usage under 200 GB → saves ~$80/mo, which funds G3 and part of G4 with no increase in spend.
- **Or repurpose** it as the *second admin domain*: a separate Vultr account (or a different provider) holding one witness and one validator. Same money, materially better trust model. This is the better option if the invoice allows.

---

## 9. What NOT to do

- **No new cluster.** Not `cain-mr-04`, not a "super cluster", not a 7-node `f=2` cluster.
- **No fifth agent hypervisor.** Microsoft's is free; the category is funded at ~$6bn.
- **No new moat.** This work extends Moat 4. Naming a witness plane "Moat 8" would violate the canonical doctrine.
- **No TEE purchase before revenue.** Hardware attestation is a differentiator only when there is a buyer asking for it; otherwise it is another $160/mo of unused capability.
- **No claim of independence** until a witness we do not operate has actually cosigned. AGENTS.md already forbids "independently verified" for our own clusters; keep that discipline after the witnesses arrive too — say "cosigned by N independent witnesses", not "notarized".
- **No wiping the `cain-mr-02` evidence.** Snapshot it, stop it, keep the signed checkpoint.

---

## 10. The very next step, in order

1. **Stop `cain-mr-02` from restarting and from being written to.** 5 minutes. Removes the biggest consumer of the RAM that is causing the view churn.
2. **Fix the pacemaker view divergence** — done in Evolution 82 (`anti_entropy_tick` re-broadcasts the NEW_VIEW) and deployed; verify it converges in the next fault drill.
3. **Put `byzantine_health.py` on a 15-minute cron with an alert.** Without this, the cluster will degrade again silently — which is exactly what happened.
4. **Fix `/api/v1/cluster/status`** so it cannot report 4/4 healthy for a cluster that is not the PBFT cluster.
5. **Point `build_proof_tlog.py` at `cain-mr-03`** and route the checkpoint publicly.
6. **Implement the witness client and email the Witness Network as a human.** This is the layer above PBFT, and it is the first thing in this plan that an outsider can verify for themselves.

Items 1–4 are operations and honesty. Items 5–6 are the new layer. Nothing in this list requires $250.

---

## 11. Open questions for the owner (decisions, not research)

1. **SJC host:** downsize (save ~$80/mo) or repurpose as a second admin domain (same cost, better trust)? *Recommendation: repurpose, if the invoice shows the spend is already committed.*
2. **Vultr invoice:** the visible fleet is ~$420–460, reported spend is ~$500. Confirm what the difference is before any new purchase.
3. **Witness Network application:** this must be sent by a person from a monitored address. `firmeai2026@gmail.com` works; `security@cainstudio.online` reads better to a community maintainer.
4. **Phase 5 pricing:** is $1,500–$3,000 per Witnessed Evidence Pack an add-on we are willing to quote this month, or do we wait for the first audit to close?

---

## 12. Sources

Live/repository:
- `scripts/cain42_bft/byzantine_health.py` — the `DEGRADED` verdict in §2.1
- `docs/audits/PBFT-SAFETY-INCIDENT-2026-11-15.md` — the equivocation incident and root-cause questions
- `docs/audits/CLUSTER-OUTAGE-VULTR-2026-11-16.md` — payment lockout, 1.636 h interrupted soak
- `docs/audits/CAIN42-REMEDIATION-STATUS-2026-11-16.md` — what is fixed vs open
- `docs/ops/VULTR-COST-CUT-2026-11-14.md` — host sizes, disk hogs
- `scripts/cain42_site/build_proof_tlog.py`, `clawx-site/evidence/tlog/logs.json` — RFC 6962 log, C2SP checkpoints, 0 witnesses
- `platform-gateway/cluster_api.py` — the status endpoint that reports `cluster-cain-001`
- `deploy/multi-region/cain_mr03_deploy_record.json` — the live node identities

External:
- Witness Network participation requirements — https://witness-network.org/participate/
- C2SP transparency log witness protocol v1.0 — https://c2sp.org/tlog-witness
- C2SP cosignatures — https://c2sp.org/tlog-cosignature
- Transparency log witnessing, limits and independence — https://traceseal.io/blog/transparency-log-witnesses/
- HotStuff-2 / Mysticeti / DAG-BFT state of the art — https://eprint.iacr.org/2023/397 ; https://sonnino.com/papers/beluga.pdf
- Confidential Containers overview — https://confidentialcontainers.org/docs/overview/
- NVIDIA CoCo reference architecture GA 1.0 (May 2026) — https://docs.nvidia.com/confidential-computing/containers/overview
- Confidential GPU/CPU provider price comparison (Nov 2026) — https://voltagegpu.com/compare/confidential-gpu-clouds
- Agent-hypervisor category (Microsoft) — https://microsoft.github.io/agent-governance-toolkit/packages/agent-hypervisor/
- Agent-hypervisor (open source) — https://github.com/sv-pro/agent-hypervisor
- Agent-security market sizing and funding, 2026 — https://www.agentbeam.com/blog/ai-agent-security-market-2026
- Agent-security vendor landscape, Oct 2026 — https://wetheflywheel.com/en/guides/ai-agent-security-vendors/
- MCP authorization spec (2026-07-28) — https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- Anthropic provable inference (FlashProve), Nov 2026 — https://www.anthropic.com/research/provable-inference
- Verifiable-inference market and hybrid TEE→ZK path — https://www.zkm.io/blog/proof-of-inference
- Vultr pricing (no confidential-compute SKU) — https://www.vultr.com/pricing/

---

**Honesty invariants for this document.** The live verdict is reproducible and dated. Cost numbers are estimates from visible instance sizes plus the operator's reported spend; there is no Vultr invoice in the repository. Nothing here is a certification, an audit, or a valuation. No witness has cosigned anything yet, so the document does not claim independent verification. The team is Vincent Noriega (founder), Lena Noriega and Monica Diaz.
