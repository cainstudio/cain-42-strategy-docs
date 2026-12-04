# Witness Network application — cain-mr-03 transparency log

**Date prepared:** 2026-11-16
**Status:** READY TO SEND. A **human** must send it from a monitored address.
**Why a human:** the Witness Network's participation page says "The maintainers may ignore requests from AI agents. In other words, we recommend human-to-human communication in the witness network." This document is a draft; it is not an application until a person sends it.

---

## 1. What is being applied for

A `staging` listing for the CAIN-42 transparency log that covers the live PBFT cluster `cain-mr-03`. Acceptance would give the log its **first cosignatures from parties CAIN does not operate** — the missing piece of the evidence plane.

## 2. The exact values the page asks for

| Field | Value |
|---|---|
| Origin line | `clawx.click/tlog/cain-mr-03` |
| Public key (vkey, key type `0x01` Ed25519) | `clawx.click/tlog+6dd85920+ASvui88if62Y3BQj9McckFLjl3ACZJa+S1atq+N4N9zp` |
| Add-checkpoint rate (`qpd`) | `24` (hourly; the client sends the latest checkpoint once per hour) |
| Log list | `staging` |
| Contact | `security@cainstudio.online` (monitored) |
| Checkpoint URL | `https://clawx.click/evidence/tlog/cain-mr-03/checkpoint.txt` |
| Tiles | not implemented yet — the current checkpoint carries the root and is verified against the published leaf index |
| Expected lifetime | long-running; the domain and key are intended to be permanent |
| Current size | see `https://clawx.click/evidence/tlog/logs.json` (`logs["cain-mr-03"].size`) |

## 3. Email to send

To: `participate@lists.witness-network.org`
Subject: `Log participation request: clawx.click/tlog/cain-mr-03 (staging)`

```
Hello Witness Network maintainers,

We would like to add a transparency log to the STAGING log list.

Origin line: clawx.click/tlog/cain-mr-03
Public key (vkey, key type 0x01 Ed25519):
  clawx.click/tlog+6dd85920+ASvui88if62Y3BQj9McckFLjl3ACZJa+S1atq+N4N9zp
Add-checkpoint rate: 24 per day (hourly)
Log list: staging
Contact: security@cainstudio.online

Checkpoint:
  https://clawx.click/evidence/tlog/cain-mr-03/checkpoint.txt
Log metadata (origins, sizes, roots, checkpoint history):
  https://clawx.click/evidence/tlog/logs.json

What the log records: one leaf per hourly operational proof of a four-node
Byzantine-fault-tolerant cluster (N=4, f=1, quorum 3). Each leaf is the SHA-256
of a signed proof. The log is RFC 6962: leaf hash = SHA-256(0x00 || proof_hash),
node hash = SHA-256(0x01 || left || right). Checkpoints follow
c2sp.org/tlog-checkpoint and are signed as notes with the key above. Every
checkpoint is also timestamped by two outside RFC 3161 authorities (FreeTSA and
DigiCert) and the tokens are published next to the checkpoint.

Implementation notes: our client speaks c2sp.org/tlog-witness (add-checkpoint with
old size plus an RFC 6962 consistency proof, 404 handling) and verifies every
returned cosignature against a pinned key before storing or serving it. We are
happy to test against a staging witness and to fix any non-conformance.

We are applying because the log's honest limitation today is that every existing
signature is from the same operator on the same host. Independent cosignatures
are the point of the application, not a nice-to-have.

The log is small (a few leaves per hour at most). If anything about the rate,
format, or the key needs to change for staging, we will change it.

Thank you,
<your name>
FIRME AI CORPORATION
security@cainstudio.online
https://cainstudio.online
```

## 4. Before sending — checklist

- [x] Log covers the live cluster (`cain-mr-03`), not a retired one.
- [x] Checkpoint is publicly served (HTTP 200) at the URL above.
- [x] Log signature verifies offline with `verify_tlog_offline.py`.
- [x] The client can parse and verify a cosignature/v1 line (6 tests).
- [x] RFC 6962 consistency proofs generate and verify for every size pair 0..24.
- [ ] A person has read the log's contents and is willing to answer questions about it.
- [ ] `security@cainstudio.online` is actually monitored (confirm before sending).

## 5. After acceptance — what to change

1. Add the witness to `artifacts/tlog/witnesses.json` with the **vkey the operator publishes** (never a key sent in email):
   ```json
   {"witnesses": [{"name": "w.example.org", "url": "https://w.example.org/add-checkpoint",
                   "vkey": "w.example.org+abcd1234+BJ..."}], "quorum": 2}
   ```
2. Run the client and verify before trusting it:
   ```bash
   python3 scripts/cain42_site/tlog_witness.py run --cluster cain-mr-03 --send
   python3 scripts/cain42_site/tlog_witness.py verify --cluster cain-mr-03
   ```
3. Confirm the cosignature is on the public checkpoint and that the offline verifier now passes the quorum check:
   ```bash
   python3 scripts/cain42_site/verify_tlog_offline.py \
     --checkpoint clawx-site/evidence/tlog/cain-mr-03/checkpoint.txt \
     --index clawx-site/evidence/hourly-proof-mr03/index.json \
     --log-vkey "$(python3 -c "import json;print(json.load(open('clawx-site/evidence/tlog/logs.json'))['vkey'])")" \
     --witness-policy artifacts/tlog/witnesses.json
   ```
4. Only then may any page say "cosigned by N independent witnesses". Until then: **0**.

## 6. What acceptance would and would not prove

- **Would prove:** the log's history is append-only relative to parties that do not answer to CAIN, and a split view now requires deceiving them.
- **Would not prove:** that the entries are true. A witness is content-blind. It checks consistency, not meaning.
- **Would not make** the cluster safe, audited, certified, or production-ready. It fixes one specific honesty gap: `witness_cosignatures: 0`.

## 7. If the application is rejected or delayed

The client and verifier are still correct and still useful. The honest state remains `witness_cosignatures: 0`, and every page that touches this must say so. Do not substitute a CAIN-operated witness and call it independent; a witness on our own infrastructure changes nothing about the trust model.
