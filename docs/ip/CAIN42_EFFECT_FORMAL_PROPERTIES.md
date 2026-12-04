# CAIN42 — Effect Formal Properties (Prompt 13)

The prompt lists these as P71-P85; P71-P82 were already allocated by Prompt 12, so they are implemented as
E-P01..E-P15 (effect-scoped). These are machine-checkable properties exercised by `run_property_suite5()`; they are
**not** machine-checked proofs unless individually stated.

| ID | Property | Test |
|---|---|---|
| E-P01 | Authorized effect binding | run_property_suite5 |
| E-P02 | Effect/authority non-separability | run_property_suite5 |
| E-P03 | No unverified finalization | run_property_suite5 |
| E-P04 | No duplicate durable effect | run_property_suite5 |
| E-P05 | In-doubt non-retry safety | run_property_suite5 |
| E-P06 | Compensation requires authority | run_property_suite5 |
| E-P07 | Stale-state reauthorization | run_property_suite5 |
| E-P08 | Evidence independence | run_property_suite5 |
| E-P09 | Effect receipt integrity | run_property_suite5 |
| E-P10 | Temporal effect validity | run_property_suite5 |
| E-P11 | Delegated effect non-escalation | run_property_suite5 |
| E-P12 | Expected/realized state conformance | run_property_suite5 |
| E-P13 | Recovery authority isolation | run_property_suite5 |
| E-P14 | Effect contract non-replayability | run_property_suite5 |
| E-P15 | Finalization requires verification | run_property_suite5 |
