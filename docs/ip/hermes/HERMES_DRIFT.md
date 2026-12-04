# CAIN HERMES — Governance Drift

`cain/hermes/drift.py`.

Detects divergence between **INTENDED**, **COMPILED**, **DEPLOYED**, **OBSERVED** and **REAL-WORLD EFFECTS**
governance.

## Drift classes

`POLICY_DRIFT · AUTHORITY_DRIFT · ENFORCEMENT_DRIFT · DEPENDENCY_DRIFT · EXECUTION_PATH_DRIFT · OBSERVABILITY_DRIFT ·
EVIDENCE_DRIFT · WORLD_STATE_DRIFT · EFFECT_DRIFT · SEMANTIC_DRIFT`.

## Response ladder (monotonic)

`CONTINUE → REASSESS → RECOMPILE → RECERTIFY → RESTRICT → REVOKE → QUARANTINE`.

A missing or unreadable layer is **UNKNOWN** and never `CONTINUE` (P139; lab categories `unknown_path_laundering`,
`partition`). `EFFECT_DRIFT` drives `REVOKE`.

## Status

IMPLEMENTED, TESTED.
