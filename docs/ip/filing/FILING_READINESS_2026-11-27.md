# Filing Readiness — 7 Provisional Applications
**Date:** 27 November 2026 · **Status:** DRAFTED, NOT FILED · **Not legal advice.**

## What is ready

| Packet | Title | Files |
|---|---|---|
| PP-01 | Quorum-committed authorization snapshots | spec + drawings PDF |
| PP-02 | Monotonic goal-attenuation lattice | spec + drawings PDF |
| PP-03 | Byzantine-replicated programmable governance | spec + drawings PDF |
| PP-04 | Quorum-authorized kernel execution | spec + drawings PDF |
| **PP-05** | **Governed shared-memory fabric with an authority firewall** | **spec + drawings PDF** |
| **PP-06** | **Numbered, single-use receipts with shared nonce ledger and revocation lift** | **spec + drawings PDF** |
| **PP-07** | **Byzantine collective correctness, common-mode detection and repair** | **spec + drawings PDF** |

Each packet is in `docs/ip/filing/PP-0X/`:
- `SPECIFICATION.md` — field, background, summary, drawings description, detailed description with reference implementation, example claims, abstract, known prior art.
- `PP-0X_specification.pdf` — 9 pages, numbered paragraphs.
- `PP-0X_drawings.pdf` — 8 figures.
- The manifest with byte counts and SHA-256 hashes is `docs/ip/filing/FILING_MANIFEST.json`.

## What is missing before filing

1. **Inventor name(s).** Replace every `[FOUNDER FULL LEGAL NAME]` placeholder. Name every actual co-inventor; do not omit a contributor.
2. **Applicant/assignee decision.** File as the inventor(s) and assign to **FIRME AI CORPORATION**, or file in the company’s name after the IP assignment is executed and counsel agrees. The assignment register is still unchecked.
3. **Prior-art search.** At minimum: Microsoft Agent Control Specification, Agent Governance Toolkit, MCP Security Gateway; MCP 2026-07-28; OAuth transaction tokens; macaroons/biscuits; SPIFFE/SPIRE; PBFT/BFT quorum systems; SCITT/RFC 6962/Rekor; PCAA; SAGA; Mem0/Zep/Letta; secure deletion; ABAC; active learning/version spaces.
4. **Attorney review.** The claims are a starting point, not a final form. Check §101 (abstract idea), §103 (obviousness), claim differentiation, and the sufficiency of the disclosure.
5. **Micro-entity certification.** Confirm income ≤ $262,380 (2026-09-15 threshold), ≤5 prior US non-provisionals, and no disqualifying assignment. Use PTO/SB/15A. Verify on the day.
6. **Figures review.** The drawings are generated from `figures_pp0X.json`; a human should check reference numerals and that every claim element has a figure or description.
7. **Filing receipt folder.** `docs/ip/filing/RECEIPTS/` is empty. Save each receipt there and to email.

## Filing order and fees

1. **PP-03 first** — only its name was published, so foreign rights may still be available.
2. **PP-01, PP-02, PP-04** — US grace deadlines ~Sep/Oct 2027; foreign rights likely lost.
3. **PP-05 (memory), PP-06 (receipt/JIT), PP-07 (Byzantine collective)** — the new core.

At micro-entity rates: **7 × $65 = $455** in USPTO government fees. Small entity $130 → $910; large $325 → $2,275. This does **not** include attorney review ($2k–$7k per application), prior-art search ($2k–$5k per family), drawings ($200–$800), non-provisionals within 12 months ($10k–$20k each), PCT/foreign, or maintenance.

## Convert only the strongest

Do not convert all seven. Choose 2–3 after the first customer/audit/prior-art results. The candidates for conversion:
- **PP-06 (receipt/JIT/lift)** — the commercial “receipt” and the clearest product claim.
- **PP-05 (memory)** — the “one memory” pillar.
- **PP-07 (Byzantine collective)** — the scientific core, but the most §101-sensitive.
- PP-03 — the strongest formal/governance claim, if foreign rights are preserved.

## Honesty invariants

- Nothing has been filed. “Patent pending” may be used **only** after a filing receipt exists.
- Never write “patented.”
- A provisional is a 12-month priority placeholder, not a patent.
- No customer, third-party audit, certification or partnership is claimed.
- **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**
- The patent covers the mechanism, not a claim of intelligence.
