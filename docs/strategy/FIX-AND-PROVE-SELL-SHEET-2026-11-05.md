# Fix + Prove — sell sheet (2026-11-05)

**One line:** We close the finding and hand you a signed proof that your own test failed before the fix and passes
after it.

This is stream #5 of the operator playbook. It is sold **on top of** a Fabrication Audit or an MCP/agent review,
not as a standalone security audit.

---

## 1. The buyer and the trigger

**Buyer:** a team that already has a finding — from our review, from their own scanner, or from a customer's
questionnaire — and needs it closed with evidence they can forward.

**Trigger phrases:**

- "Our buyer asked us to show the issue is fixed."
- "We have the finding; we do not have the patch, the test, or the proof."
- "Our auditor wants something they can re-run, not a PDF that says 'resolved'."

**Do not sell:** "your whole system is safe", an audit, a certification, or compliance urgency.

---

## 2. What the customer supplies, what we deliver

| Customer supplies | We deliver |
|---|---|
| The finding (one sentence + file/line if known) | The patch on a branch |
| A scoped copy of the repo, or the one file | The customer's acceptance test, run on the old and new code |
| **One acceptance test** that should fail today and pass when the finding is closed | A signed, hash-chained record naming them as the test author |
| A named contact for the record | A standalone verifier (no CAIN code) and a short note they can forward |

The customer's test is the independent author. If they cannot write one, we can help them shape it, but they own it.
A test written by the fixer cannot prove the fix.

---

## 3. Prices (proposals, not validated rates)

| Tier | Scope | Price |
|---|---|---|
| Small | one function, one test, stdlib-only | **$500** |
| Standard | one module with project tests, one finding | **$1,500** |
| Complex | multiple files, dependencies, flaky project tests | **$2,500** |

50% deposit. 1–2 weeks. If the proof does not hold, the verdict is `NOT_VERIFIED` and the balance is not billed.

---

## 4. What "proved" means — and what it does not

`VERIFIED_FIX` requires every one of these:

1. FALSEWORK (deterministic) found the specific defect before the fix.
2. The customer's acceptance test **fails on the original** and **passes on the fix**, in an isolated sandbox.
3. FALSEWORK re-scans the fixed file and the finding is gone; no new MEDIUM-or-worse finding appears.
4. The fix-safety guard passes: public API kept, no new dependency, no network/subprocess/eval/file-write added.
5. The record is canonical-JSON, SHA-256 chained and Ed25519 signed; the offline verifier re-checks all of it.

**Does not prove:** the rest of the system, other defects, the customer's deployment, or that the test suite is
complete. It proves this finding against this test. That is the product.

When `CAIN_API_KEY` is configured on the delivery host, the verified record is also co-signed by the CAIN-42 quorum
(`N=3f+1`, `Q=2f+1`). Consensus co-signs the record hash; it never makes an unverified fix verified.

---

## 5. Delivery command (operator)

```bash
# 1. Scan and rank findings (free, deterministic).
python3 -m keystone.run repo-scan /path/to/scoped/repo --sarif /tmp/findings.sarif

# 2. The customer's test is saved verbatim. The fixer writes the fixed file.
#    KEYSTONE proves it and signs the record.
python3 -m keystone.run customer /path/to/module.py \
  --fixed /tmp/module.fixed.py \
  --acceptance-test /tmp/customer_acceptance_test.py \
  --customer "Acme" \
  --actor "KEYSTONE" \
  --ledger /app/data/keystone/ledger.jsonl

# 3. Verify the record independently.
python3 -m keystone.run ledger-audit --ledger /app/data/keystone/ledger.jsonl
```

Or through the delivery product (same proof, packaged for the buyer):

```bash
python3 -m cain_audit.cli deliver fix-prove --client "Acme" --payload /tmp/fix_prove.json
```

`/tmp/fix_prove.json` carries `finding`, `original_source`, `fixed_source`, `test_source`, and optionally
`test_author` / `test_author_lab`. Without a declared independent author the delivery is refused.

---

## 6. Three messages to send today

**A — to an existing review client**

> Subject: closing the finding we gave you
>
> Hi {first_name} — the review found the issue; the next step is the patch and proof. You write one test that should
> fail today and pass when it is closed. We ship the patch and a signed record showing your test failed before and
> passes after. $1,500 for the first one. Send the test and the file, and I will run it this week.

**B — to a vendor whose buyer asked for evidence**

> Subject: the "show me it is fixed" request
>
> Hi {first_name} — when your buyer asks for proof, a screenshot is not evidence. We run your acceptance test against
> the old and new code in an isolated sandbox and sign the result; your buyer can re-run the verifier without us.
> $1,500 per finding, 50% to start.

**C — follow-up after 3 days**

> Subject: one test, one proof
>
> {first_name} — if the test is the blocker, send me the behaviour in one sentence and I will draft the test for your
> approval. You own it; we prove against it. Worth 20 minutes?

---

## 7. Honesty box (do not remove)

- No third-party audit, no SOC 2, no certification.
- Customers and revenue remain founder-attested and small; do not describe revenue as ARR.
- FALSEWORK is a deterministic heuristic; determinism is not correctness.
- The proof is only as strong as the customer's test and the code scope we ran.
- The team is **Vincent Noriega (founder), Lena Noriega, Monica Diaz** — not a one-person effort.
- Prices here are proposals; nothing in this sheet is a validated rate or a guarantee of results.
