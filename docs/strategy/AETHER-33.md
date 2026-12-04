# AETHER-33 — Governed Agent Memory (canonical product doc)

**Status:** built 2026-10-31. Product-level, over the existing governed-memory stack.
**Not** a new architecture moat. **Not** an SAE Level 5 claim. **No** third-party audit.
**Preview:** free, no key, no card, until **2027-01-01T00:00:00Z**.

---

## 1. What it is

AETHER-33 is **memory as a service for autonomous agents** where every remembered fact is:

- screened for instructions at write time and quarantined if it looks like one;
- attributed to a stated source, or explicitly labelled unattributed and unverified;
- chained into a per-tenant SHA-256 audit log with truncation detection;
- deletable by tombstone that erases the content but keeps the proof;
- flagged when it lexically contradicts an existing memory, without any conflict being
  silently resolved;
- returned at recall as **data**, annotated `grants_authority: false`,
  `authority_effect: "none"`, `executable: false`.

Thirty-three machine-checkable invariants run against the real engine at
`GET /aether33/api/invariants`.

## 2. Name history (important)

The owner asked for “Aether-33.” **No file, branch, commit or history entry named
Aether or Aether-33 existed in this repository** before 2026-10-31 — verified with
`grep -ril aether`, `git log --all --grep=aether` and
`git log --all --diff-filter=A --name-only | grep -i aether`. The only prior hits were an
audit artifact listing a hypothetical service id `aether-series`, and an `AETHER` token
inside two classification JSONs.

So Aether-33 was **built**, not renamed or recovered. That distinction is recorded here so
a later reader does not mistake a new product for an old one.

Two related claims the owner asked to publish were **not** publishable and were dropped
by owner decision on 2026-10-31:

| Requested claim | Why it was not published |
|---|---|
| “How fast the worms travel over the bridge” | No worm, bridge or travel-time metric exists in the codebase. The only “wormhole” in the repo was a graph-shortcut term in the Sparselogic README, describing code that was never written. |
| “Sparselogic is non-von-Neumann architecture” | Sparselogic is a Verilog→FPGA synthesis service. FPGA gateware is reconfigurable hardware; “non-von-Neumann” is a category claim the code does not support. |

Additionally, `yosys`/`nextpnr-*` are **not installed** on the build host, so no bitstream
could be measured. The Sparselogic README was corrected to describe its actual source
(`main.py` + `synthesis.py`) instead of the pipeline it had claimed.

## 3. Position in the CAIN architecture

```
Moat 1  TRUST STATE            ← AETHER-33 never sets trust; it stores evidence a
Moat 4  PROVENANCE             ← the chain makes memory writes re-checkable
Moat 7  CONTROL LOOP           ← contradiction flags and quarantine feed review
        GOVERNED MEMORY        ← the layer this product exposes as a service
```

It composes already-tested components rather than duplicating them:

| Reused component | What AETHER-33 takes from it |
|---|---|
| `cain/cain_injection_detector.py` | the canonical Unicode-normalising injection detector |
| `cain-microservices/memorymesh/` | per-tenant store semantics, BM25 pattern, tombstoned delete |
| `memory-integrity/` | the contradiction-scoring idea (inline, cheaper version here) |
| `cain/memory.py` | governed-memory and vector-sanitisation scope (Channel 11) |
| `cain/argus/memory_firewall.py`, `cain/frontier/memory_authority.py` | the rule that memory never creates authority |

**Doctrine check:** extenting an existing moat’s functionality is allowed; inventing a
moat is not. AETHER-33 adds no moat entry and renames none.

## 4. Surfaces

| Surface | Path | Metered? |
|---|---|---|
| Product page | `/aether33` | no |
| Documentation (16 pages) | `/aether33/docs`, `/aether33/docs/{slug}` | no |
| Free public API | `/aether33/api/*` | **no** — per-visitor quota only |
| Measured report | `/aether33/stress.json` | no |
| Deployable service (self-host) | `cain-microservices/aether33` (`aether33.main:app`, port 8133) | n/a |
| Hugging Face Space | `#/aether33` tab on `vicentenoriega/CAIN-42` | no |
| Homepage | `platform-gateway/frontend/index.html` → `#aether33` | no |

AETHER-33 is deliberately **not** in the metered 105-service catalog (`services.json`): adding
it would change the published "105 hosted services" claim and its tests. The free preview is
served by the gateway router rather than the metered proxy precisely so that
"free until 2027-01-01" is a property of the code path, not a banner.

## 5. The 33 invariants

