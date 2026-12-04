# CAIN-42 social calendar

Approve a batch, schedule it, then publish. Nothing posts automatically.

## Week 1

### Day 1 · x · scan-stats

*2026-11-15T15:42:38+00:00*

We scanned 4,649 public AI-agent repos. 426 had a strong finding: secrets compared with ==, errors that grant access, checks that cannot fail. Any AI can fix. We prove it. https://cainstudio.online/falsework.html?utm_source=x&utm_medium=social&utm_campaign=proofloop

---

### Day 2 · linkedin · guard-cannot-fail

*2026-11-16T15:42:38+00:00*

The most common bug we find in AI-agent code is not a crash.

It is a check that can never fail: a `verify_*` or `is_safe` that returns True whatever it is given. The tests pass. The demo works. The guard does nothing.

We find it with rules, not an LLM, and prove each fix with a test the model did not write: the test fails on the old code and passes on the new one, in a sandbox. The record is signed and can be checked offline.

$500 for one module, 48 hours, full refund if we cannot prove it: https://cainstudio.online/falsework.html?utm_source=linkedin&utm_medium=social&utm_campaign=proofloop

---

### Day 3 · facebook · proof-not-trust

*2026-11-17T15:42:38+00:00*

"Trust me" is not evidence.

https://cainstudio.online/falsework.html?utm_source=facebook&utm_medium=social&utm_campaign=proofloop

---

### Day 4 · hf · mcp-surface

*2026-11-18T15:42:38+00:00*

An MCP tool description is executable surface.

A poisoned description can redirect an agent before a single line of your code runs. The model reads it as instructions; your tests do not cover it.

We review the tool surface an agent can reach: descriptions, schemas, permissions, dangerous parameters, and the smallest patch that narrows it. You get a signed report and a standalone verifier.

See what we look for: https://cainstudio.online/falsework.html?utm_source=hf&utm_medium=social&utm_campaign=proofloop

---

### Day 5 · x · free-scan

*2026-11-19T15:42:38+00:00*

Point me at one public repo. I'll run FALSEWORK and send you what it finds, free. If it's a false alarm, tell me why and I'll improve the rule. No call required. https://cainstudio.online/falsework.html?utm_source=x&utm_medium=social&utm_campaign=proofloop

---

### Day 6 · linkedin · no-overclaim

*2026-11-20T15:42:38+00:00*

We do not have SOC 2. We do not have a third-party audit. We do not claim our records are admissible in court.

What we do have is narrower and checkable: a fix proved by a test that fails on the old code and passes on the new one, a signed hash-chained record, and a verifier that imports no CAIN code.

If your process needs a certification we do not have, we will tell you plainly. Then you can decide whether the proof is enough.

https://cainstudio.online/falsework.html?utm_source=linkedin&utm_medium=social&utm_campaign=proofloop

---

### Day 7 · facebook · tests-pass

*2026-11-21T15:42:38+00:00*

Your agent passed its tests.

That means the tests ran. It does not mean the guard did anything. A `verify_*` that returns True on every path is still a check that cannot fail, and no amount of green CI will show it.

We look for the shape of that bug with rules, then prove the fix with an independent test. That is the whole product.

https://cainstudio.online/falsework.html?utm_source=facebook&utm_medium=social&utm_campaign=proofloop

---

## Week 2

### Day 8 · hf · pilot

*2026-11-22T15:42:38+00:00*

We are taking three $500 pilots this month.

Scope: one module, one finding, 48 hours from an agreed test.
You get: the patch, an independent test that fails before and passes after, and a signed evidence bundle your engineer can verify offline.
If we cannot prove the fix, you pay nothing.

If you have a public repo and a guard you are not sure about, send the link: https://cainstudio.online/falsework.html?utm_source=hf&utm_medium=social&utm_campaign=proofloop

---

### Day 9 · x · why

*2026-11-23T15:42:38+00:00*

I built the scanner because I kept seeing AI-written code with green tests and a guard that returns True no matter what. The fix isn't another model. It's proof. https://cainstudio.online/falsework.html?utm_source=x&utm_medium=social&utm_campaign=proofloop

---

### Day 10 · linkedin · one-finding

*2026-11-24T15:42:38+00:00*

One finding. One module. One test that fails before and passes after.

That is the smallest useful unit of trust we can sell. It is deliberately small: a bounded scope, a fixed price, a fixed window, and a result a stranger can verify.

$500, 48 hours, refund if we cannot prove it. If you want the larger review, it is $2,500 for the repository and the same evidence standard.

https://cainstudio.online/falsework.html?utm_source=linkedin&utm_medium=social&utm_campaign=proofloop

