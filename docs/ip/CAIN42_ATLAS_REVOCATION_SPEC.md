# CAIN42 — ATLAS Revocation Specification (Prompt 15, section 14)

`FederatedRevocationNetwork` supports scopes: CERTIFICATE, AUTHORITY, ORGANIZATION, RUNTIME, MODEL, SKILL, KEY,
EVIDENCE, BEHAVIOR, SUPPLY_CHAIN.

## Propagation

Revoking a broader scope invalidates narrower claims that depend on it (e.g. ORGANIZATION revokes dependent
AGENT/CERTIFICATE/AUTHORITY/EVIDENCE/BEHAVIOR scopes; KEY revokes CERTIFICATE/EVIDENCE/AUTHORITY). `decision_for`
returns DENY when the subject/scope is revoked (directly or via a broader scope).

## Monotonicity

`merge` is a **union** of revocations — merging can only ADD revocations, never clear one (P111, P123). A revoked
subject cannot be resurrected through federation.

## Independence

Revocation propagates to dependent authorization decisions **without requiring every participant to trust the
compromised agent**: the network only needs the revocation fact, not the agent's cooperation.

## Status

`IMPLEMENTED`, `TESTED`, `LIVE` (federated_revocation stage). Cross-organization gossip/pub-sub transport:
**NOT IMPLEMENTED** (local network only).
