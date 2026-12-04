# CAIN agent jail (2026-11-09)

`cain/isolation/jail.py` extends the isolation substrate (`cain/isolation/`). It is not a new moat. It closes the
gap "anything that bypasses the boundary is ungoverned" **for every process started inside the jail**.

```
python3 -m cain.isolation.jail --allow api.anthropic.com --allow github.com --workspace ./work \
    --ledger egress.jsonl --receipt receipt.json --anchor -- <agent command>
python3 verify_cain_jail.py receipt.json egress.jsonl --pubkey <hex>     # offline, no CAIN code
```

| Property | How |
|---|---|
| No network except through CAIN | own network namespace, loopback only; the one exit is the egress governor on a Unix socket, exposed in the jail as HTTP(S)_PROXY. Raw sockets get "Network is unreachable". |
| Deterministic egress decisions | host allow-list (exact or `.suffix`) + port allow-list; a name that resolves to loopback/private/link-local/metadata space is denied (SSRF guard); the governor connects to the address it checked (no DNS rebinding between check and connect); any error is DENY. |
| Evidence | every decision in a SHA-256 chained JSONL ledger; Ed25519-signed run receipt (command, policy digest, counts, exit code, ledger head); `--anchor` co-signs the receipt hash on cain-mr-02 (PBFT). A failed anchor is written on the receipt as NOT_ANCHORED. |
| Confinement | /usr read-only, workspace read-write, private /tmp, no home, environment cleared, CPU and memory capped. |
| Adoption | one command, no capability tokens or policy files; the allow-list is the policy. |

Measured on this host, 2026-11-09: allow-listed `api.github.com` returned 200; `example.org` and
`169.254.169.254` got 403; a raw socket to 1.1.1.1:443 got "Network is unreachable"; /root, /etc/shadow and
/app/data were invisible; the receipt was anchored on cain-mr-02 (sequence 1736005).
Tests: `tests/test_cain_agent_jail.py`.

**Limits:** it governs processes inside the jail, not the rest of the host. TLS payloads are not inspected:
CONNECT is decided by host:port. exec() calls inside the jail are not logged one by one. MCP tool calls are
governed by MCPGate, not by the jail. It is a governed execution boundary for agents, not an OS hypervisor.
