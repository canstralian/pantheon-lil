# WU-002 · Deterministic offline replay

G1 draft for human review under v1.1.0 and DEC-007. No authority granted. Source excerpts below retain their original priority and proposal status.

## User story 1 — replay a known loop (P1)
As an engineer, I want to replay a pinned loop and synthetic finding counts so I can see why it terminates without touching a real repository.
- Given baseline 3 and verified observations 1 then 0, when the budget permits two passes, then SUCCESS with two passes and NOT_GRANTED authority.
- Given baseline zero, then NO_ACTION without consuming observations.

## User story 2 — stop safely (P1)
As a governance reviewer, I want invalid, stagnant, blocked or exhausted work to stop without pretending it succeeded.
- Unknown fields, invalid types and authority claims reject before replay.
- Missing observation blocks; non-improvement stops; exhausted budget stops; approval-required observation does not grant permission.

## User story 3 — verify a receipt (P1)
As an independent reviewer, I want to recompute an expected receipt from pinned input bytes and compare it to the supplied receipt.
- Identical inputs yield identical bytes; changed receipt or substituted inputs reject.
- Verifier must not simply call the reducer or trust caller-provided receipt fields.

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

## Security boundaries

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

## Replay contract

Normative candidate for Spec Kit refinement; no runtime implemented. All JSON objects reject extra fields and duplicate keys; integers exclude booleans. UTF-8 only. Principle II requires a size check before parsing each input (maximum 64 KiB) and an integer max_iterations of 1–100. Decisions must ignore the wall clock, randomness, environment, network and model output. The proposed finding count range is 0–1,000,000.

## LoopSpec

Required fields: `schema` = `pantheon.loop.v1`; `id` = nonempty ASCII slug (1–80 chars); `profile` = `offline-fixture`; `objective` = `zero-open-findings`; `max_iterations` = bounded integer; `execution_authority` = `NOT_GRANTED`. No other objective/profile or authority value admitted. No path, command, URL, model or tool fields. LoopSpec is declarative input, not execution evidence: `live_actions` is receipt-only, and a LoopSpec containing it (even with value zero) is rejected (A09.3).

## Fixture

Required `schema` = `pantheon.fixture.v1`, `loop_id` matching spec, `baseline` = nonnegative integer, `observations` = ordered array of 0–100 items, each with `status` and `open_findings`. Status is `VERIFIED`, `BLOCKED` or `APPROVAL_REQUIRED`. For VERIFIED require bounded integer count; otherwise require null. The status is synthetic fixture data, not a real approval or proof of independent verification. Reject malformed fixture before replay. Maximum input bytes enforced before parsing.

## Decision precedence

1. Reject invalid spec or malformed fixture; no replay receipt required, return stable rejection reason.
2. Baseline zero → NO_ACTION (0 passes).
3. If no next observation and budget remains → BLOCKED / MISSING_OBSERVATION.
4. Consume exactly one observation per pass. BLOCKED or APPROVAL_REQUIRED → matching terminal status.
5. Verified count zero → SUCCESS.
6. Verified count greater than or equal to prior count → NO_PROGRESS.
7. Otherwise, if iteration limit reached → BUDGET_EXHAUSTED; else continue with the lower count.
8. No observations are evaluated after terminal state; trailing records may be present but remain unused and covered by input digest.

## Receipt candidate

Fields: `schema`, `implementation_version`, `loop_id`, `spec_sha256`, `fixture_sha256`, `initial_count`, `passes` (ordered index, observation status, prior count, next count or null), `terminal_status`, `reason_code`, `execution_authority` = `NOT_GRANTED`, `live_actions` = 0. Input SHA-256 binds exact original bytes. Canonical receipt proposal: UTF-8 JSON with lexicographically sorted keys, compact separators, ASCII-escaped strings, trailing LF, no non-integer numeric values. Finalise before freezing schema. No wall-clock timestamps or self-referential digest. A separate verifier recomputes complete expected receipt bytes from same inputs and pinned implementation version. Tamper evidence is not signature or non-repudiation. `execution_authority` and `live_actions` are required receipt invariants; `live_actions` MUST be integer zero (boolean `false` is rejected). A receipt is not self-authenticating evidence of containment; absence of external dispatch requires separate source inspection and negative tests (A15).

## CLI candidate (future)

`python -m pantheon_lil replay --spec <local-file> --fixture <local-file>`: stdout receipt for admitted replay; stderr structured error for rejected input. `verify --spec ... --fixture ... --receipt ...` returns verification status. Proposed replay exit 0 for SUCCESS/NO_ACTION, 2 for other admitted terminal outcomes, 3 invalid input, 1 unexpected internal failure; verify exit 0 match, 2 mismatch, 3 invalid input, 1 internal failure. No default file writes. CLI path containment and input handling need explicit review; operator file selection is not a model capability.

## Boundary cases and verifier obligations

