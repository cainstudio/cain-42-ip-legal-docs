# CAIN HERMES — Formal Properties

`cain/hermes/properties8.py`, `run_property_suite8()`. Continues the CAIN registry at **P131** (no duplication of
P1–P130). Every property is an executable check; a FAIL is reported, never hidden.

| Property | Statement |
|---|---|
| P131 | a compiled budget wider than the requirement is a WEAKENED_CONSTRAINT |
| P132 | a rule with no enforcement target is never classified GOVERNED |
| P133 | adding an enforcement target cannot lower a coverage classification |
| P135 | compiling the same spec twice yields the same plan digest |
| P136 | the semantic hash is independent of rule order |
| P137 | an inactive enforcement point fails enforcement integrity |
| P138 | a deployed plan digest that differs from the certified plan is STALE_POLICY |
| P139 | a missing governance layer is UNKNOWN and never CONTINUE |
| P140 | adding a governance rule broadens the spec and requires review |
| P141 | a spec whose signer is not the pinned key is rejected |
| P142 | a coverage class that disagrees with its links is rejected even when re-signed |
| P143 | a compiled consequence ceiling above the rule is AUTHORITY_ESCALATION |
| P144 | a newly reachable tool produces a governance/authority impact |
| P145 | one CRITICAL ungoverned path is exposed regardless of the weighted fraction |

## Result

**14/14 PASS** (measured; `scripts/cain42_hermes/build_hermes_evidence.py`).

## Status

IMPLEMENTED, TESTED. Self-checked, not machine-proved by an external prover.