---

### Day 11 · facebook · scan-stats

*2026-11-25T15:42:38+00:00*

We ran a rule-based scanner over 4,649 public AI-agent repositories.

https://cainstudio.online/falsework.html?utm_source=facebook&utm_medium=social&utm_campaign=proofloop

---

### Day 12 · hf · guard-cannot-fail

*2026-11-26T15:42:38+00:00*

The most common bug we find in AI-agent code is not a crash.

It is a check that can never fail: a `verify_*` or `is_safe` that returns True whatever it is given. The tests pass. The demo works. The guard does nothing.

We find it with rules, not an LLM, and prove each fix with a test the model did not write: the test fails on the old code and passes on the new one, in a sandbox. The record is signed and can be checked offline.

$500 for one module, 48 hours, full refund if we cannot prove it: https://cainstudio.online/falsework.html?utm_source=hf&utm_medium=social&utm_campaign=proofloop

---

### Day 13 · x · proof-not-trust

*2026-11-27T15:42:38+00:00*

"Trust me" is not evidence. A PROOFLOOP fix ships with a test that fails before and passes after, plus a signed record you verify offline. $500, one module, 48h. https://cainstudio.online/falsework.html?utm_source=x&utm_medium=social&utm_campaign=proofloop

---

### Day 14 · linkedin · mcp-surface

*2026-11-28T15:42:38+00:00*

An MCP tool description is executable surface.

A poisoned description can redirect an agent before a single line of your code runs. The model reads it as instructions; your tests do not cover it.

We review the tool surface an agent can reach: descriptions, schemas, permissions, dangerous parameters, and the smallest patch that narrows it. You get a signed report and a standalone verifier.

See what we look for: https://cainstudio.online/falsework.html?utm_source=linkedin&utm_medium=social&utm_campaign=proofloop

---

## Week 3

### Day 15 · facebook · free-scan

*2026-11-29T15:42:38+00:00*

Point me at one public repo.

I will run FALSEWORK, our rule-based scanner, and send you what it finds, free. It looks for results that were never computed, checks that cannot fail, errors counted as success, and swallowed guard failures.

If it is a false alarm, tell me why. That makes the rule better, and I will say so publicly.

No call required: https://cainstudio.online/falsework.html?utm_source=facebook&utm_medium=social&utm_campaign=proofloop

---

### Day 16 · hf · no-overclaim

*2026-11-30T15:42:38+00:00*

We do not have SOC 2. We do not have a third-party audit. We do not claim our records are admissible in court.

What we do have is narrower and checkable: a fix proved by a test that fails on the old code and passes on the new one, a signed hash-chained record, and a verifier that imports no CAIN code.

If your process needs a certification we do not have, we will tell you plainly. Then you can decide whether the proof is enough.

https://cainstudio.online/falsework.html?utm_source=hf&utm_medium=social&utm_campaign=proofloop

---

### Day 17 · x · tests-pass

*2026-12-01T15:42:38+00:00*

Your agent passed its tests. That means the tests ran, not that the guard did anything. A check that returns True on every path cannot fail. We find it and prove the fix. https://cainstudio.online/falsework.html?utm_source=x&utm_medium=social&utm_campaign=proofloop

---

### Day 18 · linkedin · pilot

*2026-12-02T15:42:38+00:00*

We are taking three $500 pilots this month.

Scope: one module, one finding, 48 hours from an agreed test.
You get: the patch, an independent test that fails before and passes after, and a signed evidence bundle your engineer can verify offline.
If we cannot prove the fix, you pay nothing.

If you have a public repo and a guard you are not sure about, send the link: https://cainstudio.online/falsework.html?utm_source=linkedin&utm_medium=social&utm_campaign=proofloop

---

### Day 19 · facebook · why

*2026-12-03T15:42:38+00:00*

I built the scanner because I kept seeing the same thing.

AI-written code with green tests, a confident README, and a guard that returns True no matter what it is given. The tests never exercise the path that matters.

The fix is not another model. It is a test the model did not write, run against the old code and the new code, with a record you can check offline.

That is what we sell.

https://cainstudio.online/falsework.html?utm_source=facebook&utm_medium=social&utm_campaign=proofloop

---

### Day 20 · hf · one-finding

*2026-12-04T15:42:38+00:00*

One finding. One module. One test that fails before and passes after.

That is the smallest useful unit of trust we can sell. It is deliberately small: a bounded scope, a fixed price, a fixed window, and a result a stranger can verify.

$500, 48 hours, refund if we cannot prove it. If you want the larger review, it is $2,500 for the repository and the same evidence standard.