Run them: `GET /aether33/api/invariants` or
`PYTHONPATH=cain-microservices:. python3 -c "from aether33 import *; ..."`.
The list is defined once in `cain-microservices/aether33/invariants.py`. Highlights:

- tenant isolation on read and on search;
- no memory ever carries authority;
- injection quarantined on write, withheld by default, visible only when asked;
- release requires a named human and is audited;
- content hash stable; tombstones survive and erase content;
- deleted and expired memories are not searchable;
- chain detects an edited entry and a removed tail (against a pinned head);
- write log is append-only in prefix;
- provenance labels are honest (`declared` vs `unattributed`);
- contradiction is flagged, unresolved, and never deletes the prior memory;
- recall is deterministic and reports BM25;
- tag filters are conjunctive; blank input is refused, not coerced;
- duplicate text gets distinct identities;
- timestamps do not go backwards; audit covers every memory; spaces index is consistent.

A check that raises is recorded as **failed**. An exception is not a pass.

## 6. Measured numbers (2026-10-31, this host)

From `artifacts/aether33/stress_report.json`, generated by
`python3 -m aether33.stress --documents 2000 --tenants 4 --queries 500`:

| Metric | Value |
|---|---|
| documents / tenants / queries | 2,000 / 4 / 500 |
| write latency p50 / p95 / p99 | 6.13 / 9.64 / 10.80 ms |
| recall latency p50 / p95 / p99 | 6.94 / 8.41 / 9.30 ms |
| forward write throughput (write phase only) | ~167 writes/s over 11.97 s |
| cross-tenant isolation probes | 50 checks, **0 failures** |
| invariants | **33/33** |
| concurrency: 8 threads, 800 writes | **0 errors**, **8/8 chains intact**, 0 isolation failures |
| concurrent write latency p50 / p99 | 58.11 / 208.34 ms |
| total wall time | 27.7 s |
| database size | 2,215,936 bytes |

Generated at `2026-10-31T23:04:37Z`. Latency varies run to run on a shared host (other
agents were building in parallel); the committed report is the record, and the `/aether33`
pages render that report rather than a typed-in copy.

**Concurrency is the honest weak spot, and it is expected.** SQLite is single-writer, so
eight simultaneous tenants serialize on the write lock: p50 rises from ~6 ms to ~58 ms and
p99 to ~208 ms. What the run does prove is that contention produces **zero errors, zero
isolation leaks and eight intact hash chains**. If you need parallel write throughput at
scale, this is not the store for it — say so, and put a real concurrent database behind the
same API instead of pretending the single-file design scales.

**Scope:** single process, one SQLite file in WAL mode, no network, no model, on the build
host. This is **not** a production capacity benchmark and must not be quoted as one.
Re-run it on your own hardware before relying on the numbers.

## 7. Honest limits

- Retrieval is lexical BM25. No embeddings, no paraphrase recall, no reranking.
- Injection screening is pattern-based; it misses paraphrases and semantic injections.
- Contradiction detection is lexical TF cosine + negation polarity; it misses conflicts
  with no shared vocabulary and can flag nuanced updates. It never resolves anything.
- Quarantine controls *visibility*, not *persistence* — quarantined text is stored.
- Isolation is logical (one SQLite file, per-owner rows), not encryption at rest and not
  database-per-tenant.
- No replication, sharding or failover. One file per instance.
- No third-party security audit, no SOC 2, no certification of any kind.
- The preview is rate-limited and the hosted instance may be reset; keep your own copy.

## 8. Free-tier mechanics (code, not copy)

`free_window()` in `platform-gateway/routers/aether33_pages.py` compares the server clock
to `FREE_UNTIL = 2027-01-01T00:00:00Z` on **every request**. Before the cutoff, no key,
no card, no charge. After it, the preview returns HTTP **402** and points at pricing; no
data is deleted. Per-visitor quotas (writes/day, recalls/day, demos/hour) are enforced in
SQLite and return **429** with the reset time; quota store errors fail closed with 503.

## 9. Tests

```
python3 -m pytest tests/test_aether33.py -q          # 19 passed
python3 -m aether33.stress                           # writes artifacts/aether33/stress_report.json
pytest cain-microservices/aether33/tests/            # engine-level suite
```

## 10. Change log

- **2026-10-31** — built engine, store, BM25, 33 invariants, stress harness, FastAPI
  service, gateway router (product page + 16 docs pages + free preview API), homepage
  section, Hugging Face tab, this document. Corrected the Sparselogic README.
