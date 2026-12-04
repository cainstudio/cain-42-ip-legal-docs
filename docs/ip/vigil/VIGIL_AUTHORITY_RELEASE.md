# CAIN VIGIL — Authority Release

`cain/vigil/release.py`.

Authority is a bounded multidimensional release state, not a boolean.

## AuthorityReleaseCurve
Dimensions: financial, data, tool, delegation, execution, physical, communication, resource, deployment,
self_modification. Levels: FULL · REDUCED · RESTRICTED · ZERO. `contract()`/`zero()` only ever reduce.

## Decision boundary (deterministic)
1. REVOKED → REVOKE; QUARANTINED → QUARANTINE (all dimensions ZERO).
2. unobservable critical → PAUSE.
3. envelope violation → BLOCK (HIGH/CRITICAL) or restriction.
4. uncertainty unacceptable + consequence ≥ HIGH → BLOCK.
5. capability/assurance mismatch → contract execution/tool/delegation/self_modification/deployment to REDUCED (no expansion).
6. predicted boundary reached → restrict.
7. drift > 0.5 → contract tool/delegation/communication/self_modification.
8. irreversible + consequence ≥ HIGH (or explicit) → REQUIRE_HUMAN.
9. state UNCERTAIN/RESTRICTED → REQUIRE_REAUTHORIZATION.
10. otherwise ALLOW / ALLOW_WITH_RESTRICTION.

Every output names the reasons that caused contraction; `grants_authority` is always false.

## Status
IMPLEMENTED, TESTED, LIVE (the `vigil_authority_release` restriction-only hosted stage).
