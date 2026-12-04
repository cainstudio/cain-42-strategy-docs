# CAIN-42 Sales Office — operator guide

**The Work Station is Vicente Noriega's sales office.** It is not a dashboard about the product; it is the place the product is sold, demonstrated, proved, edited and posted from.

Canonical surface: `https://cainstudio.online/#cain-workstation`
Code: `platform-gateway/frontend/workstation.js`, `workstation.css`, `workstation-*.json`, `cain_audit/governor.py`, `platform-gateway/routers/workstation_operator.py`, `platform-gateway/routers/workstation_publish.py`.

## The seven decks

| Deck | What it is for |
|---|---|
| **My Desk** | Shift clock, agenda, scoreboard, paid ledger, money dials, next best action, the "sell in 60 seconds" card. |
| **Sales Floor** | Quota + commission dashboard, 10 revenue streams, 24 productized offers, live MCP scan, deal builder, contract/NDA checklist, payment guardrails. |
| **Lead Radar** | 15 governed agents scanning every 15 minutes, source health, 160 researched AI-agent money models, 260 opportunities, market signals. |
| **Outreach** | Pipeline, composer, 7 offer templates, day-0/4/10 sequences, follow-ups, subject tester, LinkedIn messages, call timer. |
| **Tools** | Real commands, live proof demos, offer/margin calculator, proposal and invoice generators, delivery QA, 567-item arsenal. |
| **Media** | In-browser photo editor, video clipper, sales-card templates, and posting. |
| **Proof** | CAIN control-plane receipts, operator shift ledger, 15 agent cards, integration wiring, offline verifiers. |

## The sales content

- `workstation-revenue.json` — 10 streams + 24 offers, each with buyer, price, deliverable, demo, proof and first step. Built by `scripts/workstation/build_revenue.py`.
- `workstation-sales-tools.json` — 6 personas, 6 scripts, 3 email sequences, 5 battle cards, 8 security answers, 12 contract items, 8-step daily cadence, 42 seller apps with icons. Built by `scripts/workstation/build_sales_tools.py`.
- `workstation-money-map.json` — 160 researched ways people make money with AI agents, 12 categories, evidence state per item. Built by `scripts/workstation/build_money_map.py`.
- `workstation-integrations.json` — 83 feeds/apps, status `live` or `wire`. Built by `scripts/workstation/build_integrations.py`.
- `workstation-arsenal.json` — 567 products, services and modules with sell/use/build/idea/never-sell tiers.

## The proof (this is the differentiator)

Every one of the 15 scan agents is authorized by the CAIN Trust Runtime Kernel before it runs:

1. authority scope `web.scan` + a short-lived Ed25519 capability token;
2. a host allowlist enforced before a socket opens, including redirects;
3. an out-of-scope probe that must be blocked on every run;
4. a hash-chained receipt with the token, evidence id and verdict;
5. a pinned kernel public key and per-agent proof material.

Verify offline (imports no CAIN code):

```bash
python3 scripts/workstation/verify_governance.py
python3 scripts/workstation/verify_operator.py
```

The browser also recomputes the governance chain in **Proof → Verify chain in browser**.

The operator ledger records Vicente's clock-ins, heartbeats, actions and clock-outs with **server** timestamps. A shift receipt is written only after the kernel authorizes `operator.shift`. The browser clock is stored as a claim and never used for hours.

## Media and posting without leaving

**Media deck** edits photos and video locally in the browser (canvas + MediaRecorder). Nothing uploads to a CAIN server. It exports PNG/WebM, copies to clipboard, grabs a cover frame, and can send an image to the live sales stage as its background.

**Posting** uses the server-side `/workstation/publish` endpoint. It posts in place when a platform is wired:

| Platform | Env |
|---|---|
| Webhook / Zapier / Make / n8n | `CAIN_PUBLISH_WEBHOOK` |
| Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` |
| X | `X_BEARER_TOKEN` (text + link) |
| LinkedIn | `LINKEDIN_ACCESS_TOKEN`, `LINKEDIN_AUTHOR_URN` (text + link) |
| Facebook | `FACEBOOK_PAGE_ID`, `FACEBOOK_PAGE_TOKEN` |
| WhatsApp Cloud | `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_ID`, `WHATSAPP_TO` |
| GitHub | `GITHUB_TOKEN`, `GITHUB_REPO` (issue) |
| Hugging Face | `HF_TOKEN`, `HF_REPO` (asset upload) |

Writes require the operator key (`artifacts/workstation/operator.key`, mode 0600). No key → 503, no post. Every post writes a hash-chained receipt to `workstation-publish.json`. Unwired platforms fall back to download + caption + the platform's own composer, and the UI says so.

## Daily operating cadence

1. Clock in on **My Desk**. Welcome screen appears; the shift receipt is requested if the operator key is armed.
2. Read **Lead Radar** for 10 minutes. Pick one buyer.
3. Hit **Sell in 60 seconds** or open **Sales Floor** and pick a product.
4. Build the pitch, open the live demo, send 10–20 emails.
5. Log calls with the call timer.
6. Deliver paid work; attach Fix + Prove.
7. Make one sales asset in **Media**, post it from **Post it**.
8. Log payments, log the scoreboard, clock out.

## Honesty invariants

- No invented customers, logos, testimonials or revenue.
- Prices are planning ranges from public 2026 buyer data, not quotes or forecasts.
- "Live" in the app stack means reachable with no key; "wire" means it needs a key/OAuth.
- The page never auto-posts. It posts only through the server endpoint and only when the operator key and platform key are armed.
- A deliverable that fails its own verification is not delivered.
