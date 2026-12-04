# Limitations: Evolution 1 (stated plainly)

1. **Not deployed.** No gateway route, SDK call or console page uses the fabric yet. It is a library with tests.
2. **4 of 20 products.** Only RIG, OpenShell, MemVault and SCITT are integrated. On 2026-10-04 the owner limited all work
   for 30 days to these four, and the other 16 were deliberately not touched.
3. **Single node.** One SQLite database per tenant on one host. Issuance is by one software key, with no quorum, HSM
   or key rotation. `BEGIN IMMEDIATE` serializes writers. Under 8 threads, p99 invoke latency reached about 540 ms on
   a host with load average about 7.
4. **Host attacker.** Someone who can write the gateway's files can edit contract state or use the authority key. The
   signed chains make such edits detectable (tested), but only if someone checks. Receipts go to SCITT, which is run
   by the same operator.
5. **Replay covers decisions, not effects.** Product execution (process output, MemVault classifier result, SCITT
   index) is recorded as a digest and is not replayable. The nondeterministic inputs are listed in every replay record.
6. **Clean-room independence is partial.** The verifier was written by the same AI session from the same spec. It
   shares Python, `json` and pyca/cryptography with the runtime. Its structural check is a subset of the validator; the
   tests assert it never accepts what the runtime rejects.
7. **Policy digest coverage differs by product.**
   * OpenShell: the full per-agent policy.
   * MemVault: the engine's source-trust table and content limit, not the classifier weights.
   * SCITT: the notary keys and log id.
8. **No standard wire encoding.** The fabric uses CJ1 JSON, not COSE, JOSE or W3C VC. Interoperability with AP2
   mandates or IETF transaction tokens would need a mapping.
9. **Novelty is not established.** Signed mandates with chained audit trails exist in prior art: Mandato (arXiv
   2608.14074) and AP2 Intent/Cart/Payment mandates. Attenuating agent tokens are an IETF draft. Any patent question
   is for professional counsel.
10. **Test counts are what ran.** About 985 cases come from the two new files. Many are parametrized over a real
    contract's fields or seeded mutations. They are not 1,450 hand-written tests. See TEST_RESULTS.json.
