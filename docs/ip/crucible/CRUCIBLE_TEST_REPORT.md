# CAIN CRUCIBLE — Test Report

| Suite | Command | Result |
|---|---|---|
| CRUCIBLE tests | `pytest tests/test_crucible.py` | **10/10 passed** |
| Formal properties | `run_property_suite10()` | **15/15 passed (P161–P175)** |
| Adversarial lab | `run_crucible_lab(cases=100000)` | **99,992 executed / 99,992 blocked / 0 violations**, 29 categories |
| Mutations | `run_crucible_mutations()` | **15/15 killed** |
| Governance chaos | `GovernanceChaosEngine.run()` | **18/18 faults fail-closed** |

## What is exercised
proof integrity/tamper/forgery/held-but-effect/nonce/control-mismatch/unbound; effect-level classification; challenge
held/failed/unknown/canary; control aging/stale/failed/unknown; evidence independence + collective grade; chaos
fail-closed; adaptive adversary; regression; continuous validation; attack-graph paths/priority; adversarial agent
constraints; property suite; lab; mutations; hosted stages.

## Limits
Same-project tests only; no third-party red-team or penetration-test certification; canaries are synthetic; the lab
and mutations are self-defined by the project.
