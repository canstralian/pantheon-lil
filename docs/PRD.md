# Product requirements — PANTHEON-LIL-001

**Status:** Draft for human review. **Release target:** offline v0.1.0. **Owner:** to be assigned. **Date:** 2026-12-06.

## Problem and outcome

When an agent repeats a review/fix/check cycle, its output may claim progress without independent evidence, retry indefinitely, or broaden scope. An engineer needs a repeatable way to define, inspect and stop a loop. LIL should turn a versioned loop definition and synthetic observations into an explainable terminal decision and evidence receipt. It must not introduce another live orchestration stack.

## Users and jobs

| User | Job | Success |
|---|---|---|
| Engineering operator | Define one bounded review loop | Can see scope, budget, acceptance and stop rules before replay |
| Agent engineer | Compare candidate loop definitions | Same inputs yield the same decision and receipt |
| Governance reviewer | Inspect why the loop stopped | Can independently recompute the decision and identify missing evidence |

## Product experience

Inspect definition → validate inputs → replay fixture observations → inspect per-pass decisions → review final receipt. Invalid input produces a clear rejection; incomplete evidence produces BLOCKED; already satisfied baseline produces NO_ACTION. The operator sees the reason and next permissible action. First interface is a local, non-interactive CLI proposed for the implementation phase; no web dashboard, hosted catalog or account connection.

## Requirements

| ID | Priority | Requirement |
|---|---|---|
| FR-01 | Must | Strict, versioned LoopSpec; reject unknown fields, duplicate JSON keys, invalid values and unsupported versions |
| FR-02 | Must | Bind SHA-256 digests of the exact original LoopSpec and fixture bytes to every admitted replay receipt (canonical receipt encoding is separate; see D-03) |
| FR-03 | Must | Require explicit finite iteration budget and single ordered fixture stream |
| FR-04 | Must | Evaluate acceptance from structured synthetic observations, not model statements |
| FR-05 | Must | Deterministically stop on success, no action, blocked, no progress, budget exhaustion or approval required |
| FR-06 | Must | Reject or block requests beyond offline fixture scope; never dispatch external actions |
| FR-07 | Must | Produce structured, reproducible receipt with state transitions, evidence references and stop reason |
| FR-08 | Must | Verify receipt by independent recomputation from original inputs; do not trust receipt claims alone |
| FR-09 | Must | Treat errors/missing data as non-success; terminal states cannot transition |
| FR-10 | Should | Provide concise human-readable summary alongside machine-readable output |
| FR-11 | Later | Integrate trusted Pantheon controller through a separately approved contract |

## Non-functional requirements

- Determinism: byte-identical receipt for identical input bytes and pinned implementation version; no wall clock, randomness or model output in decision logic.
- Security: no subprocess, shell, socket, remote provider, dynamic plugin load or real repository access in the first runtime slice. Fixture identifiers are logical IDs, not arbitrary paths. No secrets in fixtures or receipts.
- Reliability: bounded input bytes and record count; deterministic integer arithmetic; no unbounded iteration; missing evidence blocks.
- Maintainability: small pure functions; standard-library-first; independent verifier does not call the controller reducer; no dependency installation during replay.
- Accessibility: CLI statuses use text, not colour alone; errors include a stable code and actionable reason.

## Success measures (proposed, not observed)

All mandatory acceptance scenarios pass; identical replay produces identical receipt bytes; 100% of negative fixture cases remain non-success; independent recomputation rejects tampered receipts; zero live tool invocations by design and verified source/test evidence. No efficiency or benchmark claim until measured on pinned fixtures. Track per-pass verified finding count and stop reason, not token usage as a substitute for correctness.

## Exclusions

Live GitHub or Kali actions, agent/model invocation, autonomous schedules, hosted catalog, database, cross-session persistence, network adapters, multi-agent concurrency, plugin installation, actual human approval handling, production deployment. No implicit promotion when offline tests pass.

## Decisions and trade-offs

Prefer a standalone Python reference slice with narrow contracts over importing Loopy or Autoprompt runtimes. Downside: maintain our own contracts and fixtures; benefit: fewer dependencies and enforceable boundaries. Revisit integration only when authoritative Pantheon contracts, controller identity, approval binding and independent verification are available.

## Open decisions

D-01 target repository or monorepo location; D-02 licence; D-03 final canonical serialisation contract; D-04 production verifier/approval ownership; D-05 Spec Kit version and agent integration; D-06 independent reviewer. D-01 through D-03 and D-05 must be resolved before corresponding implementation work; D-04 blocks live promotion. No inferred approval. Current status is recorded only in the [decision log](DECISIONS.md): D-01 (DEC-005), D-02 (DEC-004), D-05 (DEC-006) and D-06 (DEC-002, with recorded deviation) resolved; D-03 and D-04 open.
