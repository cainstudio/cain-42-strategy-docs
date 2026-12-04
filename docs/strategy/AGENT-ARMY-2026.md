# The CAIN audit agent army

**Status:** working delivery layer, 2026-10-31
**Scope:** extends `cain_audit/` (an existing product). No new moat, no new platform.
**Purpose:** run the audit products 24/7 without a human assembling each deliverable by hand.

---

## 1. What the market actually pays for

Company-disclosed / press-reported figures, October 2026. These are run-rates and ARR as
reported by the companies or by trade press, not audited financials.

| Product | Reported scale | What is actually sold |
|---|---|---|
| Claude Code (Anthropic) | >$2.5B revenue run-rate | coding agent, seats + API |
| Cognition / Devin | $900M run-rate | autonomous software engineer |
| Salesforce Agentforce | $800M product ARR | agents inside an owned distribution channel |
| Genspark | >$250M ARR | general work agent |
| EliseAI | >$200M ARR | housing + healthcare operations |
| Sierra | >$150M ARR | customer experience, priced per outcome |
| Replit | $150M annualized | app-building agent |
| Capacity / Emergent / Fin | ~$100M each | support, app building, ticket resolution |
| Base44 | ~$1.5M in first month | app building; acquired by Wix for $80M |
| Daytona | $1M ARR in ~2 months | **runtime infrastructure for agents** |
| GC AI | $1M → $10.8M ARR in a year | legal workflow |
| Tasklet / Lyzr / Deliverance | $5M–$12M ARR | narrow agent products |

### The six patterns that repeat

1. **A named job, not a chatbot.** Every winner owns one workflow. Horizontal
   "do anything" agents are where the failure statistics live.
2. **Outcome pricing.** Intercom Fin: $0.99 per resolved conversation. Zendesk:
   $1.50–$2.00 per automated resolution. Buyers pay for a result they already measure.
3. **Reliability is the product.** 70–95% of agents fail in real workflows, and a
   three-agent chain at 70% each succeeds 34% of the time. Evals, sandboxes, retries
   and proof beat prompt engineering.
4. **Infrastructure can beat applications for a small team.** Daytona sold the runtime,
   not the agent, and reached $1M ARR in about 60 days.
5. **Borrow distribution.** Agentforce rides Salesforce; Fin rides Intercom.
6. **Security is a line item on every deployment.** MCP servers average 34/100 on
   security, roughly 7,000 are internet-exposed, and only 14.4% of agents reach
   production with full security approval.

### What does not work

- "Passive income agent armies" with no product and no payer.
- Fully autonomous trading bots (the CFTC has repeatedly warned; a $950M forex case
  was filed in September 2026).
- Unverified multi-agent chains, which compound errors instead of output.

### The CAIN wedge

The scarce asset is not another agent. It is **proof**: a deterministic detector, an
independent check, and a signed artifact that a buyer can re-verify offline without
trusting us. `cain_audit` already produces exactly that. The army is the delivery
system around it.

---

## 2. Why a queue, and why not the existing runtimes

The repository already has three orchestration-shaped things:

| Existing | What it is | Why it is not this |
|---|---|---|
| `clawx/continuous_loop.py`, `clawx/scheduler.py` | governed conversational objectives; scheduler has `due_wakes()` | no consumer, and its unit of work is a chat intent, not a billable audit |
| `cain/mission_control/durable_runtime.py` | signed mission journal, crash recovery | a mission journal, not a work queue with leases and retries |
| `talos-coder/daemon/loop.py` | LLM agent loop | needs a model and tools; audit delivery must work without one |

The missing piece was concrete: **no job queue existed anywhere in the repo**, and no
process consumed the scheduler. `cain_audit/queue.py` fills exactly that gap. It can be
driven by the existing supervisor later; it does not replace any of the above.

---

## 3. Architecture

```
                 inbox/<client>/repo
                          |
                    intake.directory        (dedupe by content fingerprint)
                          |
                    +-----v------+
                    |  SQLite WAL |  jobs: queued -> leased -> succeeded | dead
                    +-----+------+
                          |
        +-----------------+------------------+
        |                 |                  |
 audit.fabrication   audit.mcp         bundle.verify
 (cainwitness)      (mcp-security-     (independent re-check
        |            scanner)           before release)
        +-----------------+------------------+
                          |
                  signed evidence.zip
                  (Ed25519 + SHA-256 chain,
                   standalone verifier inside)
                          |
                     ops.digest  ->  artifacts/army/digests/
```

### Agents shipped

