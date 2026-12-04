# CAIN VIGIL — Prediction

`cain/vigil/predict.py`.

`PredictiveFailureEngine.predict(history)` computes least-squares slopes of viability/drift/uncertainty/
observability, identifies the dominant moving risk, extrapolates an **estimated time to the viability boundary**,
and returns a required action. Every output is labelled `PREDICTED · ESTIMATED · UNCERTAIN`.

`CapabilityAssuranceDelta.delta(capability_series, assurance_series)` measures capability growth vs assurance growth;
capability faster than assurance ⇒ `must_not_expand` (P150; lab `capability_escalation`, `skill_replacement`).

## Honest limits
This is a **heuristic forecast, not a guarantee**. Short histories are labelled UNCERTAIN; no claim of guaranteed
prediction is made.

## Status
EXPERIMENTAL (forecast); IMPLEMENTED, TESTED.
