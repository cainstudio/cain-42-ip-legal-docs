# CAIN42 — ATLAS A2A Binding (Prompt 15)

The ATLAS trust handshake maps onto A2A as an ordered exchange. Bindings are illustrative; the reference
implementation is `cain/atlas/handshake.py` (`TrustHandshake("A2A")`).

| A2A step | ATLAS message | Verifies |
|---|---|---|
| Agent Card / identity | present identity | agent + org binding (A-F01) |
| request | `AssuranceRequest` | required assurance, freshness, independence, policy |
| response | `AssuranceResponse` + certificate + evidence | revocation, expiry, correlation (A-F05..A-F08, A-F22) |
| transaction request | `TransactionAssuranceObject` | per-transaction required level (A-F03, A-F20) |
| delegation | `FederatedDelegationProof` | attenuation + attribution (A-F04, A-F17) |
| execution notice | `VerifiedEffect` + evidence | effect-verified update (A-F21) |
| revocation | `Revocation` | propagation (A-F18) |

Existing A2A trust is integrated (not replaced): `cain.runtime.a2a.A2ATrustFabric.verify_delegation` is reused for
delegation verification. ATLAS does **not** claim to extend or replace the A2A protocol; it defines how CAIN
federated assurance is carried and enforced.

## Status

`IMPLEMENTED`, `TESTED` for the handshake transcript and the delegation reuse; **no** production A2A peer exists.