| Kind | Does | Fails closed when |
|---|---|---|
| `audit.fabrication` | runs `cainwitness` over a repo, renders the report, signs and bundles it | the bundle fails its own verifier, or no source matched (no UNKNOWN is issued as a pass) |
| `audit.mcp` | scans an MCP `tools/list` document | the same self-check rule |
| `bundle.verify` | independently verifies a bundle before release | the verifier exits non-zero or the key is not pinned |
| `intake.directory` | enqueues one audit per client folder, deduped by content fingerprint | never silently re-bills an unchanged folder |
| `ops.digest` | writes the daily operator digest | counts only jobs other than itself |

### Queue semantics

- `BEGIN IMMEDIATE` claim, so two workers never take the same job.
- Lease expiry returns abandoned work to the queue.
- Exponential backoff, then `dead`; a dead job is never counted as delivered.
- `idempotency_key` prevents duplicate delivery of the same folder at the same tier.
- `retry` is explicit; nothing auto-revives dead work.

---

## 4. Commands

```bash
# list agents
python3 -m cain_audit.cli agents

# queue instead of running inline
python3 -m cain_audit.cli submit-audit ./client-repo --client "Acme" --tier standard
python3 -m cain_audit.cli submit-mcp tools.json --client "Acme"

# any registered agent
python3 -m cain_audit.cli enqueue ops.digest --payload '{}'
python3 -m cain_audit.cli enqueue intake.directory --payload '{"inbox":"./inbox"}'

# work
python3 -m cain_audit.cli work --once          # drain and exit
python3 -m cain_audit.cli work --poll 2        # stay alive

# observe
python3 -m cain_audit.cli status
python3 -m cain_audit.cli status --json
python3 -m cain_audit.cli retry --kind audit.fabrication
```

Exit code of `work` is non-zero when any job reached `dead`, so a cron wrapper can
alert instead of assuming a silent success.

### 24/7

```bash
sudo deploy/cain-army/install.sh          # systemd worker + daily digest timer
# or, cron:
*/5 * * * * /root/cain-studio-platform/deploy/cain-army/run-once.sh
10 18 * * * /root/cain-studio-platform/deploy/cain-army/digest.sh
```

Drop a client repository at `inbox/<client-name>/repo/` and the next tick audits it.

---

## 5. Invariants

1. **No verification, no delivery.** Every artifact must pass its own verifier before
   the job is marked `succeeded`.
2. **A crash loses nothing.** Work is leased and reclaimable; the queue survives restart.
3. **No double billing.** Idempotency is keyed on client + tier + a content fingerprint.
4. **No LLM dependency.** The delivery path is deterministic; a missing API key cannot
   become a fake "delivered" state.
5. **Dead is visible.** `status`, the digest, and the `work` exit code all surface it.

---

## 6. What is deliberately not built yet

- **Payment → job webhook.** Stripe is still a Payment Link; a paid deposit does not
  yet enqueue an audit. This is the highest-value next agent (`billing.intake`).
- **Proposal and narration agents.** Deterministic templates are fine; an LLM narration
  layer is optional and must never invent findings.
- **Outbound outreach.** Deliberately manual: consent, deliverability and
  anti-spam law are not things an agent should improvise.
- **Multi-host queue.** SQLite is correct for one host. For a fleet, put the same
  handlers behind the durable runtime or a real broker; do not pretend WAL is
  distributed consensus.
- **Hosted self-serve scanner.** Needs traffic, billing and abuse controls.

---

## 7. Where the money is

| Stream | How the army helps |
|---|---|
| #1 Fabrication Audit ($1,500/$3,500/$6,000) | intake → audit → signed bundle, unattended |
| #2 MCP / Agent Security Review ($2,500/$7,500) | same pipeline, different detector |
| #5 Fix + Prove ($500–$2,500) | attach to every delivered audit |
| #3 Trust Desk ($1.5k–$4k/mo) | re-run the same audit on a schedule and diff the result |
| #4 Evidence Pack ($2k–$10k) | the bundle is already the evidence pack |

The army does not create demand. It removes the labour between a paid engagement and
a delivered artifact, which is the part that caps a small team.

---

## 8. Sources

- New Market Pitch, *Top agentic AI startups by revenue* (Oct 2026)
- Forbes, *Why AI agent startups are becoming the new solo-founder playbook* (Aug 2026)
- Fortune, *Solo founders using AI to do the work of entire teams* (May 2026)
- Daytona, *$1M ARR in 2 months* (2026)
- Product Market Fit, *GC AI: $1M to $10.8M ARR* (2026)
- Fiddler AI, *AI agent failure rate* (2026); Gartner agentic-AI cancellation forecast
- Deloitte, *Outcome-based pricing for agentic AI* (Jun 2026); Intercom Fin and Zendesk price pages
- Practical DevSecOps, *MCP security statistics 2026*; CSA/GTIG AI vulnerability reports
- Linux Foundation, *A2A surpasses 150 organizations* (Apr 2026); x402 / AP2 documentation
