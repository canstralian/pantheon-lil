# Pantheon Loop Infrastructure Layer (LIL)

**PANTHEON-LIL-001 | v0.1.0 design seed | 6 December 2026**

A deterministic, evidence-driven feedback-loop controller for Pantheon. A loop describes an objective, an acceptance check, a finite budget and stopping rules. It proposes work; it never grants execution authority.

## Why

Agent workflows frequently confuse repeated attempts with progress, model assertions with verification, and a successful process exit with a successful outcome. LIL makes those distinctions explicit. Its first use case is offline replay of a bounded Ralph PR-review workflow using synthetic findings, not real GitHub operations.

## Status and authority

This repository is a pre-implementation documentation scaffold. No controller, independent verifier, provider adapter or production security boundary is implemented. All live execution, network, real repository mutations, persistent agent memory, concurrent delegation and deployment remain HOLD. No authority is granted by a spec, receipt or fixture.

## Start here

1. Read [PRD](docs/PRD.md) and [architecture](docs/ARCHITECTURE.md).
2. Review [ratified constitution](docs/CONSTITUTION.md) and [security boundaries](SECURITY.md).
3. Follow the [runbook](docs/RUNBOOK.md) and [Spec Kit handoff](docs/SPEC-KIT.md).
4. Review the [first feature seed](specs/001-offline-loop/feature-seed.md), [acceptance matrix](docs/ACCEPTANCE.md) and [source register](docs/SOURCES.md).

## Proposed architecture

PIL/HarnessProfile -> LoopSpec -> trusted controller -> synthetic fixture reducer -> verification evidence -> deterministic terminal decision. The offline controller can evaluate prerecorded observations but cannot dispatch tools. Pantheon remains the sole issuer of any future live execution authority. Janus verifies authorisation; Mandare policy denial blocks; Argus independently verifies evidence. Those integrations are future contracts, not dependencies of this seed.

## Repository layout

```text
README.md              Product overview
AGENTS.md              Engineering instructions and authority limits
SECURITY.md            Threat model and HOLDs
docs/                  PRD, runbook, design, decisions, acceptance and sources
specs/001-offline-loop/ Feature seed for Spec Kit
contracts/             Proposed interface semantics
fixtures/              Synthetic scenario data
src/pantheon_lil/       Reserved implementation directory
tests/                 Reserved test directory
```

## Development baseline (proposed)

Python 3.12+, standard library first, sequential deterministic state transitions, no model or service dependency for the first slice. WSL2 Linux is a suitable development environment; it is not a verified containment boundary. No installation is needed to read this seed. See runbook for staged development and approval points.

## Licence

MIT — see [LICENSE](LICENSE). No third-party code is incorporated; reference links are provided for research only.
