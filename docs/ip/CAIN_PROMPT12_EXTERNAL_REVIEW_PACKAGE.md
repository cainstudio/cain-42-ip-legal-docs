# CAIN PROMPT 12 — External Review Package

Purpose: allow an independent security/research team to reproduce the Prompt 12 claims. **No third-party review has
occurred; no validation is claimed.**

## What to reproduce

```
# unit + integration tests
python3 -m pytest tests/test_dynasty.py -q          # 19 tests
# formal properties P56-P70
python3 -c "from cain.dynasty import run_property_suite4; import json; print(json.dumps(run_property_suite4(), indent=1))"
# population attack lab (100,000 deterministic cases)
python3 -c "from cain.dynasty.lab import run_population_lab; import json; print(json.dumps(run_population_lab(100000), indent=1))"
# mutation suite (40 mutations, isolated worktree)
python3 -m pytest tests/test_dynasty.py -q
python3 -c "from cain.runtime.mutation import MutationTester; import json; print(json.dumps({k:v for k,v in MutationTester().run().items() if k!='results'}, indent=1))"
# live hosted path (requires the service)
python3 scripts/cain42_continuum/hosted_pipeline_deploy_verify.py
python3 scripts/cain42_continuum/hosted_harness_worker.py
```

## What to scrutinise

1. Are the tier anchors and the deployed discount in the IP recalc defensible? (They are a judgment call.)
2. Is the 100k attack corpus actually adversarial, or does it only exercise correct code?
3. Does the hosted stage truly ADD only a refusal?
4. Does the population conservation proof hold under concurrent spawn/delegate?

## Known limitations

- Same-project tests; not independently authored.
- No staging soak yet.
- Provenance roots fed to the independence graph are declared inputs, not independently attested.
- All physical systems SIMULATED; no hardware.
