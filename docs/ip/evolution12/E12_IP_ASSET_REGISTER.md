# CAIN-42 Evolution 12: IP Asset Register and Reproduction Cost

**Date:** 2026-10-04 · **Status:** engineering analysis, not legal advice and not a valuation.
Every "patent candidate" below is a topic to bring to professional IP counsel. None is a conclusion about
patentability. Prior art has not been searched.

## 1. Asset register

Columns:
- **Depth:** I = implemented + tested, L = live in production, D = designed or documented only.
- **Reproduction:** effort for a competent team that has read the public docs and bundles. It assumes current
  AI-assisted tooling, because this code was itself written with AI assistance in days, not quarters. That is the
  single largest reason the estimates below are modest.

| # | Asset | Novel mechanism (as built) | Depth | Depends on | Reproduction | Trade secret | Patent candidate (counsel to assess) | Standards / licensing |
|---|---|---|---|---|---|---|---|---|
| 1 | Governance IR envelope | E8 IR plus provenance, lifecycle, fixed "constrains only" authority semantics and a semantic digest that ignores names and lineage | I | E8 IR | days | low | weak | part of an interchange profile |
| 2 | Semantic compiler (adapters into CAIN source) | external formats translate **into source**, never into IR, so one type system and one optimizer check every input | I | E8 | 1–2 weeks | low | weak–moderate (translation through a single typed source language with authority-type rejection) | adapter SDK |
| 3 | Authority-monotonicity check for translations | structural 8-class diff cross-checked against an independent ≤ relation, **plus** a differential against a reference semantics of the source language on a boundary corpus | I | E8 `ir_leq`, `fabric_admits` | 2–3 weeks | moderate (corpus construction, boundary cases) | moderate: "dual-judgment translation acceptance, where disagreement of the structural and order-theoretic judgments yields UNKNOWN" | conformance profile |
| 4 | Semantic diff (8 classes, translation vs change modes) | blocking rules differ by intent: a translation may not loosen anything, while an operator change may loosen with review | I | E8, E9 lattice | 1 week | low | weak | yes |
| 5 | Universal adapter interface | per-operation and per-construct SUPPORTED / PARTIAL / UNSUPPORTED declarations; an unsupported construct means no package at all | I (3 adapters) | — | days | low | weak | yes: the most standardizable piece |
| 6 | Governability manifest | derived from fabric constants; closed schema; metadata that tries to carry authority is refused | I | fabric | days | low | weak | yes |
| 7 | Conformance engine on the real fabric | 26 vectors in 19 categories drive real RIG, products and E8 in a throw-away directory; outcomes are normalized so digests are deterministic; NOT_IMPLEMENTED is never PASS | I | E1–E10 | 3–4 weeks (vectors need the fabric) | moderate (which races to test: revoke between decision and E8, environment swap before E8) | weak–moderate | **the strongest licensing / standards candidate**: "run this suite to claim CAIN-conformant" |
| 8 | Differential governance (result vs result, model A/B) | a denial turning into an ALLOW between two runs is an AUTHORITY_EXPANSION that blocks | I | E4 | 1 week | low | weak | CI product |
| 9 | Coverage map | static route scan with a rule table; an unknown write route is UNKNOWN; shows where governance terminates | I | gateway | days | low | none | — |
| 10 | Execution binding verification | receipt → binding → fingerprint → `gov_ir` annotation → recompiled package → term equality | I | E2 binding, E8, E9 | 1–2 weeks | low | moderate (binding a committed execution to a recompilable governance artifact through a signed digest chain) | auditor product |
| 11 | Clean-room verification (5 verifiers) | independent re-implementations, tested to import nothing from CAIN | I | — | 2–3 weeks for all 5 | low | none | yes |
| 12 | Governance ABI | the existing schemas and domains written down | D (doc) | all | days | none | none | yes |
| 13 | Failure corpus (E1–E12 findings) | real defects with regression tests: OpenShell newline bypass, E9-F1..F7, E10 G3, E12-F1..F3 | I | — | not reproducible by reading code; must be rediscovered | **moderate–high** | none | data asset |
| 14 | Conformance corpus | the 26 vectors with expected outcomes | I | — | weeks | moderate | none | yes |
| 15 | Compiler test corpus (E8 98, E9 90, E12 110+30 tests) | adversarial parse, type and translation cases | I | — | weeks | moderate | none | — |
| 16 | Protocol translation corpus | **HTTP/JSON only**; MCP, A2A, gRPC, WebSocket and events are NOT_IMPLEMENTED | partial | — | — | — | — | — |
| 17 | Enterprise connector framework | **not built.** Only the manifest-ingestion guard exists (connectors cannot carry authority) | D | — | — | — | — | — |

