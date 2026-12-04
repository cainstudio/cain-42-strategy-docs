# PROOFLOOP polyglot + witness coverage — measured 2026-11-09

Built: class-method witnesses, SSRF (CWE-918) detector + witness, JavaScript/TypeScript detector
(`keystone/vuln_js.py`), Node witness (`keystone/exploit_js.py`), TypeScript eraser (`keystone/ts_strip.py`),
wiring into the sweep, the GitHub App and the client audit. Data and scripts: `artifacts/falsework-realworld/js-eval-2026-11-09/` (gitignored).

| Measure | Result |
|---|---|
| Python BIG findings with traced input that the witness can run (110 public repos) | 5 → **35 of 35** (29 were class methods) |
| Python CONFIRMED | 2 → **3**; the new one is a real SSRF (public fine-tune service route → `requests.get` of a body URL; disclose privately, do not publish) |
| TypeScript eraser, held-out real `.ts` files that parse | **169/200 (84.5%)** |
| JS/TS on the 110-repo corpus (rules tuned on it) | 440 findings, 3 BIG, 0 CONFIRMED |
| JS/TS on 30 **fresh** TS MCP-server repos, before fixes | 529 findings, **10 BIG, 0 real (hand-labelled), 0 CONFIRMED** |
| same set after fixes for those causes (now tuned on it) | 484 findings, 1 BIG |

Reading: on untuned TypeScript the static BIG tier was 0/10 precise, and the witness confirmed none of the
false alarms -- the witness, not the detector, is what a client is sold. The next honest JS precision number
needs another fresh set.

## Afternoon pass (2026-11-09, second fresh set + agent jail finished)

**Fresh set #2**: 30 more untuned TS/JS server repos (Express, Next.js, NestJS, MCP), 5,966 files. BIG findings
were labelled by reading the source *before* the witness ran (`js-eval-2026-11-09/labels_fresh2.json`).

| Measure | Result |
|---|---|
| BIG before fixes | 9: **0 real**, 7 false, 2 by-design fetch tools |
| Witness CONFIRMED before fixes | 0 (6 of 9 could not run: tool handlers registered inside `registerXTools({server})`) |
| Causes fixed | zod/JSON-schema `number`/`boolean`/`enum` params (SDK rejects strings); DB/ORM rows; fixed-host URL templates; `resolveInside`/`safeJoin` guards; `request.nextUrl.searchParams` |
| Witness now | calls the registering function with inert stand-ins and captures the handler; refuses schema-typed non-string params even if forced |
| Same set after (now tuned on it) | 2 BIG, both CONFIRMED reachable -- both are the by-design fetch tools, now labelled `intended fetch tool` (REVIEW), not sold as bugs |
| Fresh set #1 / 110-repo corpus after | 1 / 2 BIG, 0 CONFIRMED (no new false confirmations) |

Reading: two untuned TS sets in a row, the static BIG tier found **0 real bugs in 19**, and the witness confirmed
**0 false alarms**. The JS/TS side's sale is the witness and the signed evidence, not the static hit count.

**Agent jail finished** (`cain/isolation/jail.py`): egress budgets (connections, bytes out/in; over-cap streams cut,
per-connection byte counts as CLOSE rows in the chained ledger), before/after workspace SHA-256 manifest and the
added/changed/deleted list in the signed receipt, sampled process log (50 ms; short processes can be missed).
Offline verifier checks the new rows (`BYTES`). 13 tests.

**Wired into stream #2**: `python3 -m cain_audit.cli mcp - --client X --jail-run 'node build/index.js' --jail-allow api.vendor.com`
starts the client's MCP server inside the jail, does `initialize` + `tools/list`, scans the tools it actually
listed, and adds a measured "Live boundary run" section (egress attempts, denials, bytes, files written, processes)
with the signed jail receipt in `evidence.zip`. Covers startup and listing, not every tool call.
