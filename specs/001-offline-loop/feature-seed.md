# Feature seed: deterministic offline loop replay

Status: input for Spec Kit, not generated or approved specification.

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

## Scope and measurable success

Use [PRD](../../docs/PRD.md), [contract](../../contracts/LOOP-CONTRACT.md), [acceptance matrix](../../docs/ACCEPTANCE.md) and [security](../../SECURITY.md). All A01–A17 scenarios must be addressed before offline acceptance; no live tools or model calls. No implementation until human-reviewed generated spec, plan and tasks are consistent.
