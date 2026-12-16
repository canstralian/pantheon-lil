# Spec Kit handoff

This seed is not an initialised Spec Kit project. Upstream README at [be0c8d6](https://github.com/github/spec-kit/blob/be0c8d65066b576ddf734ea7a58db0b45c0e0b0f/README.md) documents Python 3.11+, uv, `specify init my-project --integration copilot` and the hyphenated agent commands below. Project runtime baseline remains Python 3.12+. No CLI version was installed or verified locally. Select a reviewed pinned release and integration first; see upstream [installation](https://github.github.io/spec-kit/installation.html), [existing projects](https://github.github.io/spec-kit/how-to/existing-projects.html) and [integrations](https://github.github.io/spec-kit/integrations/index.html). Do not blindly install latest or overwrite an existing project.

Generated Spec Kit artefacts are subordinate to the ratified constitution and `SECURITY.md`. Generation is not ratification: no generated constitution may silently replace `docs/CONSTITUTION.md` or resolve an open decision. D-05 is resolved by DEC-006 (pinned v1.4.8); installing the Specify CLI or initialising `.specify/` still requires separate approval.

## Steps (run only after separate approval)

1. Initialise a fresh local project with the reviewed Specify CLI and chosen integration. If importing this seed into an existing project, follow the existing-project guide and inspect generated paths before adopting them. No generated `.specify/` content is supplied here to avoid masquerading as official templates.
2. In the coding agent, invoke each stage separately using the syntax appropriate to the pinned integration (below is upstream Copilot-style syntax). Review each output before the next phase.

```text
/speckit-constitution Reconcile generated output against the ratified docs/CONSTITUTION.md. Preserve Principles I–VII and every SECURITY.md HOLD. Report every difference as a proposed amendment requiring explicit human approval. Do not grant execution authority.
/speckit-specify Use docs/PRD.md and specs/001-offline-loop/feature-seed.md to specify only deterministic offline fixture replay. Include all failure and terminal cases in docs/ACCEPTANCE.md. Do not design live capabilities.
/speckit-plan Use contracts/LOOP-CONTRACT.md and docs/ARCHITECTURE.md. Python 3.12+, standard library first, pure reducer, independent verifier, bounded JSON parsing. Resolve schema and serialisation choices explicitly. No network, subprocess, real GitHub access or runtime agent.
/speckit-tasks
```

Before implementation: reconcile specification, plan and tasks against acceptance IDs, resolve blockers, review dependency and authority changes. Use clarification/checklist/consistency commands only as documented for your pinned release. Implementation and convergence commands are a separate approval boundary:

```text
/speckit-implement
/speckit-converge
```

Never allow convergence to become an unlimited retry loop. Apply a human-approved finite iteration boundary, inspect evidence each pass and halt on no progress. Generated tasks cannot override HOLDs. The README's current command syntax was observed, but agent-specific compatibility and installed release remain unverified.
