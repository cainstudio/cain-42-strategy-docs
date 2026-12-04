# CAIN-42 Social Agent Roster

**Built:** 2026-11-15
**Purpose:** give the social accounts a governed agent team that works 24/7
without turning the accounts into a spam farm.

## The agents

| Agent | Authority | Job |
|---|---|---|
| `social_researcher` | READ_ONLY | Collect the real scan numbers and top finding classes a post may cite |
| `social_writer` | DRAFT_ONLY | Compose one platform-specific post from a named theme |
| `social_reviewer` | VERIFY_ONLY | Check length, CTA link, forbidden or unsupported claims |
| `social_scheduler` | HUMAN_APPROVED | Move approved posts to scheduled after a person confirms |
| `social_publisher` | HUMAN_APPROVED | Publish only approved + scheduled posts through official APIs |
| `social_analyst` | READ_ONLY | Report queue and channel status; no scraping |
| `reply_drafter` | DRAFT_ONLY | Draft a reply to an inbound comment; a person sends |
| `lead_router` | HUMAN_APPROVED | Add an inbound contact to the sales pipeline |
| `repo_scout` | READ_ONLY | Find public AI-agent repos worth a scan |
| `repo_scanner` | READ_ONLY | Clone a capped public repo in a throwaway dir and run FALSEWORK |
| `draft_reviewer` | DRAFT_ONLY | Grade outreach drafts before a person approves |
| `outreach_packager` | DRAFT_ONLY | Write `.eml` files and Gmail compose links; sends nothing |
| `audit_runner` | HUMAN_APPROVED | Run a bounded audit and produce a signed bundle |
| `evidence_verifier` | VERIFY_ONLY | Verify a bundle without importing CAIN code |
| `revenue_analyst` | DRAFT_ONLY | Compute the path to a target and name the binding constraint |

## What no agent may do

`cain_social/policy.py` allows `post` and raises `ActionNotAllowed` for:

`like`, `react`, `comment`, `reply_automatically`, `share_automatically`,
`follow`, `unfollow`, `dm`, `direct_message`, `connect_request_automatically`,
`join_group`, `create_account`, `scrape`.

This is not a missing feature. Mass engagement is platform manipulation, it is
detected, and it gets accounts banned. A banned account destroys the distribution
the agents are supposed to build.

## Commands

```bash
python3 -m cain_agents.cli list
python3 -m cain_agents.cli show social_writer

# Research, write and review without posting
python3 -m cain_agents.cli run social_researcher
python3 -m cain_agents.cli run social_writer --theme scan-stats --platform x
python3 -m cain_agents.cli run social_reviewer --text "..." --platform x

# Publish only what a person approved
python3 -m cain_social.cli calendar --days 30 --write --add
python3 -m cain_social.cli approve --all --confirm APPROVE
python3 -m cain_social.cli schedule --all
python3 -m cain_agents.cli run social_publisher --execute --confirm PUBLISH

# Draft a reply; the person sends it
python3 -m cain_agents.cli run reply_drafter --text "how much?" --platform x

# Route an inbound lead
python3 -m cain_agents.cli run lead_router --company "Acme" --signal "asked about a fix" \
  --source linkedin --url https://example.com --contact buyer@example.com --confirmed
```

## Hugging Face

Hugging Face is the one channel currently authorized end to end. One post is
published; the rest are scheduled through Dec 12, roughly every two days. The
cron (`deploy/cain-army/social-publish.sh`, every 15 minutes) publishes on time.

X, Facebook and LinkedIn have publisher adapters but no API tokens on this
machine. Add the tokens (never passwords) and the same scheduler will use them.

## Scale

Scale is workers on a real mission, not identities with no job. The roster can
be run repeatedly; the workforce fabric can spawn many workers for `repo_scout`,
`repo_scanner`, or `outreach_packager` when there is a real queue to process.
Adding a hundred "agents" that only like and comment is not scale; it is risk.
