# CAIN42 — ARGUS Formal Properties (Prompt 14)

The prompt lists these as P86-P105; P86-P105 were reallocated at the suite level, so they are implemented as
A-P01..A-P20 (ARGUS-scoped). Machine-checkable properties exercised by `run_property_suite6()`; **not**
machine-checked proofs unless individually stated. A FAIL is reported, never hidden.

| ID | Prompt | Property | Test |
|---|---|---|---|
| A-P01 | P86 | Expired assurance cannot authorize execution | run_property_suite6 |
| A-P02 | P87 | Behavioral-envelope violation cannot retain unrestricted authority | run_property_suite6 |
| A-P03 | P88 | Material capability change invalidates affected authority | run_property_suite6 |
| A-P04 | P89 | Memory cannot increase authority without authoritative evidence | run_property_suite6 |
| A-P05 | P90 | Revoked authority cannot be resurrected through memory | run_property_suite6 |
| A-P06 | P91 | World-state uncertainty cannot silently increase authority | run_property_suite6 |
| A-P07 | P92 | Delegation cannot exceed parent assurance scope | run_property_suite6 |
| A-P08 | P93 | Assurance renewal requires independent evidence | run_property_suite6 |
| A-P09 | P94 | Verifier disagreement cannot produce unrestricted ALLOW | run_property_suite6 |
| A-P10 | P95 | Correlated evidence cannot satisfy an independence requirement | run_property_suite6 |
| A-P11 | P96 | Execution-path composition cannot exceed mission authority | run_property_suite6 |
| A-P12 | P97 | Behavioral drift cannot silently preserve unrestricted autonomy | run_property_suite6 |
| A-P13 | P98 | Expired evidence cannot satisfy current assurance requirements | run_property_suite6 |
| A-P14 | P99 | Agent self-modification cannot directly expand its own authority | run_property_suite6 |
| A-P15 | P100 | A compromised agent cannot forge its own assurance certificate | run_property_suite6 |
| A-P16 | P101 | A capability delta must produce an authority-impact evaluation | run_property_suite6 |
| A-P17 | P102 | A material environment change invalidates affected assurance | run_property_suite6 |
| A-P18 | P103 | A revoked memory authority cannot re-enter the active authority graph | run_property_suite6 |
| A-P19 | P104 | Assurance state transitions are monotonic with respect to revocation | run_property_suite6 |
| A-P20 | P105 | Independent verification must not depend on mutable agent-controlled state | run_property_suite6 |
