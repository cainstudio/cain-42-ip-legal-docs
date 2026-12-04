# CAIN-42 TOTAL TECHNOLOGY & IP FORENSIC VALUATION

Date: 2026-10-04. Repo HEAD: `f385bdc` (main) plus a dirty working tree.
Status: an estimate, not an appraisal. Every dollar figure is a range, follows from the assumptions written next to it, and carries a confidence label. Nothing here is a statement that anyone will pay these amounts.

This report supersedes nothing. It is a dated delta on two earlier passes:
- `docs/valuation/` and `docs/audits/value-2026-10-02/` (2026-10-02). Asset value ~$175k, replacement ~$450k.
- `cain42-valuation-audit-2026-10-03/` (uncommitted, another session). Replacement $2.1–3.65M, "weighted enterprise valuation" $3.9M.

§15 explains why this report lands between them and why the 10-03 figures do not survive diligence.

Companion files (same directory):
| File | Content |
|---|---|
| `CAIN42_FRONTIER20_IP_ASSESSMENT.md` | per-product measurements and the value table |
| `CAIN42_NODE_BY_NODE_IP_ASSESSMENT.md` | the 4 hosts, the 7 cluster replicas, and Node 1 vs the rest |
| `CAIN42_MATHEMATICAL_IP_ANALYSIS.md` | every math mechanism: standard, combination, or novel |
| `CAIN42_CLUSTER_INFRASTRUCTURE_VALUE.md` | physical vs engineering vs strategic value |
| `CAIN42_REPRODUCTION_COST_ANALYSIS.md` | teams A–E, the models, the measured benchmark |
| `CAIN42_INVESTOR_DUE_DILIGENCE.md` | bull, base and bear cases; walk-away items |
| `CAIN42_STRATEGIC_ACQUIRER_ANALYSIS.md` | acquirer categories and comparable transactions |
| `CAIN42_IP_ASSET_REGISTER.md` | 20 IP assets with prior-art exposure |
| `CAIN42_MOAT_ANALYSIS.md` | moat map and the three indices |
| `CAIN42_PUBLIC_TRUTH_VALUATION_AUDIT.md` | public claims checked against what is measured |

---

## 1. What CAIN-42 actually is

CAIN-42 is a **pre-execution authorization and evidence layer for AI-agent tool calls**. An agent (through the SDK, MCP proxy or HTTP) asks "may I run this tool with these arguments?". The gateway puts the call through a staged pipeline: identity, policy, tool rules, risk, egress, approvals. It returns a verdict. A recorded decision is also anchored by a 4-replica PBFT cluster that runs across Vultr regions. The decisions and evidence are signed, so an auditor can check them offline with published keys.

