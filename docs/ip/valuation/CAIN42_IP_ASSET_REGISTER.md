# CAIN-42 IP Asset Register (2026-10-04)

Every "patent" mention means a **potential patent candidate, requiring professional prior-art and legal analysis**. Nothing here says anything is patentable.

**Column key:**
- **Novelty:** S = standard, C = combination of standard parts that may be new
- **Prior art:** prior-art exposure
- **PC:** patent-candidate potential
- **TS:** trade-secret potential
- **Copyright:** copyright and software value, subject to the authorship caveat below

| # | Asset | Files | Mechanism | Novelty | Prior art | Repro difficulty | Commercial | Strategic | PC | TS | Copyright |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Signed, argument-bound, quorum-anchored decisions | `fabric_control_plane.py`, `cain_pbft_engine_33.py` | digest over the call and its arguments; PBFT QC; Ed25519; offline check | C | high (Notarized Agents, Actions with Receipts, Mandato, AP2) | medium | high | high | low-medium | low | medium |
| 2 | Governance contract fabric | `cain_governance_contract.py` | one replayable contract over identity, sandbox, memory and evidence | C | medium | medium | medium-high | high | medium | low | medium |
| 3 | RIG delegation and revocation | `cain_rig_identity.py` | proof-of-possession; delegation that only narrows; cascading revocation; z3 bounded proof | C | medium-high (Biscuit, macaroons, SPIFFE) | low-medium | high | high | low-medium | low | medium |
| 4 | Governance compiler and lattice conformance | `cain_governance_compiler.py`, Evo7 | source → IR → fabric; compiled ≤ source authority | C | medium | medium | medium | medium | medium | low | medium |
| 5 | Offline verifier family and publisher attestation | `scripts/scitt_verify_offline.py`, `verify_publisher.py`, auditor kit | zero-import verifiers; pinned keys | S | high | low | medium-high | high (trust) | low | none | medium |
| 6 | SCITT clearinghouse | `cain_scitt_clearinghouse.py` | RFC 9162; checkpoints; SD-JWT | S | high | low | medium | medium | none | none | low-medium |
| 7 | Conformance tool | SDK `cainstudio conform` | 32 checks, mutation-tested | S | medium | low | medium | medium-high (if adopted) | none | low | medium |
| 8 | Tool rules and argument-bound approvals | `tool_rules.py` | per-tenant rules folded into the policy stage | S | high | low | high | medium | none | low | medium |
| 9 | Egress and provenance stage | gateway | SSRF/IMDS default-deny; provenance field | S | high | low | medium | medium | none | low | low |
| 10 | Deferred consensus for non-permits | gateway | reply first, order later for denials | C | medium | low | medium (latency) | low-medium | low | medium | low |
| 11 | PBFT engine and fault harness | `cain_pbft_engine_33.py`, `scripts/cain42_bft/` | standard PBFT with repairs | S | high | **medium-high** | medium | medium | none | medium (operating know-how) | medium |
| 12 | MemVault classifier and detectors | `cain_memvault.py`, `models/injection_lr_v1.json` | LR model plus rules | S | high | low | medium | medium | none | low (small dataset) | low |
| 13 | OpenShell | `cain_openshell_gateway.py` | prctl/rlimit plus command policy | S | high | low | medium | medium | none | low | low |
| 14 | Failure corpus | memory notes, `docs/audits/`, commit messages | ~30+ real defects with fixes | — | n/a | medium (context) | low now | medium | none | **medium** | low |
| 15 | zkAgent range proofs | `cain_zk_agent.py` | sigma OR-proofs | S | high | medium | low | low | low | none | low |
| 16 | Trust kernel (temporal and asymmetric trust) | `cain_trust_kernel.py` | decay plus capped updates | S | high | low | low | low | none | none | low |
| 17 | SDK `cainstudio` | `sdk/` | guard/verify/identity/sandbox/memory/evidence | S | n/a | low | medium | medium (distribution) | none | none | medium |
| 18 | Billing and metering integration | `billing-service/` | Stripe | S | n/a | low | medium | low | none | none | low |
| 19 | The 3 websites and the API/recipe pages | `clawx-site/`, `cainstudio-homepage/`, gateway | distribution and SEO | n/a | n/a | low | medium (distribution) | low | none | none | low |
| 20 | Brand and domains | — | CAIN, MCPGate, ClawX | n/a | trademark search not done | n/a | low-medium | low | n/a | n/a | n/a |

**Portfolio concentration:**
- Top 5 (#1–#5) hold roughly 70% of the technology and IP value.
- Top 10 hold roughly 90%.

**Superlatives:**
| Label | Asset | Why |
|---|---|---|
| Most defensible | #2 contract fabric | most specific composition, medium prior art |
| Hardest to reproduce | #11 PBFT engine | defects are subtle |
| Most commercial | #8 tool rules plus #3 RIG | what a buyer configures first |
| Most strategic | #1 | the point of difference |
| Most undervalued | #7 conformance plus #5 verifiers | could become a standard |
| Most overvalued | LatentGuard and CXL-Sentry | priced at $240k–$280k "strategic value" in the 10-03 docs; ~$2k of code each |

**Authorship caveat:** 89% of commits are AI co-authored. Copyright protection for AI-generated material depends on documented human authorship. Counsel should review this before anyone relies on the "Copyright" column.
