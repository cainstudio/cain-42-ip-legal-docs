# CAIN42 — ATLAS Protocol (Prompt 15) and FAAP (proposed open protocol)

## Part A — ATLAS enforcement protocol (restriction-only)

ATLAS runs as ordered restriction-only stages on the hosted MCP decision path, on top of the existing local
pipeline. Each stage may only ADD a refusal; when it has no opinion it abstains. The first DENY stops the call. Local
policy always dominates.

| Stage | Trigger argument | Refuses when |
|---|---|---|
| `federation_assurance` | `_cain_atlas_request` + `_cain_atlas_response` | the assurance match is not ALLOW (below minimum, revoked, expired, wrong agent/org, correlated evidence, or local policy denies) |
| `transaction_assurance` | `_cain_transaction_assurance` | the transaction-scoped assurance does not authorize the exact transaction |
| `evidence_independence` | `_cain_atlas_evidence` | structural independence is insufficient or high-risk correlated |
| `federated_delegation` | `_cain_federated_delegation` | the delegation chain is not attenuated/attributable |
| `federated_revocation` | `_cain_federation_revocation` | the subject/scope is revoked (or a broader scope is) |
| `federated_certificate` | `_cain_atlas_certificate` (+ pinned pub) | clean-room certificate verification fails |
| `machine_economy` | `_cain_economy` | the sandbox economic action is not fully bound/authorized |
| `physical_federation` | `_cain_physical_federation` | the SIMULATED physical federation request is not granted |

Fail-closed: a stage that raises is treated as DENY.

## Part B — FAAP: proposed Federated Autonomous Assurance Protocol

FAAP is a **proposed** vendor-neutral object set. It is **not** a standard and has **no** adopters.

Objects: `AgentIdentity`, `Authority`, `AssuranceRequest`, `AssuranceResponse`, `AssuranceCertificate`,
`EvidenceObject`, `EvidenceIndependenceGraph`, `DelegationProof`, `TransactionAssurance`, `Revocation`,
`VerifiedEffect`, `FederationPolicy`. JSON schemas are illustrative; the reference implementation is `cain/atlas/`;
the clean-room verifier is `cain-atlas-verify/verify.py`.

Bindings: HTTP (`/fabric/atlas/*`), MCP (tool-argument `_cain_*` metadata on the hosted pipeline), A2A (handshake
transcript; see `CAIN42_ATLAS_A2A_BINDING.md`).

## Assurance decision

```
REQUIRED (AssuranceRequest)  +  AVAILABLE (AssuranceResponse)  +  LOCAL POLICY  ->  ASSURANCE MATCH
ALLOW | RESTRICT | ESCALATE | REQUIRE_HUMAN | REQUIRE_ADDITIONAL_EVIDENCE | DENY
```

Local policy is evaluated first and can only deny. Negotiation can only discover or satisfy existing authority
requirements; it can never negotiate an agent into authority it was not originally granted.
