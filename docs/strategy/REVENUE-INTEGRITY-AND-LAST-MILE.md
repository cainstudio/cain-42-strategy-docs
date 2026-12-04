# Revenue Integrity and the Last Mile

**Built:** 2026-11-14
**Owner:** FIRME AI CORPORATION
**Status:** implemented and tested; sending remains human-gated and requires one credential

## Why this exists

CAIN-42 had a delivery engine that passed 7/7, a scanner that found real issues in
4,649 public repositories, and 60 personalized drafts with real public contact
addresses. It had sent **zero** messages. At the same time, a separate pipeline
reported **$6,504,000** from 2,860 leads, none of which had an email address.

The constraint was never another module. It was the last mile: honest numbers,
a review gate, a send channel, and a human decision.

## What is now enforced

### 1. No uncontactable lead is money

`cain_audit/sales.py` reports:

- `contactable_leads` / `uncontactable_leads`
- `pipeline_nominal_usd` — the old vanity number, clearly labelled
- `pipeline_contactable_usd` — open value with a real address
- `pipeline_weighted_usd` — contactable × stage probability (3% drafted, 10% sent, 25% replied)
- `blocked_value_usd` — nominal minus contactable

`pipeline_usd` is the weighted, contactable value. It is **$0** today. That is the
correct number and the one that should be on the dashboard.

### 2. A draft must pass a review gate before approval

`review_queue()` grades every drafted message:

- a concrete finding path/line and a public permalink;
- a valid, non-bot public contact;
- no duplicate contact across leads;
- no unfilled `[your name]` / `[postal address]`;
- an opt-out line and the postal address;
- subject and body length bounds.

Statuses: `READY`, `NEEDS_FIX`, `BLOCK`. `approve_ready()` approves only `READY`
rows at or above the score floor, and only when a person passes `--yes`.

Live result on 2026-11-14: **59 READY, 1 NEEDS_FIX (duplicate contact)**.

### 3. A human-gated send path

`send_approved()`:

- dry-run by default;
- requires `execute=True` **and** `confirm="SEND"`;
- only sends `approved` leads;
- enforces the suppression list and the daily cap;
- records `sent_at` and a provider receipt, and never sends the same lead twice;
- supports SMTP STARTTLS and Resend HTTPS;
- appends the sender's legal postal address and an opt-out if a draft dropped it;
- sets `List-Unsubscribe` and `List-Unsubscribe-Post`.

Nothing sends automatically. No cron job calls it. A person approves and a person
executes.

### 4. Preflight before any send

`preflight()` checks, read-only:

- sender identity and postal address;
- SMTP/Resend credential presence;
- the review queue;
- the live offer URL and the public verifier URL.

It returns `ready_to_send` only when every check passes.

## Operating commands

```bash
python3 -m cain_audit.cli revenue --write          # live funnel + path to $1M
python3 -m cain_audit.proofloop_office preflight    # no mail sent
python3 -m cain_audit.proofloop_office review       # grade the drafts
python3 -m cain_audit.proofloop_office send-pack --limit 10   # .eml + Gmail compose, sends nothing
python3 -m cain_audit.proofloop_office approve-ready --limit 10 --yes
python3 -m cain_audit.proofloop_office send --limit 10 --execute --yes
python3 -m cain_audit.proofloop_office mark <repo> sent
python3 -m cain_audit.proofloop_office mark <repo> paid --amount 500
```

When no SMTP credential exists, `send-pack` is the fastest path: it writes one
`.eml` per lead, a copy-paste markdown file, and a local HTML page whose
"Compose in Gmail" buttons open a pre-filled message. Nothing is sent by the tool.

Mail credentials live in `artifacts/proofloop-sales/mail.env` (chmod 600, never
committed):

```ini
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=you@example.com
SMTP_PASSWORD=<app password>
```

`RESEND_API_KEY` is an alternative when SMTP is blocked.

## Guardrails (do not loosen)

- A person approves each batch after reading the READY rows.
- Never approve `NEEDS_FIX` or `BLOCK`.
- Never send to a suppressed address.
- Never remove the daily cap to "catch up".
- Never reuse a contact for multiple products in the same week.
- Never claim a reply, customer, or revenue that is not in the ledger.
- Never call a draft "verified" because it scored 100; the score checks form, not truth.

## Honest unit economics

The engine writes `artifacts/revenue/revenue-path.json` and
`reports/REVENUE-PATH.md`. It does not forecast. It computes required volume from
explicit assumptions and names the binding constraint.

At the 2026-11-14 baseline the binding constraint is `no_contactable_buyers` in
the URL-only pipeline, followed by `drafts_not_approved` and `no_send_credentials`.
After those, the constraint becomes `no_inbound_traffic` and
`no_third_party_assurance`.

## What is still not true

- No third-party audit, SOC 2, or certification.
- No remote model provider; local models are tiny CPU models.
- No named paying case study in the office ledger.
- Prices are proposals, not validated rates.
- Revenue and customers are founder-attested unless an invoice is attached.

The instrument is honest now. The result still depends on a person sending,
listening, and closing.