## 2. What is genuinely hard to reproduce, and what is ordinary

**Hard: requires the whole stack, plus the failures found along the way.**
- The **cross-cutting invariants**. RIG grants, packages only constrain, decide() and E8 both re-derive the same
  digests, revocation is sticky across rollback, replication and DB edits, and every translation is checked
  differentially. Each piece is ordinary. Making them agree across 12 evolutions without a hole is not. The record
  shows holes were found repeatedly (E12-F1 crossed E9 and the old direct routes).
- The **failure corpus**. Every entry is a real bypass or inconsistency, found by running the system.
- **Race vectors at the commit boundary**: authority or environment changes between the decision and E8.

**Ordinary: a competent team would build these quickly.**
- Canonical JSON, Ed25519 signing, hash chains, SQLite stores.
- The adapter interface, manifest, coverage scanner and CLI.
- The IAM-subset translator itself. Knowing **which IAM constructs cannot be represented without widening** is the
  valuable part, and it is now public in this document.

## 3. Reproduction cost (Phase 27/28)

### 3.1 What exists, measured

| | Lines |
|---|---|
| Governance modules E1–E12 (fabric, keys, quorum, forecast, differential, learning, assurance, compiler, lattice, package runtime, attestation, store integrity, attestation runtime, E12 ×2) | ≈ 12,800 |
| Products (RIG, OpenShell, MemVault, SCITT) | ≈ 2,400 |
| Clean-room verifiers (5) and the SDK conformance suite | ≈ 2,400 |
| **Production total** | **≈ 17,400** |
| Tests in the governance regression set | 2,384 collected (see the final report for pass/fail) |

### 3.2 Team and rates

The team is a security engineer, a distributed-systems engineer, a cryptography-literate backend engineer, a
compiler/PL engineer, a QA/security researcher, part-time SRE and a technical writer. Fully loaded cost is
$15k–$20k per engineer-month (US). Productivity is stated for security-critical code with tests and verifiers, in
two modes:
- **traditional**: 300–500 production lines per engineer-month, including tests
- **AI-assisted**: 3–5× faster on code, about the same on design, debugging and verification

| Horizon | What a 4–5 person team can reproduce | Traditional | AI-assisted |
|---|---|---|---|
| 3 months | contract fabric, RIG binding, receipts, a clean-room verifier, a compiler subset. **Not** the failure corpus | ~40% | ~85% of code; ~30% of hardening |
| 6 months | all of the code in §3.1 and most tests; E8 binding with live re-derivation | ~75% | code ≈ 100%; hardening ~60% |
| 12 months | code + hardening + a multi-host deployment + their own failure corpus | ~100% code | parity on code; operations still behind |
| 18–24 months | operational maturity, real customers, production evidence over time | — | — |

### 3.3 Cost by layer (E7–E12 plus the E1–E6 base they need)

| Layer | Low | Base | High | Note |
|---|---|---|---|---|
| Code reproduction | $90k | $180k | $450k | low = AI-assisted, 3 engineers × 2 months; high = traditional, 4.5 × 6 months |
| Productionization (deploy, multi-host, keys, SRE) | $40k | $90k | $180k | blue/green exists; multi-host and external key management do not |
| Evidence (bundles, attestations, verifiers, 3 sites) | $15k | $35k | $70k | |
| Customer integration | $0 | $0 | $0 | **there is none to reproduce**: no customer runs this |
| Operational maturity | $0 | $0 | $0 | **none exists yet**: E9 is not deployed and E12 is library-only |
| Accumulated failure knowledge | $20k | $60k | $150k | rediscovering ~25 real defects; the high end assumes a red-team engagement |
| **Total replacement** | **$165k** | **$365k** | **$850k** | consistent with the 2026-10-02 independent estimate ($250k / $450k / $800k) |

**E12's own increment** (≈ 2,400 production lines + 140 tests + 5 docs): $20k / $45k / $90k.

### 3.4 Million-dollar test (Phase 28)

*"What would a competent organization actually spend to reproduce the demonstrated E7–E12 capabilities from public
documentation and observable behavior?"*

**Base case: about $0.37M. Range $0.17M–$0.85M.** The high case is reached only under traditional (non-AI)
development with a red-team budget. **A $1M+ replacement cost is not supported today.** The missing ingredients are
not more code. They are:
1. operating evidence over time (months of production decisions, incidents and recoveries)
2. at least one external integration (an MCPGate customer on PROTECTED, or a third-party runtime passing the
   conformance suite)
3. multi-host fault independence for the registry and the cluster
4. an external trust root and an independent reproduction of the evidence (E11)

These are the items that turn a reproducible codebase into a costly-to-replace asset. Code volume does not.
