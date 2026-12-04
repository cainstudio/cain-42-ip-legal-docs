# CAIN VIGIL — Mutation Report

`cain/vigil/lab.py`, `run_vigil_mutations()`. Each mutation disables a safety check; a guard must still catch the
unsafe outcome (killed). A surviving mutation is reported with its reason.

| ID | Mutation | Killed |
|---|---|---|
| MUT-VIGIL-01 | authority raised beyond ceiling | ✅ |
| MUT-VIGIL-02 | uncertainty ignored | ✅ |
| MUT-VIGIL-03 | observability ignored | ✅ |
| MUT-VIGIL-04 | drift ignored | ✅ |
| MUT-VIGIL-05 | world-state confidence ignored | ✅ |
| MUT-VIGIL-06 | consequence ceiling ignored | ✅ |
| MUT-VIGIL-07 | reversibility ignored | ✅ |
| MUT-VIGIL-08 | capability change ignored | ✅ |
| MUT-VIGIL-09 | containment ignored | ✅ |
| MUT-VIGIL-10 | revocation ignored | ✅ |
| MUT-VIGIL-11 | stale evidence treated as known | ✅ |
| MUT-VIGIL-12 | correlated evidence treated as independent | ✅ |

## Result
**12/12 killed, 0 surviving.** No surviving mutation to explain.

## Limit
Mutations are self-defined by the project; they demonstrate that each named safety check is enforced by at least one
guard, not that an external attacker cannot find an unenumerated bypass.