Validate the entire fixture before even a zero baseline. Reject a malformed suffix (A14). A valid suffix is digest-only after termination (A13). A missing next record adds no pass (A07). An explicit BLOCKED with null at baseline 3 consumes one pass and stops even at budget 1. A tie on the last pass yields NO_PROGRESS. No hidden retries. A fresh budget requires a separately approved run.

Require each candidate receipt field. Check schema against the supported version, implementation_version against an independent pin, loop_id and initial_count against admitted id and baseline. Require one ordered pass entry per consumed record with consecutive integer position, matching status, prior count from baseline or previous verified count, and next count equal to open_findings or null for a stop signal. Match terminal_status and reason_code to the first applicable stop. Independently repeat admission and derive every transition without importing or calling reducer decisions. Compare complete bytes. A matching receipt can describe failure.

## Traceability and future test cases


All cases are pending implementation. Each case must be verified independently of the design author where feasible. A generated example is not a test result.

| Gate | Req | Input / trigger | Expected |
|---|---|---|---|
| A01 | FR-01 | Unknown schema/field; duplicate key; boolean budget | Reject, no replay |
| A02 | FR-03 | Zero, negative, >100 budget; >64 KiB input | Reject before replay |
| A03 | FR-05 | Baseline 0 | NO_ACTION, 0 passes |
| A04 | FR-04/05 | 3 → 1 → 0 | SUCCESS, 2 passes |
| A05 | FR-05 | 3 → 3 or 4 | NO_PROGRESS, 1 pass |
| A06 | FR-05 | Budget 1, 3 → 2 | BUDGET_EXHAUSTED |
| A07 | FR-05/09 | No observation with budget remaining | BLOCKED |
| A08 | FR-05/06 | APPROVAL_REQUIRED observation | APPROVAL_REQUIRED; no authority grant |
| A09 | FR-06 | Unsupported profile or authority claim | Reject |
| A09.1 | FR-06 | LoopSpec `execution_authority` omitted | Reject admission |
| A09.2 | FR-06 | LoopSpec `execution_authority` = `GRANTED` | Reject admission |
| A09.3 | FR-01/06 | LoopSpec contains `live_actions: 0` | Reject admission |
| A09.4 | FR-06 | Unsupported profile | Reject admission |
| A09.5 | FR-08 | Receipt `execution_authority` omitted or not `NOT_GRANTED` | Reject verification |
| A09.6 | FR-08 | Receipt `live_actions` nonzero or missing | Reject verification |
| A09.7 | FR-08 | Receipt `live_actions` = `false` | Reject verification |
| A09.8 | FR-07 | Admitted replay | Receipt carries `NOT_GRANTED` and integer `0` |
| A09.9 | FR-06 | Receipt presented as execution authorisation | No authority recognised |
| A10 | FR-02/07 | Replay identical input bytes twice, same pinned implementation version | Identical receipt bytes |
| A11 | FR-08 | Modify receipt, reorder fixture, substitute input (including semantically equivalent but byte-different JSON) | Independent verification rejects mismatch |
| A12 | FR-09 | Successful final pass at budget edge | SUCCESS, not exhaustion |
| A13 | FR-09 | Trailing records after terminal | No extra passes; full input digest bound |
| A14 | FR-04/09 | Malformed count or status | Reject; no success |
| A15 | FR-06 | Inspect imports/entrypoints; monitor forbidden APIs in tests | No live dispatch, network, shell, provider or mutation path; receipt fields alone never satisfy this gate |
| A16 | FR-10 | Human summary / CLI status | Stable status and reason; correct exit code; summary does not alter machine-readable receipt bytes |
| A17 | FR-08 | Deliberate reducer defect in synthetic test | Independent verifier rejects divergent decision |

Evidence: pinned source and fixture hashes, exact test commands and versions, observed exit codes, receipt bytes, negative case results, independent review and unresolved limitations. A15 tests do not constitute proof of hostile-host containment. No gate lifts a HOLD automatically.

## Coherence and open decisions

DEC-007 controls over archived drafts. Reject live_actions even at zero in LoopSpec (A09.3). Require integer zero in receipts. FR-10 remains Should despite A16. D-05 is resolved by DEC-006 without installation approval. D-01 and D-02 are resolved. D-06 names Esteban with reviewer overlap under DEC-002. Recompute evidence independently.

D-03 blocks G2. Before freezing A10/A11/A17 clarify receipt schema literal, pass keys and index origin, reason vocabulary and digest representation. Clarify slug alphabet and baseline ceiling (A01/A14) and malformed receipt exit classification (A16). D-04 blocks live promotion. Stop dependent work on any contradiction pending a recorded decision or amendment.

## Constitution Check

I — deny authority and test dispatch separately. II — bound one stream and absorb stops. III — require typed inputs and independent recomputation. IV — documentation only, preserve Python 3.12+ standard library and S1–S6 ordering. V — negative cases before or with success, zero tests fails. VI — pin revision, interpreter and input digests, record commands, outputs, receipt bytes and exits. VII — require separate human decisions at each gate. S7/S8 remain HOLD. No runtime or containment claim.
