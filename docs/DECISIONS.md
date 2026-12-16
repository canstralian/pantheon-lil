# Decision log

| ID | Date | Decision | Decided by | Notes |
|---|---|---|---|---|
| DEC-001 | 2026-12-06 | Ratify `docs/CONSTITUTION.md` v1.0.0; it replaces the seed text (preserved at `docs/history/CONSTITUTION-seed-v0.md`) and `SHA256SUMS` is regenerated | Esteban | Gate G0 satisfied |
| DEC-002 | 2026-12-06 | Resolve PRD D-06: independent reviewer is Esteban | Esteban | Recorded deviation, see below |
| DEC-003 | 2026-12-06 | Once a pinned Spec Kit release is approved (D-05), run its real constitution step and reconcile its output with v1.0.0 | Esteban | Pending D-05; no Spec Kit installed |
| DEC-004 | 2026-12-06 | Resolve PRD D-02: licence is MIT (`LICENSE`) | Esteban | No third-party code incorporated |
| DEC-005 | 2026-12-06 | Resolve PRD D-01: target repository is `canstralian/pantheon-lil` (GitHub, private) | Esteban | Initial push of `main`; no CI, releases or publishing |
| DEC-006 | 2026-12-06 | Partially resolve PRD D-05 (version only; agent integration remains open): pin Spec Kit to `github/spec-kit` v1.4.8 (tag object `c205618`, commit `4ffb98d`); constitution step run from that release's `templates/commands/constitution.md` (sha256 `a915ba6a…`) and `constitution-template.md` (sha256 `ce754954…`) | Esteban | Specify CLI not installed; upstream resolver read, not executed (AGENTS.md); no project overrides/presets/extensions |

## Recorded deviation (DEC-002)

The constitution ratifier and the independent reviewer are the same person. The reviewer is
independent of the design author (the seed was agent-generated), but not of the approver.
Mitigation: reviews must still recompute evidence from pinned inputs rather than accept
summaries (Principle III). Revisit before any S7/S8 promotion decision.
