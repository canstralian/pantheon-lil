# Decision log

| ID | Date | Decision | Decided by | Notes |
|---|---|---|---|---|
| DEC-001 | 2026-12-06 | Ratify `docs/CONSTITUTION.md` v1.0.0; it replaces the seed text (preserved at `docs/history/CONSTITUTION-seed-v0.md`) and `SHA256SUMS` is regenerated | Esteban | Gate G0 satisfied |
| DEC-002 | 2026-12-06 | Resolve PRD D-06: independent reviewer is Esteban | Esteban | Recorded deviation, see below |
| DEC-003 | 2026-12-06 | Once a pinned Spec Kit release is approved (D-05), run its real constitution step and reconcile its output with v1.0.0 | Esteban | Pending D-05; no Spec Kit installed |
| DEC-004 | 2026-12-06 | Resolve PRD D-02: licence is MIT (`LICENSE`) | Esteban | No third-party code incorporated |
| DEC-005 | 2026-12-06 | Resolve PRD D-01: target repository is `canstralian/pantheon-lil` (GitHub, private) | Esteban | Initial push of `main`; no CI, releases or publishing |
| DEC-006 | 2026-12-06 | Resolve PRD D-05: pin Spec Kit to `github/spec-kit` v1.4.8 (tag object `c205618`, commit `4ffb98d`); constitution step run from that release's templates | Esteban | Specify CLI not installed; upstream resolver read, not executed (AGENTS.md) |
| DEC-007 | 2026-12-06 | Ratify constitution v1.1.0 (WU-001 v2): `live_actions` receipt-only and rejected in LoopSpec even when zero (H2); FR-10 stays Should (H4); D-05 resolved by DEC-006 (H5); repository visibility confirmed private (H1) | Esteban | Reconciles CQ-001…CQ-006 and R01…R06; no HOLD changed, no authority granted |

## Recorded deviation (DEC-002)

The constitution ratifier and the independent reviewer are the same person. The reviewer is
independent of the design author (the seed was agent-generated), but not of the approver.
Mitigation: reviews must still recompute evidence from pinned inputs rather than accept
summaries (Principle III). Revisit before any S7/S8 promotion decision.
