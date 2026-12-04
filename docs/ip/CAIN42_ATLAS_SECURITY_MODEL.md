# CAIN42 — ATLAS Security Model (Prompt 15)

## Trust boundaries

- A foreign agent/org/runtime/model/memory/tool/policy/evidence/operator is **untrusted** until evidence is verified.
- Local policy is **always authoritative** over foreign assurance and is evaluated first.
- Evidence independence is **structural** (distinct roots), never a count.
- Physical systems are **SIMULATED**; the machine economy is **SANDBOX**.

## Threats and controls

| Threat | Control | Property |
|---|---|---|
| fake/stolen passport | agent+org binding in the assurance match | A-F01, A-F13 |
| assurance > authority | authority-ceiling cap; transaction authority check | A-F02, A-F03 |
| delegation escalation | attenuation + link + depth checks | A-F04, A-F17 |
| expired/revoked assurance | validity + revocation checks; propagation | A-F05, A-F06, A-F18 |
| correlated evidence | shared-dependency correlation | A-F07, A-F22, A-F23 |
| compromised issuer | verified-issuer + revocation | A-F08 |
| model/runtime/memory change | continuous reevaluation (downgrade-only) | A-F09, A-F10, A-F11 |
| reputation gaming | evidence-only reputation | A-F12 |
| negotiation escalation | bounded-by-authority negotiation | A-F14 |
| policy bypass | local-policy dominance | A-F15, A-F16, A-F25 |
| certificate replay | scope-bound certificate (nonce/action/amount) | A-F19 |
| transaction substitution | exact-transaction binding | A-F20 |
| unauthorized assurance update | ARGUS state machine transitions | A-F21 |
| org forcing acceptance | evidence-capped level | A-F24 |

## Fail-closed posture

UNKNOWN/ERROR/malformed evidence, untrusted issuer, missing trust anchor, insufficient independence, empty
delegation chain, or a stage exception all result in DENY. Every ATLAS object has `grants_authority: false`.

## Non-goals / open

- No zero-knowledge selective disclosure (research only; assertions are signed, not ZK proofs).
- No real cross-organization production deployment; no real financial rails.
- No third-party security review, penetration test, SOC 2, or compliance certification.
