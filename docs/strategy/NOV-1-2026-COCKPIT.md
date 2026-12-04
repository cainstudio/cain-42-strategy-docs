# NOV 1, 2026 — THE SIX-PRODUCT COCKPIT
## What is live, where it is, and the exact order to work today

**Status:** LIVE in the CAIN-42 Work Station on `cainstudio.online`
**Where:** homepage → `#cain-workstation` → tab **🚀 6 PRODUCTS · NOV 1**
**Data:** `platform-gateway/frontend/workstation-launch.json` (public, no contact data)
**API:** `/workstation/cockpit/state` · `/workstation/cockpit/refresh` · `/workstation/cockpit/draft` · `/workstation/cockpit/stage`
**Factory:** `python3 -m cain_audit.cli deliver <product> --payload in.json --client "Name"`

---

## 1. The seven products

| # | Product | Price | TAT | Buyer trigger | ID |
|---|---|---|---|---|---|
| 1 | Insurability Brief | $2,500 / $5,000 fleet | 5 days | Broker needs a technical review for AI insurance | `insurance-brief` |
| 2 | Agent Safety Evidence Pack | $1,500 | 48h | Buyer sent an AI-agent safety questionnaire | `safety-pack` |
| 3 | Fleet Passport | $2,500 / $5,000 + $500/mo | 5 days | "How many agents do we run and what can each reach?" | `fleet-passport` |
| 4 | Agent Policy Red Team | $1,500 / $3,500 fleet | 72h | "Our guardrail has never been tested" | `policy-redteam` |
| 5 | Black Box (incident) | $2,500 / $1,000 mo standby | 72h | An agent did something nobody can explain | `black-box` |
| 6 | MCP / Agent Tool Review | $2,500 / $5,000 | 48h | An agent tool can touch money, email or customer data | `mcp-review` |

Every product is real code: a deterministic engine, a rendered document, an Ed25519-signed record chained by
SHA-256, and a bundle whose own standalone verifier must pass before the deliverable is issued.

**Proof it works today:**

```
python3 -m cain_audit.cli selftest
→ 6 passed / 6 total, each bundle verified by verify_keystone.py
```

---

## 2. The cockpit

One deck, three tickers, six cards, eight steps.

- **Stats strip** — pipeline value, leads, drafts ready, sent today, paid, engines verified.
- **Ticker 1 · SIGNALS** — live companies routed to a product, with band and score.
- **Ticker 2 · MONEY** — every product's price floor, turnaround and lead count.
- **Ticker 3 · ACTIVITY** — what the agents just did.
- **Six cards** — price, trigger, live lead/draft counts, last-bundle proof light, playbook, copy
  outreach, copy delivery command.
- **Today, hour by hour** — the eight blocks below, checkable, saved in the browser.
- **Selling agents** — who ran, when, and what they produced.

No contact details are published. Names and emails stay in `artifacts/workstation/sales-pipeline.json`
(mode 0600) and are only returned by the authenticated endpoints.

---

## 3. Today, in order

| Time | Minutes | Block |
|---|---|---|
| 08:00 | 15 | Read the cockpit. A red proof light is fixed before anything is sold. |
| 08:15 | 120 | Send 20 first-touch messages from the drafted queue. One ask: 15 minutes. |
| 10:15 | 180 | Deliver the first paid artifact. Read the report by hand before it goes out. |
| 13:15 | 90 | Build one redacted sample Insurability Brief (the broker-opening asset). |
| 14:45 | 60 | Answer every reply; nudge every message older than 3 days. |
| 15:45 | 90 | Bounty block: one public MCP server, responsible disclosure only. |
| 17:15 | 45 | Publish one anonymised proof artifact with its verifier. |
| 18:00 | 30 | Clock out in the operator ledger; fill the scoreboard. |

**The floor that decides the week:** 20 messages a day, 100 a week. If that number is not met, nothing else
in this document matters.

---

## 4. Daily commands

```bash
# run the agents and rebuild the cockpit (also runs every 15 minutes via cron)
python3 -m cain_audit.cli sell

# prove all seven products still deliver and verify
python3 -m cain_audit.cli selftest

# the price book
python3 -m cain_audit.cli products

# produce a deliverable
python3 -m cain_audit.cli deliver insurance-brief --payload payload.json --client "Acme"

# verify a bundle the way a client would (imports no CAIN code)
python3 -m cain_audit.cli verify artifacts/deliveries/acme/<run>/evidence.zip

# pipeline
python3 -m cain_audit.cli pipeline
python3 -m cain_audit.cli add-lead --company "Acme" --signal "MCP server can move money" --source manual
python3 -m cain_audit.cli draft acme
python3 -m cain_audit.cli stage acme sent
python3 -m cain_audit.cli stage acme won --amount 2500
```

Payload shapes are shown on each product card under **Input**.

---

## 5. The agents

| Agent | What it does | Cadence |
|---|---|---|
| Registry scout | Pulls companies shipping MCP servers that touch money/data from the registry lead file | 15 min, capped at 12 new leads/day |
| Feed router | Keeps only live web items that match a product trigger | 15 min |
| Qualifier | Scores 0–100 from blast radius and trigger language; explains every point | 15 min |
| Drafter | Writes a first-touch message from the real finding and the product template | 15 min |
| Pipeline | Lists follow-ups due at 3, 7+ days | 15 min |
| Proof | Re-verifies the latest bundle of each product | 15 min |
| Opportunity scout | The existing 15-source governed fleet | 15 min |
| Cockpit | Rebuilds the public JSON and heartbeats | 15 min |

Every agent is deterministic and keyless. **No agent sends anything.** Cold outreach sent by a machine
without review burns the domain and cannot answer a reply; Vicente sends and signs.

---

## 6. Honesty invariants

- Prices are proposals, not validated rates. No revenue is claimed anywhere in the cockpit.
- No insurer, MGA or broker has adopted the Insurability Brief. It is a target, not a customer.
- "Engines verified 6/6" means the self-test bundles verify; it is not customer proof.
- A deliverable that fails its own verifier is never issued — the code exits non-zero.
- An empty or invalid input raises; the product refuses to issue rather than issuing an UNKNOWN as a pass.
- Revenue requires a paying counterparty. Running CAIN on nothing earns nothing.
- Team of three: Vincent Noriega (founder), Lena Noriega, Monica Diaz.
