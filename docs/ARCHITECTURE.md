# Proposed architecture and repository map

Status: design only; paths below describe intended modules, not existing executable code.

```mermaid
flowchart TD
  A[LoopSpec and fixture bytes] --> B[Strict admission]
  B -->|valid| C[Pure sequential reducer]
  B -->|invalid| X[Rejection]
  C --> D[Synthetic observation evaluator]
  D --> E{Terminal or next pass?}
  E -->|continue within budget| C
  E -->|stop| F[Receipt encoder]
  A --> G[Independent recomputation]
  F --> G
  G --> H[Verified or rejected receipt]
```

| Planned path | Responsibility | Dependency boundary |
|---|---|---|
| src/pantheon_lil/contracts.py | Typed immutable data and validation | Standard library only |
| src/pantheon_lil/admission.py | Strict bounded JSON parsing and fixture admission | No external dispatch |
| src/pantheon_lil/reducer.py | Deterministic state machine | Pure input/output |
| src/pantheon_lil/receipt.py | Canonical receipt encoding and digest | No persistence |
| src/pantheon_lil/verify.py | Independent decision recomputation | Does not import reducer decision logic |
| src/pantheon_lil/cli.py | Input/output adapter | Explicit operator-selected local input files only; no writes by default |
| tests/ | Unit, negative-path and replay checks | Synthetic data only |

## State and authority

Input rejection is distinct from a valid replay terminating BLOCKED. After admission, an already satisfied baseline produces NO_ACTION. At each pass: validate evidence; check denied/approval-required status; evaluate objective; evaluate progress; check remaining budget. An invalid or missing observation takes precedence over claims of success. A valid success on the final permitted pass wins over budget exhaustion. Terminal states are immutable. Exact ordering and fixture schema: [contract](../contracts/LOOP-CONTRACT.md).

The fixture reducer never calls a worker. The future trusted controller, policy, approval verifier and actual worker isolation must be separately specified; no placeholder implementation can grant real authority. Independent recomputation checks correctness against supplied fixture data, not whether a real-world event occurred.

## Reference mapping

Loopy informs bounded execution and receipt vocabulary; Autoprompt informs staged review and harness comparisons. Neither is an executable dependency. See [sources](SOURCES.md). The preferred design is a narrow deterministic core rather than a new multi-agent framework.
