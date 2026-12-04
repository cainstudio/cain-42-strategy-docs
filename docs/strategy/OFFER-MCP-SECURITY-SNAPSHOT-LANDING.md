# Landing Page Copy — MCP Security Snapshot ($2,500)

*Ready-to-paste copy for a one-page site (`/snapshot`). Companion to
`docs/business/OFFER_MCP_SECURITY_SNAPSHOT.md`. Honesty rules apply: no "unhackable", no guarantee,
no certification, no valuation. Replace `[your name]` / `[link]` before publishing.*

---

## HERO

# Your agent trusts its MCP tools. Do you know what they're telling it?

**A fixed-price MCP Security Snapshot: every tool your agent can call, reviewed for the attacks that
actually get agents to misbehave — in 5 business days.**

**$2,500 founding price (first 3 clients) · $3,500 standard.**
[Book a 20-minute call →] · [See a sample report →]

*No subscription. No sales call required. A report, not a score.*

---

## THE PROBLEM

MCP (Model Context Protocol) let your agent talk to real tools — files, databases, APIs, the shell. That
is the point, and it is also the risk.

- A tool's **description** is text your LLM reads. It can carry a prompt injection.
- A tool's **schema or example output** can leak a key or a token.
- A tool can accept an unconstrained parameter (`path`, `command`, `url`) that turns a "read" into a write.
- Per-tool permissions can all pass while the **end-to-end effect** is unsafe.

Enterprise buyers and their security reviewers are starting to ask exactly this — *"how do you govern what
your agents can do?"* — and most teams don't have an answer.

---

## WHAT YOU GET

1. **Tool-definition scan.** Every MCP tool (name, description, `input_schema`, examples) checked for:
   - prompt injection hidden in tool descriptions,
   - secret prefixes in schema/example text,
   - dangerously unconstrained parameters.
2. **Boundary review.** How tool calls are authorized: identity, per-call authority, parameter binding,
   default-deny for unknown tools, and what happens on **error/unknown**.
3. **Prioritized fix list.** Every finding with severity, the exact offending field, and the concrete fix.
4. **30-minute walkthrough.** Findings and fixes, on a call, with your engineers.
5. **Optional Guardrail Sprint.** We wire the fixes into your agent (`@cain.guard` / MCP proxy).

**Format:** a written report (PDF + JSON), a severity-ranked finding list, and the walkthrough.

---

## WHAT THIS IS NOT (read this before you buy)

- It is **static analysis of tool definitions + a review of the tool-call boundary**.
- It is **not** source-code review, **not** a live network penetration test, **not** a formal guarantee.
- A clean report means **"no known-pattern issues found."** It does not mean "secure."
- You provide the tool definitions (JSON) or read access to a test MCP server.

We state limits up front because a report you can trust is worth more than one that overclaims.

---

## WHO IT'S FOR

- AI product teams shipping agents that can call tools in production.
- MCP server vendors whose customers ask about security.
- Startups facing a security questionnaire and needing a concrete answer.
- Teams that want a prioritized fix list, not a vague dashboard.

---

## PRICING

| Item | Price |
|---|---|
| **MCP Security Snapshot — founding (first 3)** | **$2,500** |
| MCP Security Snapshot — standard | $3,500 |
| Guardrail Sprint (we implement the fixes) | $10,000–$25,000 |
| Full agent-security audit | from $15,000 |
| Continuous re-testing | $5,000–$20,000 / month |

**Terms:** 50% on signature, 50% on delivery — or 100% upfront at the founding price (saves you the
invoice). 5 business days from receipt of your tool definitions. One round of clarifying questions included.

[Pay the $2,500 founding price →] · [Book a call first →]

---

## HOW IT WORKS

1. **You send the tool definitions** (JSON) or test-server access.
2. **We scan + review** (5 business days).
3. **You get the report** + the walkthrough call.
4. **Optional:** we implement the fixes (Guardrail Sprint).

---

## FAQ

**Is this a penetration test?**
No. It is static analysis of your MCP tool definitions plus a review of your tool-call boundary. If you
need live adversarial testing, that's the Full agent-security audit.

**Will it find everything?**
No one can promise that. It finds known-pattern issues in tool definitions and boundary design. We tell you
what we checked and what we didn't.

**Do you need our source code?**
No. We need the tool definitions as your client sees them. Source access is optional and only for the
larger audit.

**What if you find nothing?**
Then you have evidence your tool definitions look clean — useful for your own security questionnaire — and
we'll tell you the boundaries of that statement.

**Can you fix the issues?**
Yes — that's the Guardrail Sprint ($10k–$25k). Most clients start with the Snapshot.

**Is CAIN certified / SOC 2 / unhackable?**
No, and we won't claim it. We are not a certification body. This is a services engagement.

---

## WHY CAIN

We built CAIN-42: a runtime that sits between agents and consequential actions — an MCP enforcement proxy,
capability tokens, a governed-memory sanitizer, and an adversarial test suite. The Snapshot is the front
half of that system applied to *your* deployment, in five days.

[Book a 20-minute call →]

*This is a services offer. It is not a claim of certification, a guarantee, or a valuation.*

---

# Outreach email (3 versions)

### A. Cold — MCP vendor

**Subject:** quick question about your MCP server's tool descriptions

Hi [name],

I reviewed [product]'s MCP integration and noticed tool descriptions are the main attack surface most teams
never audit — a description can carry a prompt injection straight to the model.

I do a fixed-price **MCP Security Snapshot** ($2,500, 5 days): every tool definition checked for injection,
secret leakage, and unconstrained parameters, plus a review of your tool-call boundary. You get a
prioritized fix list and a 30-minute walkthrough.

Want me to send a sample report? [link]

— [your name]

### B. Cold — AI product team (agent in production)

**Subject:** does your agent's security questionnaire have an MCP answer?

Hi [name],

Teams shipping tool-using agents keep getting the same security question: *what can the agent actually do,
and what stops it?* Most don't have a written answer.

In 5 business days I produce an **MCP Security Snapshot** ($2,500): tool-definition scan + tool-call
boundary review + prioritized fixes + a walkthrough. Not a dashboard, not a subscription.

Worth a 20-minute call? [link]

— [your name]

### C. Warm / referral

**Subject:** [referrer] suggested I reach out

Hi [name],

[referrer] thought this might be relevant — you're running MCP tools in production. I do a fixed-price
MCP Security Snapshot ($2,500): 5 days, a prioritized report on your tool descriptions and boundary, and a
walkthrough. Happy to send a sample first.

— [your name]

---

# Objection handling (say it plainly)

| Objection | Response |
|---|---|
| "We already use an AI scanner." | Scanners cover prompts; this covers *tool definitions and the call boundary*, which is where MCP-specific risk lives. |
| "Too expensive." | One avoided incident or one unblocked enterprise deal pays for it many times over. And it's fixed-price. |
| "We're not a security company." | That's exactly why it's worth $2,500 to have someone who is look at it once. |
| "Can you guarantee we're safe?" | No — and anyone who says yes is selling you something. We tell you what we checked. |
| "Can you just fix it?" | Yes, via the Guardrail Sprint. Most start with the Snapshot so the fix list is grounded in evidence. |
