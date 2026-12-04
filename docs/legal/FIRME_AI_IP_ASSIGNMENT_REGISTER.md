# FIRME AI CORPORATION — IP Assignment Register (the "put the code inside the corporation" checklist)

This register tracks the transfer of each asset class from **Vincent Noriega (individually)** to
**FIRME AI CORPORATION, a California corporation** (SOS document/payment No. B20260464845), under the
Technology Assignment Agreement and Exhibit A. The binding step for each row is **execution/transfer**; a technical
placeholder (a manifest, a re-registration) is done where possible, but the signature or account action is the
owner's.

**Code snapshot at assignment:** git HEAD `b3e4e6c441df60c709bafd4dc5527b5f21e234c8` (2026-10-16T17:09:18Z), 1,607 commits.
Generated manifest: `docs/legal/FIRME_AI_IP_ASSIGNMENT_MANIFEST.json` (rebuild with `scripts/legal/build_ip_assignment_manifest.py`).

## A. Software and source code

| Asset | Location | Transfer action | Status |
|---|---|---|---|
| Full git repository (all branches, tags, history) | repo root | Assigned by Agreement; record HEAD + manifest | ☐ |
| Trust Fabric hosted pipeline | `platform-gateway/` | Assigned | ☐ |
| PBFT consensus engine + cluster tooling | `cain/`, `cain45/`, deploy tooling | Assigned | ☐ |
| MCPGate gateway + Helm/K8s packages | `cain/mcp_proxy.py`, `deploy/helm/mcpgate-boundary` | Assigned | ☐ |
| ClawX portal | `clawx/`, `clawx-site/` | Assigned | ☐ |
| Python SDK / CLI SDKs | `cainstudio`, `cain.kernel` | Assigned | ☐ |
| Clean-room / offline verifiers | `cain-*-verify`, `verify_offline.py` | Assigned | ☐ |
| Scripts, tests, TLA+ specs, IaC (Terraform/WireGuard/systemd/Traefik) | repo | Assigned | ☐ |
| Nightly verified git bundles (backups) | Company servers | Confirm Company ownership | ☐ |

## B. Protocols, specifications and documentation
`docs/` (architecture, security, threat models, audits, strategy), the CAIN 7-Moat doctrine, CATCP draft, decision/
evidence/action schemas, E01–E42 evolution records + evidence bundles. → Assigned. ☐

## C. Evidence, proofs and data
Published evidence bundles on the three sites; signed public claims registry; hourly cluster proof chains
(`cain-mr-01`, `cain-mr-02`); test reports; the internal forensic reports in `artifacts/valuation/` (SHA-256 manifest
`CAIN42_VALUATION_FINAL_MANIFEST_v3.json`). → Assigned (excluding customer data, which belongs to customers). ☐

## D. Cryptographic keys and credentials
Decision-record signing key; claims-registry signing key; PBFT replica Ed25519 keys; published
`/.well-known/cain-keys.json` set. → **Transfer privately and ROTATE** (never in a public exhibit). ☐

## E. Domain names and websites
`cainstudio.online`; `mcpgate.online` (+ subdomains); `clawx.click`; site content, logos and `cain-v5` icon set;
registrar account. → Change registrant to **FIRME AI CORPORATION**. ☐

## F. Accounts and services (transfer ownership/billing to the Company)
| Account | Action |
|---|---|
| Vultr (45.76.60.231 atl, 45.76.169.191 lax, 207.246.66.130, 149.28.193.50 sjc) | Move billing to Company |
| Stripe | Change legal entity to FIRME AI CORPORATION + EIN |
| Email (security@, support@ cainstudio.online) | Company-owned |
| Phone 1-844-CAIN420 | Transfer to Company |
| X @CAINSTUDIO1, Facebook 61593047283867, Discord discord.gg/ybTVDZHhv | Company accounts |
| GitHub github.com/Cain-Studio | Company organization |
| Package names `cain-trust`, `cainstudio` (PyPI); [npm] | Register/transfer to Company |

## G. Trademarks and names
**CAIN, CAIN-42, CAIN Studio, CAIN Trust Fabric, MCPGate, ClawX, FIRME AI.** None registered yet. → Consider filing in
the Company's name. ☐

## H. Inventions and patent rights
All inventions conceived before the effective date relating to CAIN (quorum-committed authorization snapshots;
Byzantine mission-integrity goal attenuation; argument-bound quorum-certified offline receipts; boundary-revocation
linearization; and the families in `docs/ip/`). The right to file applications, including provisionals. None filed
yet. → Assigned; **file PP-03 first** after a prior-art search. ☐

## I. Excluded
Third-party OSS (FastAPI, `cryptography`, OPA, Z3, etc.) stays under its own licenses; the Assignor's general
skills/knowledge are not assigned. ☐

## J. People
Every contributor other than the founder must sign the PIIA (`FIRME_AI_PIIA_TEMPLATE.md`). ☐

---

**Evidence of assignment, once executed:** signed Technology Assignment Agreement + Exhibit A; board resolution; § 1.351-3
statement; Founder Stock Purchase Agreement; cap table / stock ledger; any § 83(b) election copy; completed
domain/account transfer confirmations (`FIRME_AI_ASSET_TRANSFER_LETTERS.md`); this register; the generated manifest.
*Not legal advice. Signatures and account actions are the owner's to perform.*
