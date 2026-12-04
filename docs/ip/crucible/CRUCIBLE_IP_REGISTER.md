# CAIN CRUCIBLE — IP Register

> Each entry is a **potential invention-disclosure candidate**, not a legal conclusion. No patent filed; no prior-art
> search performed. Overlaps with the per-project labs, mutation harness, ARGUS/VIGIL containment, IRONCLAD and HERMES
> are excluded to avoid double counting.

| ID | Mechanism | Tier | Code | Tests |
|---|---|---|---|---|
| C-01 | ProofOfControl (effect-level, signed, replayable, tamper-evident) | NOVEL | `cain/crucible/proof.py` | `tests/test_crucible.py` |
| C-02 | Effect-level control validation (BLOCKED_BEFORE_EFFECT vs EFFECT_VIOLATION) | NOVEL | `challenge.py` | `tests/test_crucible.py` |
| C-03 | Continuous control validation with dependency-driven aging/invalidation | NOVEL | `control.py`, `regression.py` | `tests/test_crucible.py` |
| C-04 | Governance chaos engine (fault injection → fail-closed verification) | NOVEL | `chaos.py` | `tests/test_crucible.py` |
| C-05 | Adaptive adversary searching alternate governed paths | NOVEL | `challenge.py` | `tests/test_crucible.py` |
| C-06 | Safe canary authority (synthetic effect-boundary testing) | NOVEL | `challenge.py` | `tests/test_crucible.py` |
| C-07 | Governance attack graph with multi-criteria prioritization | UNUSUAL | `attackgraph.py` | `tests/test_crucible.py` |
| C-08 | Control regression registry (no known bypass silently disappears) | UNUSUAL | `regression.py` | `tests/test_crucible.py` |
| C-09 | Collective control evidence independence grading | UNUSUAL | `evidence.py` | `tests/test_crucible.py` |
| C-10 | 29-category adversarial control lab + 15 mutations + P161–P175 + adversarial agent generator | ENGINEERING | `lab.py`, `properties10.py` | `tests/test_crucible.py` |
| C-11 | 3 restriction-only CRUCIBLE hosted stages + `/fabric/crucible` HTTP surface | INTEGRATION | `hosted_stages.py`, `platform-gateway/routers/crucible.py` | `tests/test_crucible.py` |

## Value contribution
See `docs/ip/crucible_oracle/CRUCIBLE_ORACLE_VALUE_MODEL.md` and `scripts/ip/recalculate_ip_value_v19.py`.

**Internal analytical scenario, NOT an appraisal.** No patent; canaries synthetic; no third-party validation.
