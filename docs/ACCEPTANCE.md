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
