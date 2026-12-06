# Security boundary and HOLD register

This is a documentation-only seed. The first implementation is a pure offline fixture replay, not a sandbox or a live agent.

| Capability | Disposition |
|---|---|
| Local synthetic fixture replay | Proposed for separate implementation approval |
| Live tools, shell and Kali execution | HOLD |
| Network and remote MCP/provider connections | HOLD |
| GitHub mutations and external publishing | HOLD |
| Persistent agent memory and autonomous scheduling | HOLD |
| Concurrent/swarm delegation | HOLD |
| Plugin installation, deployment and promotion | HOLD |

| Threat | Required response |
|---|---|
| Prompt injection in loop text or observations | No instruction execution; strict typed input |
| Unknown schema, duplicate keys, bool-as-int, oversized input | Reject before replay |
| Fabricated approval or self-issued authority | No approval grant interface; reject authority escalation |
| Reordered, substituted or edited fixtures/receipts | Bind exact input bytes and independently recompute |
| Endless retries or stale terminal state | Finite budget; terminal state absorbing |
| Failed checks hidden as green status | Explicit failure/blocked exit status |
| External side effects | No dispatch API or runtime provider imports; verify source and negative tests |

No real credentials, targets, personal data or private repository content in fixtures. Do not install upstream code, execute hooks or run unreviewed workflows. Report suspected issues privately to the project owner once assigned; no disclosure address invented. No runtime or containment claim without evidence.
