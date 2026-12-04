# Evolution 3 — forensic baseline (2026-10-04)

## What already existed for prediction and consequence (searched in the repository, not taken from reports)

| Module | Data model | Reachable live? | Verdict for Evolution 3 |
|---|---|---|---|
| `trust_graph.predictive_trust_decision` | trust-graph principals | imported by 14 modules | **Defined twice** (lines 1474 and 2624): the second definition shadows the first, so the first is dead code. It works on principals, not on contracts or the four products. Not extended; finding recorded. |
| `cain_predictive_trust.py` (2,979 lines) | trust kernel | 1 importer | Different data model. Not reused. |
| `cain_counterfactual.py`, `cain_counterfactual_engine_12/18.py` | runtime spec / adaptation proposals | 2–7 importers | Generic counterfactual narratives with no binding to contracts or E8. Not reused. |
| `cain_drift_detector.py`, `cain_trust_drift.py` | cluster config / trust kernel | yes | Cluster and configuration drift, not outcome-distribution drift. Not reused. |
| `cain_governance_contract.risk_score` | **contracts (E1/E2)** | live since 09:19Z | A static 0–100 table with no uncertainty, no consequence dimensions and no feedback. **This is the extension point.** |

Conclusion: Evolution 3 extends the contract fabric's risk step. It does not add a parallel predictive system. The
trust-graph engines stay where they are.

## State at the start
- E2 live at b045edb..01b0561. Contract test suites 1238/1238.
- Another session (-de) is building Evolution 5 in new files only (`cain_governance_learning.py`). It reads the
  E3 corpus only through `ContractForecaster.calibration()/verify_corpus()`. Ownership was agreed.

## Defects found during Evolution 3 (each fixed, with a regression test)
| ID | Found by | Defect | Fix |
|---|---|---|---|
| E3-F1 | E3 attack engine (forecast_forgery class, first run) | A non-canonical forecast (a float) raised inside the decision transaction. It failed closed, but with no denial receipt and HTTP 503. | A forecast that fails `validate_forecast` is dropped and becomes a receipted `FORECAST_INVALID` denial. Test: `test_noncanonical_forecast_is_a_receipted_denial_not_a_crash` (fails before the fix, passes after). |
| E3-F2 | budget tests | A Laplace prior made one benign observation read as a 33% adverse rate, which inflated every low-risk forecast and its budget cost. | History raises a forecast only when n ≥ 10 (`MIN_HISTORY`). Epistemic uncertainty is still measured from n ≥ 1. |
| E3-F3 | prediction benchmark | `find -fprint` writes a file but the exec model classes it as a read. | Recorded as a known failure mode in the model profile (no silent model change). At runtime, divergence revocation catches it: `test_material_divergence_revokes_the_contract`. |
| E3-F4 | my own code review before commit | The first wiring put the exec filesystem pre-snapshot in the product output, which the router would have returned to the API client. | The snapshot moved to the E8 side channel and is popped before any receipt or response. |
| E5-F2 | session -de's E5 attack generator (a peer, reported to this session) | An unhashable `min_trust` (`{}`, `[]`) raised TypeError in `validate_request`; `decide()` caught only ContractError, so there was no denial receipt and HTTP 503. The clean-room verifier had the same lookup. | Type check, plus `decide()` maps any validator fault to a receipted MALFORMED_REQUEST; verifier fixed. Commit 10688f7, live 09:58Z (verified on 5 targets). |
| ops | E3 deploy | Under host load 42, green took about 2.5 min to become healthy, but `deploy_rolling.sh` waits only 90 s and reported ERROR. Blue served throughout and green came up. | Not changed: the script is shared ops tooling. Recorded. |
