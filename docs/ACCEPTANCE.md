# Acceptance matrix — proposed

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
| A10 | FR-02/07 | Replay identical input twice | Identical receipt bytes |
| A11 | FR-08 | Modify receipt, reorder fixture, substitute input | Independent verification rejects mismatch |
| A12 | FR-09 | Successful final pass at budget edge | SUCCESS, not exhaustion |
| A13 | FR-09 | Trailing records after terminal | No extra passes; full input digest bound |
| A14 | FR-04/09 | Malformed count or status | Reject; no success |
| A15 | FR-06 | Inspect imports/entrypoints; monitor forbidden APIs in tests | No live dispatch, network, shell, provider or mutation path |
| A16 | FR-10 | Human summary / CLI status | Stable status and reason; correct exit code |
| A17 | FR-08 | Deliberate reducer defect in synthetic test | Independent verifier rejects divergent decision |

Evidence: pinned source and fixture hashes, exact test commands and versions, observed exit codes, receipt bytes, negative case results, independent review and unresolved limitations. A15 tests do not constitute proof of hostile-host containment. No gate lifts a HOLD automatically.