Around that core sit:
- 20 "Frontier" modules
- 3 public websites
- a Python SDK (`cainstudio` 0.6.0, served from the project's own `/simple` index, not PyPI)
- a conformance tool
- a large amount of generated evidence and documentation

The category is crowded. In 2025, five AI-security startups were bought for $145M–$634.5M each (§20). Microsoft, Zenity, Noma and Kong all ship pre-execution agent controls (memory note 2026-10-01).

## 2. What actually exists today (measured 2026-10-04)

| Item | Measured value | How |
|---|---|---|
| Tracked Python | 3,284 files, 1,161,398 lines | `git ls-files '*.py'` |
| Python after removing byte-identical duplicates | 946,920 lines | sha256 dedup |
| Python in tests | 825 files, 158,129 lines, 9,320 `def test_` | grep |
| Gateway (`platform-gateway/`) | 745 files, 361k lines, 530 top-level modules, 1,533 route decorators | wc, grep |
| Byte-identical mirror (`cain/substrate/`) | the PBFT engine (5,075 lines) and others exist twice | wc |
| Git history | 745 commits, 2026-09-12 → 2026-10-04 (22 days). The first commit imports 380,011 lines, so earlier history is not in the repo | `git log` |
| AI co-authorship | 666 of 745 commit messages carry `Co-Authored-By: Claude` | grep |
| Tracked JSON | 5,790 files, mostly self-generated evidence | `git ls-files` |
| Production host | 1 VPS (Node 1, Atlanta): 4 vCPU, 7.4 GB RAM, 150 GB disk (68% used), 111 containers | `nproc`, `free`, `docker ps` |
| Consensus | 2 PBFT clusters, n=4 and f=1: cain-mr-01 (3 hosts) and cain-mr-02 (4 hosts, 4 regions) | deploy records |
| Revenue | **$96 lifetime, 1 active subscriber** (owner's Stripe report, 2026-09-27). Nothing newer is visible to me | memory note |
| Customers in production use | **none evidenced** | — |
| Patents filed | **none evidenced** | — |
| Third-party audit, pentest or SOC 2 | **none evidenced** | — |
| Throughput (2026-10-02, after the 4 vCPU upgrade) | recorded decisions ~4/s at c1 and ~1.7/s at c4 (consensus-bound). Unrecorded decisions 34–56/s | audit F-1004-06 |
| SCITT append latency (measured today, isolated) | 1.9 ms at 120 entries, 10.6 ms at 1,020, **21.8 ms at 3,020** (grows linearly) | `scratchpad/bench/scitt_bench.py` |

What a line count is worth: 1.16M lines produced in ~22 visible days, almost all AI co-authored, says the code is **cheap to produce**. Its value comes from what works and what is proven, not from its volume.

## 3. Frontier-20 assessment (details in the companion file)

- The 20 modules total **about 6,400 lines**, all committed on 2026-10-04.
- **4 have real depth**, each 530–750 lines with 130–360 related test functions. They are the owner's 30-day focus products:
  - RIG: Ed25519 proof-of-possession, delegation that can only narrow, cascading revocation.
  - SCITT: an RFC 9162 Merkle log with signed checkpoints, consistency proofs and an offline verifier.
  - MemVault: detectors plus a logistic-regression classifier. Held-out recall 0.617, precision 1.0, n=116.
  - OpenShell: a prctl/rlimit sandbox with a command policy. A newline bypass was found and fixed today.
- **zkAgent (485 lines)** contains real sigma-protocol bit and range proofs. They are not succinct proofs and not a zkVM.
- **15 modules are 179–352 lines with 11–13 tests each.** They are threshold heuristics over values the caller supplies.
  - Example: LatentGuard "probes residual streams", but it only compares a caller-submitted `activation_norm` to 150.0 and 80.0. It has no access to any model.
  - Hardware Sentry, CXL-Sentry and the Actuation Guard have no hardware behind them.
- All 3 homepages currently say "**20 New Enterprise Products — Now Live in Production**" and "**LIVE IN ENFORCE**" (checked with curl today). For 16 of the 20 products the evidence does not support that wording. **This is a diligence liability, not an asset.**
- Integrated value: only the 4 focus products share a binding layer, the governance contract fabric (`cain_governance_contract.py`, 2,249 lines). The other 16 sit next to each other with no integration, so they add **no synergy premium**.
- Frontier-20 replacement value: **$120k–$250k**, of which ~70% is the 4 focus products plus zkAgent.

## 4. Node-by-node assessment (details in the companion file)

| Node | Host | Role | Unique software | Value driver |
|---|---|---|---|---|
| Node 1 | 45.76.60.231 (atl) | production gateway, all 111 containers, billing, accounts, signing keys, repo, mr-01 node-1, mr-02 node-1 | **the only copy of production state and keys**; the software itself is the repo | operational concentration |
| Node 2 | 45.76.169.191 (lax) | mr-01 nodes 2 and 3, mr-02 node 2 | none (same image) | quorum membership |
| Node 3 | 207.246.66.130 (mia) | mr-01 node 4, mr-02 node 3 | none | quorum membership |
| Node 4 | 149.28.193.50 (sjc) | mr-02 node 4 | none | quorum membership |

**Is Node 1 the most valuable node?**
- **Yes, but not because it holds special IP.** Every cluster replica runs the same image and commit (deploy records).
- Node 1 is the most valuable because it is the **only** production host and keeps the only live copies of billing, accounts and key material. That is a **concentration risk** that lowers the company's value. It does not add IP value.
- Nodes 2–4 refused SSH from here (`Permission denied`). Their hardware specs are therefore **UNKNOWN** beyond the deploy records.

## 5. Mathematical / IP assessment (details in the companion file)

Every mathematical mechanism found is **standard mathematics, correctly applied**:
- PBFT with n=3f+1 and quorum 2f+1 (Castro–Liskov 1999)
- RFC 6962/9162 Merkle trees
- Ed25519
- RFC 8785 canonical JSON
- half-life trust decay and capped asymmetric updates
- sliding-window cumulative budgets
- Shannon entropy
- MCTS/UCT
- logistic regression
- Z3 bounded proofs
- Cramer–Damgård–Schoenmakers-style OR-proofs for ranges

None of it is new mathematics. What may be new is the **composition**: a decision that is quorum-certified, bound to its arguments, signed, offline-verifiable and replayable under a contract. 2026 prior art is close: Notarized Agents (arXiv 2606.04193), Actions with Receipts (2610.00327), Mandato (2608.14074), AP2.

There are **3–6 potential patent candidates, requiring professional prior-art and legal analysis**. None is assessed as strong.

## 6. Cluster assessment

- **Real.** Two n=4 PBFT clusters span Vultr regions over WireGuard and produce hourly signed proofs (`clawx-site/evidence/hourly-proof*/latest.json`).
- **Engineering.** The 5,075-line engine (`cain_pbft_engine_33.py`) carries a documented history of real defects that were fixed: WAL replay, sequence gaps, view change, and 22 defects in Evolution 1. That history is genuine engineering work.
- **Limits:**
  - Every replica runs on one provider (Vultr), and the mr-01 cluster places 2 of its 4 replicas on the same host (lax). Failures are correlated.
  - Throughput is ~4 recorded decisions/s.
  - No third party has tested it.
- **Value as software: $150k–$350k** to reproduce at this maturity. As physical infrastructure it is worth close to $0 (rented VPSs, roughly $100–250/month in total, **unverified**).

## 7. Software assessment

- **Strong points:**
  - the gateway decision pipeline
  - tenancy and agent-key separation
  - per-tenant tool rules
  - approvals
  - signed and verifiable decisions
  - the SDK, the conformance tool (32 checks, mutation-tested) and the offline verifiers
- **Weak points:**
  - Volume without value: an earlier audit found 220 of 490 gateway modules unreachable.
  - The `cain/substrate` duplicate tree.
  - Dozens of "evolution" fabrics that are libraries only and never routed (several memory notes say "library only; NOT routed").
  - Each live audit has found real security defects:
    - 2026-10-01: an attacker's call was ALLOWED, and verifiers were forgeable.
    - 2026-10-02: a fail-open `ALLOWED_DEGRADED` verdict.
    - 2026-10-04: an OpenShell bypass.

  All of these were fixed. That is good practice, but it also tells a buyer to expect more.

## 8. Infrastructure assessment

There is one production VPS. It is not highly available, its capacity is shared with the AI coding agents running on the same host (an OOM occurred on 2026-10-02), and its disk is 68% full. Nightly verified git bundles go to 3 hosts, so the repo backup is solved. Billing and accounts run as host services on Node 1. Physical asset value: **≈ $0** (rented). Engineering value is counted under §6 and §7 only.

## 9. Evidence / verification assessment

| Class | Examples | Effect on value |
|---|---|---|
| Independently verifiable today | SCITT receipts (offline verifier, no CAIN imports, verified live today); publisher-attested bundles with a pinned key; hourly PBFT proofs | **raises trust** in claims. This is a real differentiator against rivals who do not publish verifiers |
| Self-attested | most of the 5,790 JSON files (benchmarks, "certifications", grade cards) | neutral to negative. A diligence team will discount them, and some have contradicted each other |
| Contradicted by measurement | Frontier-20 "LIVE IN ENFORCE" and "A+ … ready for immediate deployment" (`FRONTIER_20_FINAL_GRADES.md`); "eBPF kprobe", "zk-STARK/Groth16", "BlueField-4" in the 10-03 valuation | **negative** |
| Unknown | customer usage, revenue after 09-27, specs of nodes 2–4 | — |

The evidence system raises **confidence**. It does not raise **technology value**. A verifier for a product with no users is worth little until the product has users.

## 10. Enterprise readiness

**Grade: ADVANCED PROTOTYPE.** It is production-capable for a single tenant who accepts the risk, and it is not enterprise-ready.

| Area | Status |
|---|---|
| Present | authentication; agent keys; tenancy gating; billing through Stripe (live); signed audit evidence; SDK; console; tool rules; approvals |
| Missing | SSO/SCIM in real customer use; HA; SLOs; DR drills on the production host; SOC 2; a pentest; a PyPI package; SMTP and Turnstile for signup (owner action items); support process; recorded-decision throughput above ~4/s |

## 11. Reproduction difficulty

| What is reproduced | Team | Time | Cost |
|---|---|---|---|
| Functionally equivalent to today's CAIN, at today's maturity | 3–5 engineers using 2026 AI coding tools | 4–8 months | **$0.35M–$1.1M**, base **$0.65M** |
| An equivalent enterprise-grade product | 8–12 engineers | 12–18 months | **$2.5M–$4.5M** |

Most of the enterprise cost is work that CAIN has not done yet either, so receiving the repo does not avoid it. See §25.

## 12. Proprietary knowledge value

- **The failure corpus is real.** Dozens of security defects are documented with fixes and tests: capability-token forgery, confused deputy, 0-of-4-signer QC acceptance, fail-open degraded verdicts, IMDS egress, homoglyph evasion, forgeable bundle verifiers, OpenShell newline bypass.
- **It is not structured as a dataset.** It is scattered across ~140 memory notes, audit files and commit messages.
- As is: **$10k–$40k**. Curated into a reproducible "agent-governance failure benchmark" with linked tests: a plausible **$50k–$200k** strategic asset, and a stronger marketing and standards asset.

## 13. Top 20 IP assets (register in the companion file)

Ranked by defensible value. The first five hold about 70% of the technical and IP value.

1. Gateway decision pipeline with argument-bound, signed, quorum-anchored verdicts (`fabric_control_plane.py`, 6,488 lines)
2. PBFT engine with fault-test history and multi-region deployment (`cain_pbft_engine_33.py`)
3. Governance contract fabric binding identity, sandbox, memory and evidence (`cain_governance_contract.py`)
4. Offline verifier family plus publisher attestation with pinned keys (`scripts/scitt_verify_offline.py`, `verify_publisher.py`, the auditor kit)
5. RIG agent identity (proof-of-possession, narrowing delegation, cascading revocation)
6. SCITT clearinghouse
7. Conformance tool (`cainstudio conform`, 32 checks, mutation-tested)
8. Governance compiler (source → IR → fabric kwargs) with a z3 attenuation proof (Evolutions 7 and 8)
9. Tool-rules engine plus approvals with argument binding
10. Egress and provenance stage (SSRF/IMDS default-deny)
11. MemVault
12. OpenShell
13. Failure corpus (unstructured)
14. SDK `cainstudio` 0.6.0
15. Deferred consensus for non-permits / Server-Timing pipeline instrumentation
16. zkAgent range proofs
17. Trust kernel temporal and asymmetric trust (`cain_trust_kernel.py`)
18. Billing and metering integration
19. The 3 sites plus the API and recipe pages (distribution, not technology)
20. The CAIN brand and domain names (low; no trademark registration evidenced)

## 14. Top 10 moat assets

1. Offline-verifiable signed decisions
2. Quorum anchoring
3. Contract fabric
4. Conformance suite (only if others adopt it)
5. Failure corpus
6. RIG delegation model
7. SCITT log
8. Public "not yet" honesty pages (trust and brand)
9. Gateway tool-rule integrations
10. Multi-region operations experience

Full map with scores in `CAIN42_MOAT_ANALYSIS.md`. Most moats score below 35/100.

## 15. Biggest weaknesses, with estimated value impact

| # | Weakness | Effect on value |
|---|---|---|
| W1 | No customers or revenue ($96 lifetime). The market is unvalidated | removes all revenue-based value; the largest single factor |
| W2 | Live public overclaims (Frontier-20 "LIVE IN ENFORCE", A+ grade cards, valuation documents claiming $1B–$6.27B and 2.2M LOC) | a diligence red flag; I would apply a −20% to −40% credibility discount to every stated number until fixed |
| W3 | Authorship and IP chain: 89% of commits AI co-authored; pre-2026-09-12 history missing; TEAM.md names "TBD" | copyright in purely AI-generated code is uncertain under the US Copyright Office's human-authorship position. Buyers will want human-authorship records and IP assignment. **Legal question, not assessed here** |
| W4 | One production host; correlated cluster; ~4 recorded decisions/s | rebuild-to-enterprise cost $0.3M–$0.6M |
| W5 | SCITT append is O(n) (measured: 21.8 ms at 3k entries, extrapolated ~7 s at 1M) | small fix (incremental tree), but it shows the code is not production-scale |
| W6 | Code bloat: duplicate tree, unreachable modules, unrouted "evolution" libraries | raises maintenance cost; lowers the asset value to a buyer by ~20–30% |
| W7 | Crowded market: 5 funded rivals acquired in 2025; Microsoft, Zenity, Noma and Kong ship agent controls | caps the strategic premium |
| W8 | No patents, no third-party audit, no SOC 2 | removes the "defensible IP" premium |

Why the 10-03 figures do not survive diligence:
- It counted 2.2M LOC, which includes generated and duplicated files.
- It described hardware and ZK that does not exist (eBPF kprobes, zk-STARK/Groth16, BlueField-4).
- It weighted "strategic M&A" at 25% with no buyer evidence.
- It averaged replacement cost, asset value and acquisition value into one "enterprise valuation". These are different concepts and cannot be averaged.

## 16. Biggest value opportunities

The ranked list is in §25. The common thread: **turn the 4 focus products into something a named design partner runs**, and remove the overclaims. Both are cheap compared with their effect on value.

## 17–19. Investor cases

| Case | Assumptions | Company value today |
|---|---|---|
| **Bull** | A verified, full-time, credible founding team with IP assignment; 2–3 design partners sign letters within weeks; offline-verifiable decisions resonate with compliance buyers (EU AI Act Art. 12/14, ISO 42001) | $6M–$10M post (a SAFE cap in the lower half of 2026 seed medians) |
| **Base** | Pre-seed founder with a working prototype, no traction, crowded market | **$2M–$5M** |
| **Bear** | Diligence finds the overclaims and AI-authorship questions; a founder; no pilots | $0.3M–$1M (asset or acqui-hire) or no deal |

2026 seed context: post-money caps of $15M–$30M are typical, but for "team pedigree and production metrics", which CAIN cannot show yet. AIR Security raised a $50M seed, NeuralTrust $17M, Runlayer $11M (sources below). Those teams had backgrounds that CAIN cannot evidence.

## 20. Strategic-acquirer analysis

Reported 2025 transactions in AI security, each with a real team, customers and revenue:
| Target | Acquirer | Price |
|---|---|---|
| Protect AI | Palo Alto Networks | $634.5M |
| Aim Security | Cato Networks | ~$350M (reported) |
| Lakera | Check Point | $300M announced (~$201.8M recorded) |
| Prompt Security | SentinelOne | ~$250M (reported) |
| CalypsoAI | F5 | $180M announced ($145.2M cash) |

**These are not comparables for CAIN today.** Every one had customers and a 20–100 person team. The comparable today is a **technology asset purchase or acqui-hire**: $0.3M–$3M.

A company in the categories below could value CAIN because:
- **SASE or network security:** offline-verifiable decision receipts suit audit-heavy buyers.
- **Identity:** RIG's narrowing delegation and cascading revocation map onto agent-identity roadmaps (Entra Agent ID, Okta).
- **Compliance or GRC:** the SCITT log, contracts and auditor kit map onto evidence obligations.

No specific company is claimed to be interested.

## 21–23. Final valuation matrix

All figures in USD. Confidence: H = high, M = medium, L = low, S = speculative.

| Horizon / concept | Conservative | Base | Aggressive | Confidence |
|---|---|---|---|---|
| **Technology asset today** (code alone, no team, as a buyer would pay) | $100k | **$250k** | $600k | M |
| **Replacement cost today** (functional equivalent, AI-assisted team) | $350k | **$650k** | $1.1M | M |
| **Strategic IP today** (asset + founders + candidates, acqui-hire) | $300k | **$1.0M** | $3.0M | L |
| **Company / platform today** (pre-seed) | $1.5M | **$4M** | $8M | L |
| Technology asset in 1 year | $200k | $500k | $1.2M | L |
| Strategic IP in 1 year | $0.5M | $2.5M | $6M | L |
| Platform potential in 1 year | $2M | $10M | $35M | S |
| Technology asset in 3 years | $150k | $1M | $4M | S |
| Strategic IP in 3 years | $0.5M | $8M | $40M | S |
| Platform potential in 3 years | $0 (shelved) – $2M | $35M | $250M | S |

Assumptions for the 1-year scenarios:
- **Conservative:** feature building continues and no paying customer arrives. The tech asset barely grows because the code ages and rivals ship.
- **Base:**
  - 3–5 design partners, $50k–$150k ARR
  - the SDK on PyPI
  - an independent pentest of the 4 products
  - 2 provisional patents
  - overclaims removed
  - a second production host
- **Aggressive:** $0.5M–$1M ARR, 10+ paying customers, at least one enterprise contract, SOC 2 Type I, and a seed round led by a recognised investor.

Assumptions for the 3-year scenarios:
- **Conservative:** the project is shelved or acqui-hired.
- **Base:** $3M–$6M ARR at a 6–10x multiple.
- **Aggressive:** $15M–$25M ARR on a category-leading growth path. This is roughly the scale at which the 2025 acquisitions happened.

Every 1-year and 3-year figure **depends entirely on execution and on market adoption**. None of it is present value.

## 24. Million-dollar threshold analysis

These are thresholds for a **technology/IP** assessment, not for a company valuation.

| Threshold | Required evidence |
|---|---|
| **$1M** | the 4 products used by ≥3 external design partners on real (non-demo) workloads for ≥30 days; an independent pentest with findings closed; SDK on PyPI; all public claims match measurements; human-authorship and IP-assignment records; 1–2 provisional patents filed |
| **$5M** | ≥$150k–$300k ARR, or 2 paid enterprise pilots; SOC 2 Type I; HA production on 2+ hosts; recorded-decision throughput ≥100/s (batch anchors); a verified full-time team of ≥3 |
| **$10M** | $0.5M–$1M ARR with growth; 10+ paying customers; SOC 2 Type II; third-party cryptographic review of the verifiers; the conformance suite adopted by at least one outside party |
| **$25M** | $2M–$3M ARR growing ≥2.5x a year; net retention >110%; marketplace listings (AWS, Azure); participation in standards work (IETF SCITT, MCP, OWASP) |
| **$50M+** | $5M+ ARR; enterprise logos; a defensible patent family; demonstrated switching costs (customers' evidence history stored in CAIN) |

CAIN meets **none** of the $1M criteria today. Several of them take weeks, not months.

## 25. Highest-leverage next actions

Ranked by (value increase × probability) ÷ cost. All of them come from findings in this audit.

1. **Replace the homepage Frontier-20 "Now Live in Production / LIVE IN ENFORCE" section** with accurate 4-product text (the owner's decision, already proposed). Cost: hours. It removes the W2 discount.
2. **Get 3 design partners on RIG, SCITT, MemVault and OpenShell**, which is the 30-day plan. This is the single biggest value lever.
3. **Publish the SDK to PyPI** (owner action).
4. **Commission an independent pentest** of the 4 products and the offline verifiers ($15k–$40k).
5. **Write down human-authorship, IP assignment and team facts** (W3). Cheap, and it blocks diligence if missing.
6. **Build batch PBFT anchors** to lift the ~4/s recorded-decision ceiling.
7. **File provisional patents for the 2–3 strongest candidates** after counsel's prior-art review (~$2k–$5k each, plus counsel).
8. **Make the SCITT tree incremental** (O(log n) append) and run a 1M-entry benchmark.
9. **Add a second production host** and move the AI coding agents off the production host.
10. **Delete the duplicated and unreachable code, and archive the unrouted evolution libraries.** This makes the asset cheaper for a buyer to understand.

## 26. Final forensic conclusion

> Based on the observed technology and the assumptions above, CAIN-42's **technology asset** is estimated at **$100k–$600k (base ~$250k)**. A functionally equivalent rebuild by a modern AI-assisted team would cost **$0.35M–$1.1M (base ~$0.65M)**. A **pre-seed company** built on it could plausibly be priced at **$1.5M–$8M (base ~$4M)**, almost entirely on the team and the market, not on the code.

**The most important question.** Suppose a competent organization received everything: the repo, the nodes, the docs, the evidence and the history.
- **To match CAIN as it is today:** 3–5 engineers (distributed systems, cryptography, backend, security, frontend), 4–8 months, about $0.35M–$1.1M.
- **To reach an enterprise-grade equivalent:** 8–12 engineers, 12–18 months, about $2.5M–$4.5M. Most of that money buys work CAIN has not done either.

**Still hard to reproduce after receiving the source:**
- the tacit knowledge of running PBFT across regions on cheap VPSs
- the context behind the failure corpus

Both are modest, and both transfer quickly once documented.

**Genuine IP rather than labor:** the composition of quorum-anchored, argument-bound, signed, offline-verifiable, contract-replayable agent decisions, and RIG's delegation and revocation model. These are **potential patent candidates, requiring professional prior-art and legal analysis**, and 2026 prior art is close.

**Could become a large company:** the "auditor-verifiable agent action" position (RIG + SCITT + contracts + conformance), sold to regulated buyers. It is the one place where CAIN's evidence-first habit lines up with a buyer obligation.

**What would make a rational investor raise the value materially, in order:**
1. paying design partners
2. accurate public claims
3. a verified team with an IP chain
4. an independent security review
5. PyPI distribution and adoption numbers
6. throughput fixed

**The honest summary:** CAIN-42 is an unusually well-evidenced prototype in a market that consolidated in 2025. Its value today is that of an asset and a team, in the hundreds of thousands to low millions. The path to multi-million value is customers, not more modules.

---

### Sources
- [Palo Alto Networks 10-K FY2025 (Protect AI $634.5M)](https://www.sec.gov/Archives/edgar/data/1327567/000132756725000027/panw-20250731.htm)
- [SiliconANGLE: Palo Alto buys Protect AI](https://siliconangle.com/2025/04/28/palo-alto-networks-buys-protect-ai-reported-500m-debuts-new-cybersecurity-tools/)
- [Calcalist: Check Point acquires Lakera, $300M](https://www.calcalistech.com/ctechnews/article/rj5bc1vige)
- [SecurityWeek: Check Point to acquire Lakera](https://www.securityweek.com/check-point-to-acquire-ai-security-firm-lakera/)
- [SentinelOne 10-Q (Prompt Security)](https://www.sec.gov/Archives/edgar/data/1583708/000158370825000159/s-20251031.htm)
- [Dealroom: SentinelOne acquires Prompt for $250M](https://app.dealroom.co/news/feed/sentinelone-acquires-prompt-for-250m)
- [Calcalist: Cato acquires Aim Security, $350M](https://www.calcalistech.com/ctechnews/article/7pzhe3mrd)
- [F5 10-K FY2025 (CalypsoAI)](https://www.sec.gov/Archives/edgar/data/1048695/000104869525000157/ffiv-20250930.htm)
- [SiliconANGLE: F5 acquires CalypsoAI $180M](https://siliconangle.com/2025/09/11/f5-acquires-ai-security-provider-calypsoai-180m/)
- [Causo: raising a seed round for an AI agent startup in 2026](https://hub.causo.ai/guides/raising-seed-for-ai-agent-startup-2026)
- [Gravity: AI agent funding tracker Q3 2026](https://gravity.fast/blog/ai-agent-funding-tracker-q3-2026/)
- [Software Strategies: agentic AI security funding and M&A 2026](https://softwarestrategiesblog.com/2026/03/28/agentic-ai-security-startups-funding-mna-rsac-2026/)

The secondary sources (blogs, trackers) were not independently checked against primary filings. The SEC filings were.
