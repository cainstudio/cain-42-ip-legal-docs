# CAIN42 — ATLAS Transaction Specification (Prompt 15, section 6, 16)

## TransactionAssuranceObject (`CAIN42/ATLAS-TRANSACTION-ASSURANCE/v1`)

transaction_id, agent, organization, principal, action_class, target, consequence_class, amount, currency, nonce,
authority_ceiling, authority_action_classes, provided_level, evidence_roots, required_evidence, context, timestamp,
expires_at, digest.

## Required level

`TransactionScopedAssurance.required_level(action_class, consequence)`:

| Action class | LOW | MEDIUM | HIGH | CRITICAL |
|---|---|---|---|---|
| READ | A1 | A2 | A2 | A3 |
| WRITE | A2 | A3 | A4 | A5 |
| TRANSFER | A2 | A4 | A5 | A6 |
| DEPLOY | A3 | A5 | A6 | A7 |
| PHYSICAL | A3 | A5 | A6 | A7 |

An unknown action class is treated as A0-required (fail-closed, not silently low-risk).

## Decision

`evaluate` returns AUTHORIZE / RESTRICT / DENY and machine-readable problems: action-class authorization,
consequence ceiling, assurance-cannot-exceed-authority, required level, transaction expiry/replay binding,
independent evidence, correlation, and local policy (which always dominates).

## Machine commerce (SANDBOX)

`MachineEconomyGovernor` binds principal, agent, counterparty, transaction, authority, spending limit, purpose,
effect contract, assurance and evidence for actions PROCURE / QUOTE / PURCHASE / SERVICE_CONTRACT / SUBSCRIPTION /
PAYMENT / RESOURCE_LEASE / COMPUTE_PURCHASE / API_PURCHASE / DIGITAL_SERVICE. Settlement is
`SIMULATED_NO_REAL_RAIL`; **no real financial rail is contacted**.

## Status

`IMPLEMENTED`, `TESTED`, `LIVE` (transaction_assurance stage). Real payment-provider adapters: **NOT IMPLEMENTED**.
