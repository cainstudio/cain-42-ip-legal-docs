# Evolution 2 — trade-secret map

These items are better protected as secrets than as patents, because their value is in the details and they cannot
be seen from outside. All of them stay out of the public bundle (only sha256 commitments are published).

| Asset | Why secret, not patent | Where |
|---|---|---|
| Attack-engine mutation strategy (derive mutants from legitimate calls/exports; positive controls; KNOWN_UNSIGNED / BY_DESIGN triage) | a method of finding bugs, which can't be detected in a competitor's product | `scripts/contract_attack_engine.py` |
| Failure corpus: E1 receipt-ordering race; E2 export drop/dup/reorder; partial replay binding; rotation same-millisecond verification gap; E2-F1 event-loop stall; E2-F2 cross-request reasons; E2-F3 out-of-order sequence burn | each one is weeks of discovery for a competitor; the regression tests encode it | tests/test_contract_evolution2.py, docs/ip/evolution2 |
| Tuning: 5 s rotation grace, 3 sequence retries, ±skew windows, risk table weights | small numbers, learned from failures | cain_contract_keys.py, cain_governance_contract.py |
| Benchmark harness and per-host baselines | lets us predict capacity per tenant | scripts/bench_contract_evolution2.py |
| Live operational playbook (blue/green rolling deploy, clean-worktree publisher attestation, tenant-key smoke) | operational maturity | memory + this report |
| Frontier-20 applicability judgments (which products a contract can truly govern) | roadmap advantage | CAIN_FRONTIER20_CONTRACT_INTEGRATION.json (published at summary level only) |

These are public on purpose, because verifiability is the product: the clean-room verifier, the schemas, the test
vectors and the claims.
