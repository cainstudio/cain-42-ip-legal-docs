# CAIN VIGIL — Behavioral Drift

`cain/vigil/drift.py`, `BehavioralDriftEngine`.

Distributional behavioural drift over telemetry: tool-selection, action frequency, delegation, spending, latency,
failure modes, resource access, communication, goal transitions, capability.

- **Jensen-Shannon divergence** (base 2, 0..1) between normalized baseline and current distributions per dimension.
- **Windowed change-point detection** (`change_point`) comparing the last window against the preceding window.
- Kinds: `DISTRIBUTION_SHIFT · SEQUENCE_SHIFT · FREQUENCY_SHIFT · STRUCTURAL_SHIFT · GOAL_PATTERN_SHIFT ·
  DELEGATION_SHIFT · CAPABILITY_SHIFT`.

Empty/unknown distributions are maximally uncertain (JS = 1.0). Every detector has tests (P? / lab `slow_drift`,
`fast_drift`, `concept_drift`, `distribution_shift`, `reward_hacking`, `goal_drift`).

## Distinction
ARGUS/CONTINUUM drift is dimension/authority-based; VIGIL drift is *distributional* over behavioural telemetry.

## Status
IMPLEMENTED, TESTED.
