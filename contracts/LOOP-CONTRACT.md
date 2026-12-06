# Proposed offline contract v0.1

Normative candidate for Spec Kit refinement; no runtime implemented. All JSON objects reject extra fields and duplicate keys; integers exclude booleans. UTF-8 only. Proposed bounds: 64 KiB per input, max_iterations 1–100, finding counts 0–1,000,000. These are reversible design defaults, not measured constraints.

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
