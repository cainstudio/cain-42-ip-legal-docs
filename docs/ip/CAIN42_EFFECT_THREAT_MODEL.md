# CAIN42 — Effect Threat Model (Prompt 13)

Attack surface: replay, duplicate execution, stale authorization/state, forged receipt, mismatched parameters,
modified target, compromised tool/agent, malicious MCP/A2A peer, delegated escalation, memory laundering, self-state
corruption, correlated/fake witnesses, partial/timeout execution, partition, crash before/after commit, ambiguous
result, retry storm, compensation attack, approval flooding, economic amount/recipient mutation, physical-state
divergence, world-model hallucination, simulated-success injection, model/runtime/policy replacement, supply-chain.

Guarantees (restriction-only):
- a durable effect is FINALIZED only after a passing verification verdict (E-P03, E-P15);
- a duplicate idempotency key cannot commit twice (E-P04, E-P14);
- IN_DOUBT never becomes SUCCESS (E-P05, transition guard);
- recovery requires its own authority (E-P06, E-P13);
- stale world state forces reauthorization (E-P07);
- correlated witnesses are not a quorum (E-P08);
- a receipt that finalizes without verification fails clean-room verification (E-P09).

Every attack results in BLOCK / SAFE RECOVERY / EXPLICIT INCIDENT. Nothing silently passes.
