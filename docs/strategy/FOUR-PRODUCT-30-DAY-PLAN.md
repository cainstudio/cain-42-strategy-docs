# CAIN-42: 30-Day Income Plan for the Four Products

**Period:** 2026-10-04 to 2026-11-03
**Scope:** only these four products, nothing else.

| Product | What the buyer gets |
|---|---|
| **RIG** | Short-lived, scoped, revocable identity and capability tokens for each agent, instead of shared API keys |
| **OpenShell** | A governed sandbox: every command an agent runs is policy-checked, confined and receipted |
| **SCITT Clearinghouse** | Tamper-evident audit evidence an auditor can verify without trusting CAIN |
| **MemVault** | Memory and RAG poisoning defense: injected content is caught, quarantined and traced |

**Positioning in one sentence:** *Give each AI agent its own identity, run what it does in a governed sandbox, keep its memory clean, and prove all of it to an auditor.*

## Honest expectation

- Enterprise security deals usually take 3–6 months. Income in 30 days will come from small, fast buyers, not Fortune 500 contracts:
  - AI startups and agencies shipping agents to their own clients
  - developers on self-serve plans
  - one or two paid pilots
- A realistic 30-day target is **$500–$5,000 and 2–3 design partners**. Anything above that is upside. This plan does not promise income.
- Success at day 30 is measured by **paying users and active pilots**, not features.

## The offer (replaces "100 services for $49.75" for these buyers)

| Offer | Price (suggested) | What's in it |
|---|---|---|
| **Developer** | Free | 1 agent identity, sandbox with low limits, 7-day evidence retention |
| **Team** | $99 / month | 25 agents, full OpenShell + MemVault, SCITT evidence export |
| **Agent Security Pilot** | $2,500, 30 days, credited toward an annual plan | Set-up call, policies written with the customer, weekly evidence report, written findings at the end |

These are prices for you to decide; nothing is configured in billing yet.

## Week by week

### Week 1 (Oct 4–10): make the four products sale-ready
Engineering (Claude, daily):
- Day 1–2 **RIG**: audit, fix and deploy. Add a real per-agent signing key (Ed25519), revocation, delegation that can only narrow scope, and SPIFFE-style IDs.
- Day 3–4 **SCITT**: public-key-signed receipts, consistency proofs, and a standalone verifier script an auditor can run offline.
- Day 5–6 **MemVault**: audit, provenance tracking and quarantine. Measure detection on a public prompt-injection benchmark and publish the real number.
- Day 7: **one quickstart** in the Python SDK covering all four in under 10 lines, plus a four-product console page.

Owner (only you can do these):
- **Fix sign-up email (SMTP).** Without it, new users can't finish signing up.
- **Publish the SDK on PyPI** under the `cainstudio` / `cain-trust` name. `pip install` must just work.
- Decide prices and create the Team and Pilot products in Stripe.

### Week 2 (Oct 11–17): find buyers
- **Make a list of 100 specific prospects:** AI startups building agents, AI agencies, and DevOps or platform teams posting about agent security.
- **Send 10 personal messages a day.** Lead with one problem: "your agents share one API key". Offer a free 30-minute agent security review.
- **Publish 2 technical posts**, each with real numbers from the live system:
  - "We gave every agent its own identity: here's the code"
  - "How we proved our audit log can't be edited"
- **Record one 3-minute demo video:** an agent tries a forbidden command, gets refused, and the evidence is shown verifying offline.
- Claude, daily: fix whatever prospects hit in the quickstart; keep the demo flawless.

### Week 3 (Oct 18–24): run pilots
- Target: **2–3 design partners** (free or paid) using the four products on a real agent.
- **Daily check-in** with each partner; Claude fixes their blockers the same day.
- Capture before and after, e.g. "shared key replaced by 12 scoped identities, 3 risky commands blocked".

### Week 4 (Oct 25–Nov 3): convert
- Ask each partner to pay: the Team plan or a paid pilot extension.
- **Write one case study**, with the partner's permission.
- Day 30 review: what sold, what didn't, and what the next 30 days focus on.

## Daily rhythm

| Time | Who | What |
|---|---|---|
| Morning | Claude | Ship one improvement to one of the 4 products: tested, deployed, verified live |
| Midday | You | 10 outreach messages + replies |
| Afternoon | You + Claude | Demos and partner support |
| End of day | Claude | One-paragraph log: what shipped, what's live, what's blocked |

## Numbers to track

- Prospects contacted / replies / demos booked
- Sign-ups that complete (needs SMTP) / SDK installs (needs PyPI)
- Active pilots / paying customers / revenue

## Known blockers to clear in week 1

1. SMTP for sign-up email: owner
2. PyPI publishing: owner
3. Stripe products for the new offers: owner
4. RIG, SCITT and MemVault not yet re-audited: Claude, days 1–6

## What we will not do in these 30 days

- New products, new "evolutions" or mega-prompts
- Hardware products (CXL, Hardware Sentry, Actuation) or the other 16 Frontier products
- Grades or claims that aren't backed by live evidence