https://cainstudio.online/falsework.html?utm_source=hf&utm_medium=social&utm_campaign=proofloop

---

### Day 21 · x · scan-stats

*2026-12-05T15:42:38+00:00*

We scanned 4,649 public AI-agent repos. 426 had a strong finding: secrets compared with ==, errors that grant access, checks that cannot fail. Any AI can fix. We prove it. https://cainstudio.online/falsework.html?utm_source=x&utm_medium=social&utm_campaign=proofloop

---

## Week 4

### Day 22 · linkedin · guard-cannot-fail

*2026-12-06T15:42:38+00:00*

The most common bug we find in AI-agent code is not a crash.

It is a check that can never fail: a `verify_*` or `is_safe` that returns True whatever it is given. The tests pass. The demo works. The guard does nothing.

We find it with rules, not an LLM, and prove each fix with a test the model did not write: the test fails on the old code and passes on the new one, in a sandbox. The record is signed and can be checked offline.

$500 for one module, 48 hours, full refund if we cannot prove it: https://cainstudio.online/falsework.html?utm_source=linkedin&utm_medium=social&utm_campaign=proofloop

---

### Day 23 · facebook · proof-not-trust

*2026-12-07T15:42:38+00:00*

"Trust me" is not evidence.

https://cainstudio.online/falsework.html?utm_source=facebook&utm_medium=social&utm_campaign=proofloop

---

### Day 24 · hf · mcp-surface

*2026-12-08T15:42:38+00:00*

An MCP tool description is executable surface.

A poisoned description can redirect an agent before a single line of your code runs. The model reads it as instructions; your tests do not cover it.

We review the tool surface an agent can reach: descriptions, schemas, permissions, dangerous parameters, and the smallest patch that narrows it. You get a signed report and a standalone verifier.

See what we look for: https://cainstudio.online/falsework.html?utm_source=hf&utm_medium=social&utm_campaign=proofloop

---

### Day 25 · x · free-scan

*2026-12-09T15:42:38+00:00*

Point me at one public repo. I'll run FALSEWORK and send you what it finds, free. If it's a false alarm, tell me why and I'll improve the rule. No call required. https://cainstudio.online/falsework.html?utm_source=x&utm_medium=social&utm_campaign=proofloop

---

### Day 26 · linkedin · no-overclaim

*2026-12-10T15:42:38+00:00*

We do not have SOC 2. We do not have a third-party audit. We do not claim our records are admissible in court.

What we do have is narrower and checkable: a fix proved by a test that fails on the old code and passes on the new one, a signed hash-chained record, and a verifier that imports no CAIN code.

If your process needs a certification we do not have, we will tell you plainly. Then you can decide whether the proof is enough.

https://cainstudio.online/falsework.html?utm_source=linkedin&utm_medium=social&utm_campaign=proofloop

---

### Day 27 · facebook · tests-pass

*2026-12-11T15:42:38+00:00*

Your agent passed its tests.

That means the tests ran. It does not mean the guard did anything. A `verify_*` that returns True on every path is still a check that cannot fail, and no amount of green CI will show it.

We look for the shape of that bug with rules, then prove the fix with an independent test. That is the whole product.

https://cainstudio.online/falsework.html?utm_source=facebook&utm_medium=social&utm_campaign=proofloop

---

### Day 28 · hf · pilot

*2026-12-12T15:42:38+00:00*

We are taking three $500 pilots this month.

Scope: one module, one finding, 48 hours from an agreed test.
You get: the patch, an independent test that fails before and passes after, and a signed evidence bundle your engineer can verify offline.
If we cannot prove the fix, you pay nothing.

If you have a public repo and a guard you are not sure about, send the link: https://cainstudio.online/falsework.html?utm_source=hf&utm_medium=social&utm_campaign=proofloop

---

## Week 5

### Day 29 · x · why

*2026-12-13T15:42:38+00:00*

I built the scanner because I kept seeing AI-written code with green tests and a guard that returns True no matter what. The fix isn't another model. It's proof. https://cainstudio.online/falsework.html?utm_source=x&utm_medium=social&utm_campaign=proofloop

---

### Day 30 · linkedin · one-finding

*2026-12-14T15:42:38+00:00*

One finding. One module. One test that fails before and passes after.

That is the smallest useful unit of trust we can sell. It is deliberately small: a bounded scope, a fixed price, a fixed window, and a result a stranger can verify.

$500, 48 hours, refund if we cannot prove it. If you want the larger review, it is $2,500 for the repository and the same evidence standard.

https://cainstudio.online/falsework.html?utm_source=linkedin&utm_medium=social&utm_campaign=proofloop

---
