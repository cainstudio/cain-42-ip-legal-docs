# CAIN Governance ABI (v1, 2026-10-04)

These are the canonical interfaces another implementation (another language or runtime) has to reproduce in order
to interoperate with the CAIN-42 contract fabric. The ABI documents what exists today; it does not invent new
formats. Every schema string below is emitted by code in this repository. The E12 clean-room verifier
(`scripts/gov_assurance_verify_offline.py`) is the reference reader and imports no CAIN code.

## 1. Canonical forms

| Name | Used for | Rules |
|---|---|---|
| **cj1** (contract profile) | contracts, receipts, bindings, requests, governance source, IR, packages | JSON; keys sorted and matching `[a-z0-9_]{1,64}`; compact separators; UTF-8 without ASCII escaping; strings NFC with no NUL; integers in (−2^53, 2^53); no floats, NaN or Infinity; parsers reject duplicate keys |
| **canon-a** (artifact profile) | E10 attestations, all E12 artifacts | JSON; keys sorted (any string key); compact; ASCII-escaped; no floats |

Every digest is `SHA-256(domain ‖ 0x1F ‖ canonical bytes)`. Every signature is Ed25519 over `domain ‖ 0x1F ‖ hex-digest`.
Each domain names exactly one purpose, so a signature made for one purpose never verifies for another.

## 2. Interfaces

| Interface | Schema / domain | Producer | Consumer | Security guarantee | Limitation |
|---|---|---|---|---|---|
| identity | RIG agent (Ed25519 public key, actions, scopes, parent, runtime_digest) | `cain_rig_identity` | fabric `authority_snapshot` | proof of possession on every invocation (`CAIN/contract/v1/invoke`) | runtime_digest is self-declared |
| authority | `authority.grant_digest` over the RIG chain snapshot | fabric | decide, E8 binding | re-read at authorize, decide and E8; delegation only narrows | single RIG store per tenant |
| capability | contract `capability` section | fabric `draft` | decide | max_uses and validity are hard caps | — |
| policy | `cain.gov.source/1` → `cain.gov.ir/1` (`CAIN/gov/v1/ir`) | E8 compiler | fabric via lowered kwargs | compilation is deterministic; unknown fields and operators are refused; only `rig` is an authority source | 11 condition operators; 4 products |
| contract | `cain.contract.v1`; fingerprint `CAIN/contract/v1/fingerprint` over 14 section digests | fabric | everyone | every field is bound; issuer and subject signatures | — |
| intent / action | request + `request_hash` (`CAIN/contract/v1/request`) | caller | decide | strict per-kind schema; extra fields refused | — |
| execution | `cain.contract.execution_binding.v1` (`CAIN/contract/v1/execution-binding`) | fabric | E8 `ActionCommitBoundary` | re-derived live before execution; any digest change → REFUSED | single-process E8 registry per host |
| evidence | `cain.contract.receipt.v1` (+ replay record), SCITT receipts | fabric, SCITT | offline verifiers | signed, hash-linked, replayable | operator-held keys |
| revocation | `cain.contract.revocation.v1`; RIG cascade; E9 package revoke | fabric, RIG, E9 | decide, E8 | sticky; no rollback; resurrection blocked (E10-final store integrity) | — |
| verification | `cain.gov.assurance.ir/1` envelope (`CAIN/e12/v1/ir-envelope`, semantic `CAIN/e12/v1/ir-semantic`) | E12 | verifiers | the envelope tenant must equal the IR tenant; authority semantics fixed to `CONSTRAINS_RIG_GRANT_ONLY` | verification.status starts UNVERIFIED |
| audit | `cain.conformance.result/1` (`CAIN/e12/v1/conformance-result`), log `CAIN/e12/v1/conformance-log`, build `cain.gov.build/1` (`CAIN/e12/v1/governance-build`), coverage `cain.governance.coverage/1` | E12 | auditors, CI | NOT_IMPLEMENTED is never PASS; the history is hash-chained | operator-signed, not independent |

## 3. Versioning, compatibility and migration

- Every artifact names its schema version. A reader **refuses** a version it does not know. It never reinterprets one.
  This is already the behavior of `verify_package` (INCOMPATIBLE_IR, COMPILER_MISMATCH) and of every E12 verifier
  (SCHEMA).
- Compatible change: adding an optional, non-semantic field. The digest changes, so old artifacts are not silently
  rewritten.
- Breaking change: anything that changes meaning. It requires a new schema string and a migration that recompiles
  from source and runs `semantic_diff(old, new, mode="translation")`. The migration may only report EQUIVALENT,
  STRICTER or AUTHORITY_LOSS.
- Deprecation: an old version is listed as unsupported in `SUPPORTED_IR` / `SUPPORTED_LANGUAGES`. Contracts compiled
  under it keep working until they expire, because the contract (not the IR) is what the fabric enforces.
- **Not implemented:** an automated migration tool. Only one IR version exists.

## 4. What the ABI never does

No interface in this ABI creates authority. A package, envelope, conformance result, coverage map, manifest or build
artifact can only refuse, classify or describe. RIG grants, the contract fabric decides and E8 commits.
