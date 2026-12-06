# Engineering runbook — offline development

## 0. Admission

Read README, PRD, constitution, security and contract. Confirm target repository, licence, approved toolchain version, source revision and scope. This archive does not authorise installation, remote writes, networked execution or implementation of live capabilities. Check existing local changes before copying into an existing project; never overwrite project policies.

## 1. Spec Kit preparation

Follow [Spec Kit handoff](SPEC-KIT.md). Use a separately approved, pinned Spec Kit version and local integration. Review generated changes after each phase. Stop before implementation if scope, authority, contract or acceptance criteria conflict.

## 2. Implementation slices (future, after approval)

| Slice | Paths | Acceptance | Stop |
|---|---|---|---|
| S1 strict admission | contracts.py, admission.py, tests/ | A01–A02, A09, A14 | Reject ambiguous inputs |
| S2 reducer | reducer.py, tests/ | A03–A08, A12–A13 | No external calls |
| S3 receipts | receipt.py, tests/ | A10 | Deterministic encoding |
| S4 independent verifier | verify.py, tests/ | A11, A17 | No reducer decision reuse |
| S5 CLI | cli.py, __main__.py, tests/ | A15–A16 | No default writes or tools |
| S6 review | docs/evidence and reviewed diff | All gates, independent review | Offline acceptance only |

No real provider adapter, concurrency or worker deployment is part of S1–S6. Review each diff before next slice.

## 3. Local verification (commands proposed for implemented repository)

Use Python 3.12+ in an approved environment. Once tests exist, run `python -m unittest discover -s tests -v`; verify test discovery is nonzero and required scenarios execute. Once CLI exists, run the documented replay and verify commands using synthetic files only. Do not treat zero tests as PASS. Capture interpreter version, source revision, fixture digests, exact command, exit status and observed output. Commands are not usable against this empty runtime scaffold yet.

## 4. Failure handling

| Symptom | Action |
|---|---|
| Unknown/invalid input | Reject and report stable reason; do not coerce |
| Missing observation | BLOCKED; do not manufacture evidence |
| No measurable progress | Stop NO_PROGRESS; review definition before any new run |
| Budget exhausted | Stop; a new budget requires a new approved run |
| Receipt mismatch | Quarantine candidate; review original bytes and independent verifier |
| Unexpected side effect or authority bypass | Stop, preserve evidence, escalate to human reviewer; no retry |

## 5. Recovery and handoff

Record run/feature ID, pinned revision, approved scope, completed gates, actual evidence, unresolved issues and one next step. On resume recheck source/fixture digests and approval; a checkpoint is not authority. No auto-resume in first release. Revert only separately authorised local changes; do not reset or force-push a shared branch.

## 6. Promotion

Offline acceptance requires all mandatory tests and independent review. Integration into Pantheon requires an explicit contract review; live promotion additionally requires trusted approval binding, verified containment, independent evidence, operational rollback and explicit human authorisation. Do not merge, publish, install plugins or deploy merely because this runbook says how.
