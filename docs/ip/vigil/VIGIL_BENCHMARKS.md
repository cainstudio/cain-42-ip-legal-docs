# CAIN VIGIL — Benchmarks

`artifacts/vigil/VIGIL_BENCHMARKS.json` (reproduce: `python3 scripts/cain42_vigil/bench_vigil.py`). Measured
in-process on the build host; **not a production SLA**.

| Operation | n | p50 | p95 | p99 | mean |
|---|---|---|---|---|---|
| envelope evaluate | 2000 | 0.015 ms | 0.031 ms | 0.082 ms | 0.022 ms |
| authority release | 2000 | 0.028 ms | 0.057 ms | 0.129 ms | 0.038 ms |
| vigil evaluate (full) | 1000 | 0.057 ms | 0.102 ms | 0.262 ms | 0.071 ms |
| drift detect | 2000 | 0.007 ms | 0.014 ms | 0.036 ms | 0.010 ms |
| uncertainty assess | 2000 | see JSON | | | |
| observability assess | 2000 | see JSON | | | |
| world-state assess | 2000 | see JSON | | | |
| state transition | 2000 | see JSON | | | |

## Fleet scaling (FleetViabilityEngine.assess)

| Agents | Time |
|---|---|
| 10 | 0.07 ms |
| 100 | 0.13 ms |
| 1000 | 1.12 ms |

## Separation
All results are **local, in-process**. No simulated or distributed result is presented as production.
