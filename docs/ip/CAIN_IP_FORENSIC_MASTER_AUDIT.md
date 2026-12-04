# CAIN-42 IP Forensic Master Audit: IP Evolution 1 of 42

**Date:** 2026-10-04 · **Author:** Claude session -e3 · **Method:**
* repository measurement: `scripts/build_ip_graph.py` (AST, git and test imports)
* prior audits, cited and not redone: `docs/valuation/` and `docs/audits/value-2026-10-02/`, both 2026-10-02
* two web searches for prior art
* one real implementation: the Governance Contract Fabric

> **Scope note.** The prompt asks for analysis and integration across all 20 Frontier products. On the same day
> (2026-10-04) the owner decided that for 30 days the work covers **only RIG, OpenShell, SCITT and MemVault**, with
> income as the goal (`docs/strategy/FOUR-PRODUCT-30-DAY-PLAN.md`: "New products, new evolutions or mega-prompts: we
> will not do"). This audit reconciles the two:
> * the forensic inventory covers everything;
> * the implementation binds only those four products;
> * the roadmap marks which evolutions fit inside the 30-day window.
>
> If the owner wants the other 16 integrated now, that is a one-line decision for them, not for this session.

Section map (each section below stands in for one of the deliverable files the prompt named):

| § | Prompt deliverable |
|---|---|
| 1 | inventory |
| 2 | LOC vs. strong metrics |
| 3 | `CAIN_FRONTIER20_IP_MATRIX` |
| 4 | `CAIN_ENGINEERING_EFFORT_MODEL` and `CAIN_REPRODUCTION_COST_MODEL`, including the five-engineer model |
| 5 | value model summary (full model in `CAIN_IP_VALUE_MODEL.md` / `.json`) |
| 6 | real, weak, hidden and compositional IP |
| 7 | `CAIN_PATENT_CANDIDATE_MAP` |
| 8 | `CAIN_TRADE_SECRET_CANDIDATES` |
| 9 | `CAIN_COMPETITIVE_IP_MATRIX` |
| 10 | `CAIN_FIRST_MOVER_MAP` (42 rows) |
| 11 | architecture moat decomposition |
| 12 | final reproduction test |
| 13 | investor-relevant analysis |

## 1. What exists (measured 2026-10-04)

| Measure | Value | Note |
|---|---|---|
| Tracked Python | 1,132,400 lines, ~2,900 files | Weak metric. The 10-02 audit found 26% duplicated (the `cain/substrate` mirror) and 220 of 490 gateway modules unreachable. |
| Untracked Python | 57 files | Code the live gateway may run that git does not hold |
| Commits | 705 since 2026-09-12 | 626 (89%) carry a Claude co-author line |
| Test files / test functions | 465 / 4,882 (before this evolution) | Parametrization expands these |
| Frontier 20 modules | 20 modules, 5,289 non-blank lines | see §3 |
| The four focus products | 2,024 lines, ~529 test functions in 16 files | RIG 508 · OpenShell 606 · MemVault 467 · SCITT 443 |
| The other 16 products | about 150–290 lines each (3,265 total) | 11–24 test functions each, mostly one smoke file per product |
| PBFT cluster | 4 replicas on 1 VPS, plus a multi-region cluster (cain-mr-02, 4 hosts in 4 regions) | see deploy records |
| **New in Evolution 1** | fabric 1,295 lines · clean-room verifier ~330 · bench, graph and bundle tools · 985 test cases | `cain_governance_contract.py` |

The machine-readable graph is `docs/ip/CAIN_IP_GRAPH.json` (product → module → class, with imports, primitives and
tests). A human summary is in `CAIN_IP_GRAPH.md`.

## 2. LOC is weak; stronger metrics

| Metric | Before E1 | After E1 | How counted |
|---|---|---|---|
| Frontier non-blank LOC | 5,289 | 6,584 (+fabric) | build_ip_graph |
| Products with an evidence-grade rebuild (v3, tests, offline verifier where relevant) | 4 (RIG, SCITT, OpenShell, MemVault) + zk + Hardware Sentry partial | same | git log |
| Shared primitives used by ≥2 Frontier products | 1 (`cain_secret_material`) | 2 (+ the contract fabric binding 4) | import edges |
| Cross-product binding edges | 0 | 4 | graph `binds` |
| Machine-checked invariants for the shared layer | 0 | 12 (INV-C01..C12) | bundle INVARIANTS.json |
| Attack classes tested against the shared layer | 0 | 23 | bundle ATTACKS.json |
| Independent (zero-import) verifiers | 1 (SCITT offline) | 2 | scripts/ |
| Differential runtime-vs-clean-room cases | 0 | ~610 | test_governance_contract_cleanroom.py |
| Signature purposes with domain separation | — | 5 | spec §CRYPTOGRAPHY |
| Reason codes the decision function can emit | — | 22 fixed codes + `STATE_<state>` and `CONDITION_<op>` families | decide() |

## 3. Frontier 20 IP matrix

Effort is in senior-engineer hours to reproduce **the implementation as it exists**, not the marketing description.
Columns: arch = architecture, impl = implementation, sec = security, ver = verification, ops = DevOps/ops.

| Product | Status (truth label) | LOC | Arch | Impl | Sec | Test | Ver | Ops | Total h (cons / real / high) | Generic or CAIN-specific | IP note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RIG | TESTED + DEPLOYED | 508 | 16 | 40 | 24 | 30 | 8 | 4 | 90 / 120 / 200 | generic pattern (SPIFFE-like ids, PoP tokens) | attenuation check across the whole ancestry + cascading revocation + hash-chained audit: solid, known ideas |
| SCITT | TESTED + DEPLOYED | 443 | 16 | 40 | 16 | 30 | 16 | 4 | 90 / 125 / 200 | standard (RFC 9162 / SCITT-style) | correct CT-style log and offline verifier; reproducible from RFCs |
| OpenShell | TESTED + DEPLOYED | 606 | 16 | 50 | 40 | 30 | 4 | 8 | 110 / 150 / 260 | generic sandbox (rlimits, uid drop, no_new_privs) | value lies in the hard-won vetting rules; no seccomp or namespaces yet |
| MemVault | TESTED | 467 | 16 | 40 | 24 | 30 | 16 | 4 | 100 / 130 / 220 | partly CAIN-specific (provenance + quarantine + authority-claim flag) | the measured detector (61.7% recall on the held-out set) is the honest asset; detection is not a moat |
| zkAgent | TESTED + DEPLOYED | 399 | 24 | 40 | 24 | 16 | 16 | 2 | 100 / 140 / 260 | textbook (Pedersen + CDS range proofs) | needs crypto expertise; prior art is abundant |
| Hardware Sentry | TESTED; HARDWARE-DEPENDENT | 273 | 8 | 24 | 16 | 12 | 4 | 4 | 50 / 70 / 120 | generic | real QC check; no hardware attestation |
| VIGIL | IMPLEMENTED | 290 | 8 | 24 | 4 | 8 | 0 | 2 | 30 / 50 / 90 | generic | not re-audited |
| Digital Twin, Exploit Shield, Epistemic Quorum, Steganography, PCC, Fast-Forward, Cartel, PolicyForge, PathCorrection | IMPLEMENTED (not re-audited) | 156–208 each | 4–8 | 12–24 | 2–8 | 6 | 0 | 2 | 25 / 40 / 80 each | generic, thin | thin engines around one idea each; a competent engineer reproduces each in about a week |
| LatentGuard, SwarmGossip | SIMULATED | 151 / 146 | 4 | 12 | 2 | 6 | 0 | 0 | 20 / 30 / 60 | — | synthetic vectors / no network |
| CXL-Sentry, CPAG (Actuation) | EMULATED; HARDWARE-DEPENDENT | 155 / 161 | 4 | 12 | 2 | 6 | 0 | 0 | 20 / 30 / 60 | — | no device or bus; label honestly |
| **Contract Fabric (E1)** | TESTED + REPRODUCIBLE, not deployed | 1,295 | 24 | 70 | 40 | 60 | 40 | 0 | **180 / 260 / 400** | CAIN-specific composition of known parts | see §6 |

Frontier 20 + E1 totals: about **1,550 / 2,200 / 3,700 senior hours**, or **$190k / $310k / $560k** at a loaded $120–150/h.

**Replacement cost is not value.**

## 4. Effort, reproduction cost, and the five-engineer model

**Envelope:** 5 senior engineers × 18 months × ~125 productive hours per month ≈ **11,250 hours**.

The prior 10-02 estimate for the whole platform was $250k / $450k / $800k, about 2,000–6,000 hours. The Frontier 20
and E1 together come to about 1,550–3,700 hours. CAIN-42 sits well **inside** the envelope.

| Window (5 seniors, from public docs + this snapshot) | What they would have |
|---|---|
| 0–3 months | All 16 thin Frontier products, plus RIG/SCITT/OpenShell-equivalents built from RFCs and standard sandboxing, plus a contract layer like E1 |
| 3–6 months | MemVault-grade detection with a measured benchmark, the zk range proofs, the gateway and tenancy, the PBFT replicas on a few hosts, and the evidence-bundle and offline-verifier format |
| 6–9 months | The multi-region cluster with WireGuard, fault-injection bundles, and an accumulated test corpus comparable to today's |
| 9–12 months | The **accumulated evidence history** (soak runs, hourly proofs, published bundles since 2026-09-21). This cannot be back-dated; it can only be matched forward in time |
| 12–18+ months | Nothing extra is needed for parity. Customers, integrations and conformance adoption (none exist yet) would be the only things not reproducible by time alone |

Reproduction difficulty, by bucket:

| Bucket | What falls in it |
|---|---|
| Rebuildable | everything in the Frontier 20 and E1 |
| Difficult | the decisions behind the code: dozens of fail-open and confused-deputy bugs found and fixed in audits (memory index 2026-09-15..10-04). A rebuild team would rediscover them one by one |
| Very difficult | correct PBFT with view change, WAL replay and seq-gap handling (22 defects fixed 09-23), and the zk proofs. These need specialists, not research |
| Extremely difficult | none of the code. Only the time-stamped evidence history |
| Non-trivial moat | the integration: one decision path that is quorum-certified, argument-bound, signed and offline-verifiable, plus four products now bound by one contract format. Each part is known; together they take time |

**Major bottlenecks for a rebuild team:**
1. Rediscovering the fail-open edge cases.
2. Distributed consensus correctness.
3. Evidence history.
4. Nothing else of substance.

## 5. Value model summary

Full model in `CAIN_IP_VALUE_MODEL.md`. Headline figures:

| Measure | Value |
|---|---|
| Engineering replacement cost, whole ecosystem | $250k / $450k / $800k (10-02, unchanged in method) |
| Evolution 1 adds | +$20k / +$35k / +$60k of replacement cost (180–400 senior hours) |
| Technical asset value, whole ecosystem | $50k / $175k / $500k (10-02) |
| Evolution 1 effect on asset value | **barely moves it: +$5k to +$30k** |
| Revenue | $96 lifetime, 1 subscriber (owner's 09-27 report). Commercial-platform and acquisition values cannot be derived from code. |
| Company valuation | not inferable from the code (see the 10-02 team-dependent ranges) |

Why the asset value barely moves: E1 is good engineering on known ideas, it is not deployed, and it has no users.
Its value is **leverage**:
* one format and one verifier for four products;
* the basis for a pilot story: "every agent action under a signed contract an auditor can replay".

## 6. Real, weak, hidden and compositional IP

**Strongest genuine IP (implementation plus evidence):**
1. **Argument-bound, signed, offline-verifiable governance decisions.** This spans the hosted decision path, the E8
   authorization, and now contract decision receipts with a pure replay function and a zero-import verifier that
   agrees on 400 mutated decisions.
2. **Fail-closed boundary know-how:** the audit-found bug corpus behind RIG v3, OpenShell vetting, the guard
   default-deny, and the capability-token forgery fix.
3. **Evidence infrastructure:** bundles, publisher key, RFC 9162 SCITT log, hourly proofs, multi-region fault bundles.

**Weak IP (an implementation of well-known ideas):**
* the 16 thin Frontier engines;
* the SPIFFE-format naming;
* the hashing "embedding" in MemVault;
* simulated or emulated products (LatentGuard, SwarmGossip, CXL, Actuation).

**Hidden IP (useful, not named as a product):**
* `cain_secret_material`: race-safe per-deployment key creation, shared by 15+ engines.
* `cain_frontier_tenancy`: per-tenant engine isolation with "unknown never becomes shared".
* The attenuation check in RIG: `_scope_within` correctly treats `/data*` as not inside `/data`.
* The publisher's refuse-if-uncommitted attestation rule.
* E1's diff-gated consent carry-forward (§7, candidate 3).

**Compositional IP (the prompt's question, answered with evidence):**
* *Identity + Authority + Policy + Risk + Evidence + Execution* is now one object, for four products. This is
  materially stronger than the parts: each part is copyable in days, while the composition needs consistent semantics
  across all of them (the 12 invariants and the cross-product attacks). The composition is still an integration of
  known primitives.
* *Memory + Epistemic + Decision* and *Agentic Internet + Contracts + Transactions*: **not built** to a level that
  supports a compositional claim.

## 7. Patent candidate map: CANDIDATE FOR PROFESSIONAL IP COUNSEL REVIEW (no patentability determination)

| # | Mechanism | Where | Prior-art risk | Note |
|---|---|---|---|---|
| 1 | A governance decision computed as a pure function of a recorded input vector (authority snapshot, policy and environment digests, nonce-use bit, clock). The decision receipt is committed atomically with the decision, and a separate outcome receipt follows execution; replay re-derives decision and reason | `decide`, `invoke`, `replay_record` | HIGH (deterministic replay and audit logs are old; Mandato chains signed mandates) | the narrow novelty, if any, is the decision/outcome split plus the explicit nondeterminism list |
| 2 | A contract fingerprint built as a hash over a map of domain-separated **section** digests, used to classify amendments by section into authority/security/execution materiality | `section_digests`, `diff_contracts` | HIGH (Merkle-ized documents, SD-JWT digests) | combination with materiality classes is the candidate |
| 3 | **Consent carry-forward:** a successor contract may be activated with the predecessor's subject signature only if a deterministic diff proves the change is non-material. Activation atomically supersedes the predecessor and is refused if the predecessor is no longer live | `activate` | MEDIUM-HIGH | the most distinctive E1 mechanism found; verify against GNAP/UMA amendment flows |
| 4 | Binding the **product's own policy digest and the runtime environment digest** into the contract, so that policy drift or environment change after authorization denies execution | `authority_covers`, `decide` | MEDIUM-HIGH | similar to attestation-bound tokens |
| 5 | Quorum-certified, argument-bound decision certificates (pre-E1, PBFT path) | gateway decision path | MEDIUM | already in earlier memory; strongest CAIN-specific candidate overall |
| 6 | Risk-class floor: the declared risk class is checked against a deterministic contract risk score, and the class gates the structural requirements (pinned request, single-use, window) | `validate_body` | HIGH | simple; unlikely to be protectable alone |

Recommendation: candidates **5, 3 and 1**, in that order, are worth a provisional-filing discussion with counsel
before any public technical blog post about them. Publishing the spec counts as a public disclosure.

## 8. Trade-secret candidates

* The fail-open bug corpus and the audit playbooks (memory index, `docs/audits/`).
* MemVault classifier training data and thresholds.
* The OpenShell vetting rules and their reasons.
* PBFT defect history.
* Operational runbooks for the multi-region cluster.

Per the owner's code-stays-secret directive, the implementation stays private. Public verification rests on
specifications, verifiers and signed evidence.

## 9. Competitive IP matrix

Sources: 2026-10-01 verified vendor pages (memory) and 2026-10-04 searches.

| Capability | CAIN (truth label) | Who else (public material) | Assessment |
|---|---|---|---|
| Pre-execution allow/deny for agent tool calls | DEPLOYED | Zenity Runtime Boundaries, Noma, Check Point (Lakera), Prisma AIRS, Kong AI Gateway | **commodity**; not a differentiator |
| Agent identity and delegated credentials | DEPLOYED (RIG v3) | Microsoft Entra Agent ID, AIP (arXiv 2603.24775), IETF Transaction Tokens for Agents, attenuating agent tokens draft | crowded; standards are forming. CAIN should align, not compete |
| Signed mandates bound to agent actions with chained audit | TESTED (E1) | **AP2** Intent/Cart/Payment mandates (W3C VC), **Mandato** (arXiv 2608.14074), Runtime Authorization (arXiv 2609.14744) | **close prior art**; CAIN is not first |
| Transparency log for agent evidence | DEPLOYED (SCITT v3) | IETF SCITT, Sigstore/Rekor | standard; good hygiene, no moat |
| Memory and RAG poisoning defense | TESTED | Lakera, Prompt Security, many open-source detectors | crowded; measured recall is honest but not leading |
| Offline verification of governance decisions with published keys + zero-import verifier | TESTED / DEPLOYED | not described in public material found as of 2026-10-04 | **possible differentiator**, unproven absence |
| Quorum-certified decisions (BFT) | DEPLOYED (cluster) | not described in public material found | **possible differentiator**, costly in latency |

"First mover" is **defensible** only as: "an agent-governance decision path whose decisions are quorum-certified and
offline-verifiable with a public clean-room verifier, as of 2026-10-04, to our knowledge". Saying "first" about agent
identity, mandates, sandboxes or memory defense would be hype.

## 10. First-mover opportunity map

Scores are 1–5 judgments. **Readiness** and **Evidence** reflect this repository. Column abbreviations:
Nov = novelty, Diff = technical difficulty, Need = market need, Dens = competitive density (5 = empty field),
Ready = implementation readiness, Evid = evidence strength, IP = IP potential. ★ = inside the 30-day four-product focus.

| # | Opportunity | Nov | Diff | Need | Dens | Ready | Evid | IP |
|---|---|---|---|---|---|---|---|---|
| 1 ★ | Auditor-replayable agent action receipts (contract + decision + outcome) as a pilot deliverable | 3 | 3 | 4 | 3 | 4 | 4 | 3 |
| 2 ★ | Public clean-room verifiers for every evidence type | 3 | 2 | 3 | 4 | 4 | 4 | 2 |
| 3 ★ | Contract-gated MCP tool calls (MCPGate consumes contracts) | 3 | 3 | 5 | 2 | 3 | 2 | 3 |
| 4 ★ | Map contracts onto IETF transaction tokens and attenuating tokens (interop, not competition) | 2 | 3 | 4 | 3 | 3 | 1 | 2 |
| 5 ★ | AP2 mandate ↔ CAIN contract bridge for agent commerce | 3 | 3 | 4 | 3 | 2 | 1 | 3 |
| 6 | Quorum-issued contracts (PBFT certifies AUTHORIZE) | 4 | 4 | 3 | 5 | 3 | 3 | 4 |
| 7 | Conformance suite for "governed agent action" (AARM-aligned) that others can run | 3 | 3 | 4 | 4 | 2 | 2 | 3 |
| 8 ★ | Evidence-backed MemVault benchmark publication (honest recall numbers) | 2 | 2 | 4 | 3 | 4 | 4 | 1 |
| 9 | Policy-drift-aware authorization (deny on post-approval policy change) | 3 | 2 | 3 | 4 | 4 | 4 | 3 |
| 10 | Consent carry-forward for non-material amendments | 4 | 2 | 3 | 4 | 4 | 4 | 3 |
| 11 | Hardware-backed authority key (TPM / Nitro) for contract issuance | 2 | 3 | 4 | 3 | 1 | 0 | 2 |
| 12 | Key transparency for CAIN signing keys | 2 | 3 | 3 | 3 | 2 | 1 | 2 |
| 13 | COSE/CBOR encoding of contracts and receipts | 1 | 2 | 3 | 3 | 2 | 0 | 1 |
| 14 | Effect reconciliation (outcome receipts checked against observed side effects) | 4 | 4 | 4 | 4 | 1 | 0 | 4 |
| 15 | Cross-tenant contract federation (B2B agent trust) | 4 | 4 | 3 | 4 | 1 | 0 | 3 |
| 16 | Contract templates per vertical (finance and health tool policies) | 2 | 2 | 4 | 3 | 2 | 0 | 2 |
| 17 | Agent-session contracts for computer-use agents | 3 | 3 | 4 | 3 | 1 | 0 | 2 |
| 18 | Revocation latency SLO with evidence | 3 | 3 | 4 | 4 | 2 | 1 | 2 |
| 19 | Delegation-chain visualizer from RIG + contracts | 1 | 1 | 3 | 3 | 3 | 1 | 1 |
| 20 | Contract-aware SIEM export (Sentinel/Datadog already exist) | 1 | 1 | 4 | 2 | 3 | 1 | 1 |
| 21 | Replayable incident forensics ("why was this allowed?") | 3 | 2 | 5 | 3 | 3 | 3 | 2 |
| 22 | Per-argument risk scoring calibrated on real traces | 3 | 4 | 4 | 3 | 1 | 0 | 2 |
| 23 | Memory provenance contracts (who may write which trust level) | 3 | 3 | 4 | 3 | 3 | 2 | 2 |
| 24 | Sandboxed exec with seccomp + namespaces under contract | 2 | 3 | 4 | 2 | 2 | 1 | 1 |
| 25 | Evidence retention and WORM export bound to contracts | 2 | 2 | 4 | 3 | 2 | 1 | 1 |
| 26 | SCITT witness cosigning across the multi-region cluster | 3 | 3 | 3 | 4 | 2 | 1 | 2 |
| 27 | Agent-to-agent contract handoff (A2A) | 3 | 4 | 3 | 3 | 1 | 0 | 3 |
| 28 | Budget and spend limits inside contracts | 2 | 2 | 4 | 3 | 2 | 0 | 1 |
| 29 | Human approval step as a contract state (dual control) | 2 | 2 | 4 | 3 | 2 | 1 | 2 |
| 30 | Contract linting in CI (pre-deploy policy review) | 2 | 1 | 3 | 3 | 3 | 0 | 1 |
| 31 | Formal model of the contract lifecycle (TLA+) | 3 | 3 | 2 | 4 | 2 | 0 | 2 |
| 32 | Differential verification as a product (vendor-neutral) | 3 | 3 | 2 | 5 | 2 | 2 | 2 |
| 33 | Model/runtime attestation feeding `runtime_digest` | 3 | 4 | 3 | 3 | 1 | 0 | 2 |
| 34 | Tenant-scoped analytics on contract denials | 1 | 1 | 3 | 2 | 2 | 0 | 1 |
| 35 | Offline-first SDK verification in JS | 1 | 2 | 3 | 3 | 2 | 0 | 1 |
| 36 | Insurance-grade evidence packs (only with a real insurer) | 2 | 2 | 3 | 4 | 1 | 0 | 1 |
| 37 | Robotics/actuation contracts (needs real hardware) | 3 | 4 | 3 | 4 | 0 | 0 | 2 |
| 38 | Swarm/collective contracts | 3 | 4 | 2 | 5 | 0 | 0 | 2 |
| 39 | zk-proven contract compliance (prove a condition held without revealing args) | 4 | 5 | 2 | 5 | 1 | 1 | 4 |
| 40 | Standard proposal (IETF/OpenSSF) for governed agent receipts | 3 | 2 | 3 | 4 | 2 | 1 | 2 |
| 41 | Public benchmark of agent-governance latency vs. assurance | 2 | 2 | 3 | 4 | 3 | 2 | 1 |
| 42 | Contract marketplace (third-party policy packs) | 2 | 2 | 3 | 3 | 0 | 0 | 1 |

Where **technical depth, timing, evidence and integration** line up best: #1, #6, #10, #21 and #3. #1 and #3 also
serve the 30-day income plan directly.

## 11. Where the defensibility comes from (estimated share)

| Source | Share | Why |
|---|---|---|
| Individual algorithms | ~10% | each is known |
| Integrated architecture | ~30% | decision path + contracts + evidence |
| Evidence infrastructure | ~30% | time-stamped history and verifiers |
| Operational knowledge | ~20% | the bug corpus |
| Developer ecosystem | ~0% | PyPI SDK not published, no external users |
| Conformance | ~5% | suites exist but are self-run |
| Deployment integration | ~5% | 3 sites, 2 clusters, no customer deployments |

## 12. Final reproduction test

A five-person senior team with the public docs and this snapshot would need to reproduce:

| Category | What |
|---|---|
| Easy | the 16 thin products, SCITT, RIG, OpenShell basics, the dashboard pages, the contract format (spec is public in the bundle) |
| Moderate | MemVault with a measured benchmark, E1 with equivalent invariants, tenancy, the publisher and evidence tooling |
| Difficult | correct PBFT with recovery, the multi-region cluster, the zk proofs |
| Highly difficult integrations | none beyond time |
| Accumulated evidence | about two weeks of signed, time-stamped bundles (matchable only forward) |
| Accumulated testing | ~5,000 test functions (matchable in months) |
| Operational knowledge | the bug corpus |
| Proprietary infrastructure | none special (Vultr VPSes) |
| Network effects / conformance assets | **none yet** |

**Conclusion:** the moat today is thin and time-based. It thickens only with customers, a published SDK, and other
parties running CAIN's verifiers and conformance suite.

## 13. Investor-relevant analysis

| Question | Answer |
|---|---|
| What has been built? | An agent-governance gateway with four sale-ready products, a BFT decision path, an evidence and verification system, and (E1) one contract format binding the four products with replayable, offline-verifiable receipts |
| What is technically difficult? | Consensus correctness, fail-closed semantics across many boundaries, and evidence that third parties can check |
| What is expensive to reproduce? | Not much: about $0.25–0.8M of engineering. The expensive parts are time-stamped history and customers, and the latter do not exist yet |
| What is genuinely differentiated? | Offline-verifiable, quorum-certified decisions with public zero-import verifiers. Even that is only "not found in public material", not proven absent |
| What is merely good engineering? | RIG, SCITT, OpenShell, MemVault and the E1 fabric itself |
| What is potentially protectable? | Patent candidates 5, 3 and 1 (counsel review) and the trade secrets in §8 |
| What creates switching costs? | Contracts and receipts stored in CAIN's format with years of verifiable history, once customers exist |
| What creates lock-in or ecosystem effects? | Nothing yet. A published SDK and third-party verifiers are prerequisites |
| What creates an evidence/data moat? | The bundle history, and later customer decision histories |
| What could become a platform standard? | The receipt and verifier pattern, if mapped onto IETF and AP2 formats rather than competing with them |
| What is easy for a well-funded competitor to copy? | Almost all code within a quarter |
| Build next | Mount the fabric behind the four products' routes and SDK (Evolution 2), quorum-issued contracts (6), contract-gated MCP (3) |
| Stop building | New Frontier products, simulated or emulated "products", and grades without live evidence |
| Protect | Candidates 5/3/1 (file before publishing), the bug corpus, classifier data |
| Open-source | Verifiers, specs and test vectors. They make the evidence credible and cost nothing to give away |
| Keep proprietary | Runtime, policies, detectors, ops |
