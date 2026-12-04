# CAIN42 — ATLAS Competitive Forensics (Prompt 15)

Classes: **CONFIRMED / PARTIAL / UNKNOWN / COMPARABLE / DIFFERENTIATED.** This table does **not** assert what any
competitor lacks. Competitor cells are **UNKNOWN** unless verified in this project. 2026 landscape is from public
sources (A2A, MCP 2026-07-28, Microsoft Agent Governance Toolkit, AgentBound arXiv 2606.30970, Watchlight Agent
Runtime Governance, FIDO agentic-authentication WG, Mastercard Agent Pay / Verifiable Intent, Google AP2, Tenuo
attenuating authorization tokens, SPIFFE/WIMSE, observability). No competitor code was inspected.

| System / class | What it solves | What it does not solve (for cross-org agent trust) | CAIN ATLAS relation |
|---|---|---|---|
| A2A | agent discovery + messaging + Agent Cards | per-transaction, evidence-based, continuous cross-org assurance; independence | INTEGRATE (ATLAS carries/ enforces assurance over A2A) |
| MCP (2026-07-28) | tool invocation; optional OAuth resource server | transaction-scoped federated assurance; evidence independence | INTEGRATE (ATLAS enforces at the MCP boundary) |
| Agent Passport projects | portable identity/capability documents | current assurance, evidence independence, negotiation, revocation propagation | OVERLAP on identity; DIFFERENTIATED on transaction-scoped continuous assurance |
| NVIDIA OpenShell / Open Agent Safety | sandboxing / safety runtime | cross-organization assurance exchange and local-policy-dominant decisions | COMPLEMENT (different layer) |
| OAuth / SPIFFE / WIMSE | identity, workload identity, delegation | assurance evidence, independence, transaction-scoped trust, continuous reauthorization | INTEGRATE (identity under ATLAS) |
| Capability tokens / attenuating tokens (Tenuo 2026) | bounded delegation | federated evidence, effect verification, local-policy dominance | OVERLAP on delegation; DIFFERENTIATED on federation |
| Verifiable credentials | signed claims / selective disclosure | transaction-scoped assurance, independence graph, controlled machine economy | OVERLAP on signatures; DIFFERENTIATED on assurance composition |
| Agent reputation systems | trust/reputation signals | evidence-only derivation; reputation cannot grant authority | DIFFERENTIATED (evidence-based, rejects self-report) |
| Agent security gateways / observability | scanning / monitoring / audit | transaction-scoped federated assurance; authority-preserving federation | COMPLEMENT |
| Agentic commerce (Mastercard/Google/Visa 2026) | payment authorization, spend caps | general agent assurance beyond payments; evidence independence; revocation propagation | OVERLAP on transaction auth; DIFFERENTIATED on general assurance |

## What CAIN-42 owns conceptually (claim, not verified comparison)

The defensible differentiation is **TRANSACTION-SCOPED, CONTINUOUS, EVIDENCE-BASED, CROSS-ORGANIZATION AUTONOMOUS
ASSURANCE** unified in one restriction-only fabric. CAIN does **not** claim to own generic identity, authorization,
signatures, passports or audit logs.

## Rule

Never write "competitor does not have X" without verification. Nothing here is verified against a competitor's
source.
