# CAIN VIGIL — Observability Budget

`cain/vigil/budgets.py`, `ObservabilityBudget`.

Measures whether CAIN can sufficiently observe the behaviour that justifies authority: tool calls, delegation,
world state, external effects, policy state, memory/model/runtime/environment changes, physical state.

Classes: `Observable · PartiallyObservable · Unobservable`.

`assess(required, observed, partially)` returns coverage, the unobservable set, and `sufficient`. **Unobservable is
never treated as safe** — an unobservable critical signal makes observability insufficient and the release engine
PAUSEs (P148, P159; lab `observability_loss`, `monitor_evasion`).

## Status
IMPLEMENTED, TESTED.
