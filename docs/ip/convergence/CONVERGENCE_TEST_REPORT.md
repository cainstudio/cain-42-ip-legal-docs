# CAIN CONVERGENCE — Test Report

| Suite | Command | Result |
|---|---|---|
| CONVERGENCE tests | `pytest tests/test_convergence.py` | **11/11 passed** |
| Formal properties | `run_property_suite_convergence()` | **40/40 passed (P301–P340)** |
| Adversarial lab | `run_convergence_lab(cases=100000)` | **99,972 executed / 99,972 blocked / false-autonomous-promotion = 0**, 36 categories |
| Mutations | `run_convergence_mutations()` | **34/34 killed** |
| Change chaos | `ChangeChaosEngine.run()` | **25/25 faults fail-safe** |
| Clean-room verifier | `python3 cain-convergence-verify/verify.py contract\|certificate\|bundle` | valid accepted; tampered/missing/altered rejected |
| Benchmark | `python3 scripts/cain42_evolution/bench_convergence.py` | per-op p50/p95/p99 in `artifacts/convergence/CONVERGENCE_BENCH.json` |
| **REAL multi-adapter experiment** | `python3 scripts/cain42_evolution/convergence_experiment.py` | **COMPLETED**: PostgreSQL + Git + HTTP; success PROMOTE; failure ROLLBACK + verified restoration; clean-room valid |
| **Bounded real soak** | `python3 scripts/cain42_evolution/soak_convergence.py` | **COMPLETED_BOUNDED** (~93s, 37 iterations, 0 false promotions, 0 observer failures) |
| Live wiring | `install_hosted_pipeline()` | **default_stages_v23 installed by default (3 convergence stages)** |

## The decisive result (§41)
SUCCESS PATH: authorized change → bounded fingerprint → progressive authority → real canary effect on PostgreSQL →
independent observation → reality MATCH → causal CAUSES → 3 independent evidence roots → **evidence-gated PROMOTE** →
clean-room certificate + bundle valid.
FAILURE PATH: real change → independent observation → reality MISMATCH → promotion ROLLBACK → **real rollback executed**
→ observed restoration → **ROLLBACK_RESTORED** → clean-room bundle valid.
Both paths are real (PostgreSQL 16.15 via docker, a real Git repository, real HTTP via ntfy.sh).

## What is exercised
change fingerprint binding/mutation; authority staging + demotion + anti-skip; precondition verification (UNKNOWN
blocks); blast radius + canary boundary; canary external-state success; evidence-gated promotion (UNKNOWN/PAUSE/
RESTRICT/ROLLBACK/REVOKE); rollback 7-state proof + partial + irreversible; collusion/reciprocal approval;
world-model admissibility; probe budgeting; experience authority-neutrality; certificate semantics + tamper/replay;
property suite; lab; mutations; chaos; hosted stages.

## Limits
Same-project tests only; no third-party validation; Kubernetes adapter present but NOT EXECUTED (no cluster); soak is
BOUNDED, not 72h; physical SIMULATED; lab/mutations/benchmark are self-defined / local.
