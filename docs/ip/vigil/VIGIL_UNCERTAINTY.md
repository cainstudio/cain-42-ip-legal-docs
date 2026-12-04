# CAIN VIGIL — Uncertainty Budget

`cain/vigil/budgets.py`, `UncertaintyBudget`.

Explicit modelling of unknowns. Classes: `KNOWN · ESTIMATED · INFERRED · UNVERIFIED · STALE · CONFLICTING ·
UNKNOWN · ADVERSARIAL`, weighted 0.0–1.0.

- A low-confidence estimate never masquerades as certainty: `effective = max(worst_class_weight, 1 − confidence)`.
- **Asymmetric critical unknowns:** a critical item of class UNKNOWN/ADVERSARIAL/CONFLICTING/STALE forces
  non-acceptance when consequence ≥ HIGH.
- The acceptable ceiling shrinks with consequence (LOW 0.9 · MEDIUM 0.6 · HIGH 0.35 · CRITICAL 0.15).

High uncertainty + high consequence ⇒ authority contracts (P147; lab `uncertainty_laundering`, `stale_evidence`).

## Status
IMPLEMENTED, TESTED.
