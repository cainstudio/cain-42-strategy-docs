# Full CAIN-42 surface audit — 2026-11-15

This is the measured state of the CAIN-42 catalog after the 25-product sell path was completed. Every number was
produced on the gateway host on 2026-11-15. The signed evidence pack is public at:

- https://clawx.click/evidence/cain-product-service-audit-2026-11-15/
- https://cainstudio.online/evidence/cain-product-service-audit-2026-11-15/

## Result

| Surface | Measured | Ready | Evidence |
|---|---:|---:|---|
| Catalog services (105) | two full live passes + malformed-input probes | **105/105** | `services.json`, `services-run1.json`, `services-run2.json` |
| cain_sell products (24 focus + 75 Agentic-75) | full readiness check | **99/99** | `products.json` |
| PROOFLOOP (#1) | own order path | **1/1** | `proofloop.json` |
| Agentic-75 SKUs | engine + SHA-256 manifest | **75/75** | `agentic75.json` |
| KEYSTONE-family live surfaces | samples / latest / verify | **6/6** | `keystone-family.json` |

**126 payment links are active** (51 focus options + 75 Agentic-75 SKUs). One combined buyer surface lists everything:
**https://cainstudio.online/sellable** (99 products + PROOFLOOP + 105 services).

Catalog score: **98.5** on pass 1 and **98.7** on pass 2. Pass 1 distribution
`{"A+": 84, "A": 13, "A-": 5, "B": 3}`; pass 2 `{"A+": 86, "A": 13, "A-": 3, "B": 3}`. **Zero F or D services,
zero live failures, zero robustness crashes across both passes.**

## What was fixed to get there

1. **ActionProof**: the container listens on host port 8612, but `platform-gateway/services.json` pointed at 8611,
   so the catalog demo failed. Corrected to 8612.
2. **Intentional refusals**: agent-marketplace (a seller cannot rate their own listing) and blizzard-governance
   (a self-vote is refused) were scored as failed demos because they returned 403/409 on purpose. The demo runner
   now supports `expect` on a step: the expected refusal is recorded and the run stays `ok`; an unexpected refusal
   or a missing expected refusal still fails.
3. **Model-backed demos with no model answer**:
   - `cainloan` now falls back to a rule-based narrative, labeled `reasoning_source: deterministic`. The credit
     decision was already deterministic.
   - `talos-evolve` now falls back to an AST-based explanation, labeled `model_backend: deterministic`.
   - `stcn` now bounds the model budget (20 s) and falls back to a labeled rule-based hazard scan, instead of
     holding the request for 240 s and failing.
   These are real degraded modes, not fabricated model output, and the evidence pack names them.
4. **Gateway restart** mounted the `/sell/*` router, the corrected service targets and the NULLIUS registry
   (`/nullius`, 18 clean-room verifiers).
5. **NULLIUS registry** was missing from the running process because the router file was created after the previous
   gateway start; a restart mounted it.
6. **All 75 Agentic-75 SKUs were made individually sellable.** Each has its own catalog entry, price, intake, real
   engine run, signed engine record, offline verifier and Stripe payment link. Their product pages now link directly
   to `/buy.html#a75-NNN`. A combined `/sellable` page lists all 99 products and 105 services.

## How the audit is measured

**Services.** For each slug, the service's own homepage demo ran end to end through the real gateway. Points:
live scenario 40, malformed-request robustness 30, OpenAPI contract 10, latency 10, test files in repo 10. A check
that could not run is left out of the denominator, never counted as a pass. Two full passes are recorded.

**Products.** Every `cain_sell` product's real fulfilment ran on its shipped sample. The bundle had to verify against
the pinned issuer key; one byte changed in any deliverable file had to be rejected; unpaid and corrupted delivery
had to be refused; and a paid order had to produce the exact downloaded bytes.

**Agentic-75.** Every DELIVERABLE SKU's engine ran on its sample and its SHA-256 manifest verified.

**KEYSTONE family.** The live `/samples`, `/runs/latest` and `/verify/<id>` answers were recorded for surfguard,
swarm, openclaw, memguard, vibeguard and mcpgate; the NULLIUS registry reported 18 verifiers.

## Verify the evidence yourself

The bundle is Ed25519-signed with the KEYSTONE issuer key and includes a verifier that imports no CAIN code.

```bash
curl -O https://clawx.click/evidence/cain-product-service-audit-2026-11-15/evidence.zip
unzip evidence.zip -d audit && cd audit
python3 verify_keystone.py --pinned-fingerprint \
  SHA256:2232b4add9b35d4016e5be270df4ed56e0dc9b39a0530ac69891073253aae90d
```

A one-byte change to `services.json`, `report.md`, `findings.json` or any other named file makes the verifier print
`TAMPERED OR INVALID`. The pack was tested this way before publication.

## Honest limits

- **It is our own evidence.** It is not a third-party audit, a certification, a SOC 2 report, a penetration test of
  a customer system, or a legal opinion.
- A live demo pass proves the service answered. It does not prove the service is correct or secure.
- The malformed-input probes cover the specific probes listed in `services-run1/2.json`, not every possible input.
- `agentic75` verifies manifests, not that each SKU fits a particular customer.
- The 268 imported suite products are **not** re-verified by this pack; they came from another host snapshot. Only
  the 105 CAIN catalog services are covered.
- The signing key is self-generated. Pin the fingerprint above, or fetch the key from a source you trust; a key
  inside the zip proves nothing on its own.
- Prices remain asking prices, not validated market rates.

## Reproduce

```bash
# 1. two independent service passes
set -a; source .env; set +a
export CAIN_GRADE_GATEWAY=http://127.0.0.1:8088
python3 scripts/grade/grade_catalog.py   # save as /tmp/catalog_grades_run1.json
python3 scripts/grade/grade_catalog.py   # save as /tmp/catalog_grades_run2.json

# 2. build and publish the signed pack
python3 scripts/evidence/build_product_service_audit.py
python3 scripts/cain42_site/build_clawx_evidence_catalog.py
```
