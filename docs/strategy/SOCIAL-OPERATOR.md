# CAIN-42 Social Operator

**Built:** 2026-11-15
**Purpose:** publish evidence-based content on X, LinkedIn, Facebook and Hugging Face
without hiring a social manager, while staying inside platform rules.

## The honest boundary

You asked for agents that post, comment and sell 24/7. This system does **not**
auto-comment, auto-DM, auto-follow, or run fake accounts. Those behaviours are
restricted by every one of these platforms and read as spam. They get accounts
banned, and a banned account destroys the distribution you are trying to build.

What it does instead:

- **Agents do the work:** research, copy, platform formatting, scheduling,
  attribution links, and reply drafts.
- **You do the judgment:** one batch approval for a week or month, and one click
  to send a reply when a real person talks to you.
- **The scheduler does the repetition:** approved posts publish at their scheduled
  time through the official API.

That is the near-automatic version that survives contact with the platforms.

## What it ships

| Module | Function |
|---|---|
| `cain_social/content.py` | 10 evidence-based themes, platform-specific copy, UTM links, 30-day calendar |
| `cain_social/queue.py` | draft → approved → scheduled → posted/failed; no auto-approval |
| `cain_social/publish.py` | official-API publishers for X, LinkedIn, Facebook, Hugging Face; dry-run default; daily caps |
| `cain_social/replies.py` | deterministic reply drafts for price, false-positive, refusal, assurance, and "tell me more" |
| `cain_social/cli.py` | calendar, list, approve, schedule, publish, status, channels, reply |

## What the copy will and will not say

It uses only local measurements: repos scanned, findings, finding rate, top
finding classes. It does not claim customers, revenue, certifications, a
third-party audit, or that evidence is admissible in court. A test fails the
build if forbidden claims appear.

## Setup (one time)

Add credentials to the environment or `.env` (never commit them):

```ini
# X (developer app with write access)
X_BEARER_TOKEN=

# LinkedIn (app with w_member_social; author URN looks like urn:li:person:...)
LINKEDIN_ACCESS_TOKEN=
LINKEDIN_AUTHOR_URN=

# Facebook Page
FACEBOOK_PAGE_ID=
FACEBOOK_PAGE_TOKEN=

# Hugging Face (write token + a Space or repo that will hold the posts)
HF_TOKEN=
HF_SOCIAL_REPO=
HF_SOCIAL_REPO_TYPE=space
```

Check what is configured without revealing secrets:

```bash
python3 -m cain_social.cli channels
```

If a channel is missing, publishing is `BLOCKED`; it never fakes a post.

## Workflow

```bash
# 1. Generate a 30-day calendar and add it to the queue as drafts
python3 -m cain_social.cli calendar --days 30 --write --add

# 2. Read it (one page, 30 posts)
less artifacts/social/CALENDAR.md

# 3. Approve the batch you have read
python3 -m cain_social.cli approve --all --confirm APPROVE

# 4. Move approved posts to scheduled
python3 -m cain_social.cli schedule --all

# 5. Dry run: see what is due and which channels are configured
python3 -m cain_social.cli publish

# 6. Publish due posts
python3 -m cain_social.cli publish --execute --confirm PUBLISH

# 7. Check the queue
python3 -m cain_social.cli status
```

Run step 6 from cron every 15 minutes **after** a batch has been approved. It only
publishes items already in `scheduled`, one per platform per run, with daily caps.

```cron
*/15 * * * * cd /root/cain-studio-platform && ./deploy/cain-army/social-publish.sh >> /var/log/cain-social.log 2>&1
```

The scheduler is the "24/7" part. The approval is the part that keeps the accounts
alive.

## Reply drafts

When a real person comments, paste the comment and get a draft:

```bash
python3 -m cain_social.cli reply "how much does it cost?" --platform x
```

Nothing is sent. You edit and post it. This is the part that must stay human: a
reply is a conversation, and a bad automated reply costs more than a missed one.

## Cadence that does not burn the accounts

- 1 post per day total, rotating platforms (the generated calendar does this).
- Maximum 3 X posts/day, 2 LinkedIn, 2 Facebook, 2 Hugging Face.
- No identical copy across platforms; each platform gets its own text and UTM.
- No more than one promotional post in three; the rest are findings, proof, and
  honest limitations.
- Never automate replies, DMs, follows, or engagement pods.

## Attribution

Every link carries:

```
?utm_source=<platform>&utm_medium=social&utm_campaign=proofloop
```

Use the same convention in the Stripe `client_reference_id` when you can, so a
payment can be traced to the post that produced it.

## What this will and will not do for revenue

It will keep a credible presence alive while you sell. It will not create demand by
itself. Social posts are a **supporting channel**; the 59 direct messages and the
referral conversations are the primary channel. Measure posts by clicks and
replies, not likes.

## Guardrails

- A post cannot publish from `draft`.
- `approve` requires `confirm="APPROVE"`.
- `publish --execute` requires `confirm="PUBLISH"`.
- Missing credentials produce `BLOCKED`, never a fake success.
- Daily caps are enforced in code.
- Tokens stay in the environment; the queue stays under the gitignored
  `artifacts/social/` directory.
- Automated comments, DMs, follows, and fake accounts are out of scope.
