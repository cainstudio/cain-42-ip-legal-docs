# CAIN42 — ATLAS MCP Binding (Prompt 15)

ATLAS is enforced on the hosted MCP decision path (`tools/call`) as 8 restriction-only stages, exactly like the
CONTINUUM/DYNASTY/IRONCLAD/ARGUS stages. Federation objects travel as `_cain_*` tool-argument metadata; the
middleware strips them before the tool body runs, so a governed tool never sees them.

| MCP argument | Stage | Effect |
|---|---|---|
| `_cain_atlas_request` + `_cain_atlas_response` | `federation_assurance` | DENY unless the assurance match is ALLOW |
| `_cain_transaction_assurance` | `transaction_assurance` | DENY unless the exact transaction is authorized |
| `_cain_atlas_evidence` (+ `_cain_independence_required`) | `evidence_independence` | DENY unless structurally independent |
| `_cain_federated_delegation` (+ `action`) | `federated_delegation` | DENY unless attenuated + attributable |
| `_cain_federation_revocation` | `federated_revocation` | DENY if revoked |
| `_cain_atlas_certificate` + `_cain_atlas_pinned_pub` | `federated_certificate` | DENY unless the certificate verifies |
| `_cain_economy` | `machine_economy` | DENY unless the sandbox economic action is authorized |
| `_cain_physical_federation` | `physical_federation` | DENY unless the SIMULATED request is granted |

Fail-closed: a stage that raises is DENY. Ordinary traffic (no `_cain_*` metadata) is unchanged — every stage
abstains. Local policy (the per-agent registry) always dominates.

## HTTP

Read/run-only surface: `GET /fabric/atlas/status`, `POST /fabric/atlas/{certificate/verify,negotiate,
transaction/evaluate,evidence/independence}`.

## Status

`IMPLEMENTED`, `TESTED`, `LIVE` (83/83 wire probes). The caller's downstream tool execution is bound at the CAIN
decision path, not to a third-party remote system.
