# CAIN-42 Invention Verification Report

**Generated:** 2026-10-06T19:15:35Z · **HEAD:** `fa7f2039`

| Status | Count |
|---|---:|
| VERIFIED (mapped tests pass) | **1364** |
| FAILING (mapped tests fail) | **62** |
| UNTESTED (no mapped test) | **231** |
| **Total inventions** | **1680** |
| Verification rate | **81.2%** |

## Failing inventions

| ID | Invention | Failing tests | Source |
|---|---|---:|---|
| CAIN-INV-0018 | governance data plane: quorum-committed authorization snapshots | 1 | `platform-gateway/governance_snapshot.py` |
| CAIN-INV-0035 | /fabric/contracts/* -- tenant-scoped API for the Governance Contract F | 1 | `platform-gateway/routers/contracts.py` |
| CAIN-INV-0040 | E20 canonical governed autonomous state (STAGE 1) | 1 | `cain/e20/state/governed_state.py` |
| CAIN-INV-0096 | Distributed Byzantine Fault Tolerance (BFT) Quorum Consensus Protocol | 1 | `platform-gateway/cain_bft_consensus.py` |
| CAIN-INV-0142 | Planner - Governed Planning Layer CAIN Planner transforms an agent's g | 2 | `platform-gateway/cain_planner.py` |
| CAIN-INV-0148 | 35.0 — Proof-Carrying Byzantine Trust Fabric Engine Canonical Implemen | 1 | `platform-gateway/cain_proof_carrying_fabric.py` |
| CAIN-INV-0150 | IP Evolutions 14 + 15: the Frontier-20 fabric -- one product ABI, a pr | 1 | `platform-gateway/cain_frontier_fabric.py` |
| CAIN-INV-0182 | Enterprise Sovereign Layered Authorization & Least-Agency Engine Phase | 2 | `platform-gateway/cain_enterprise_authorization.py` |
| CAIN-INV-0188 | enclave attestation -- SOFTWARE SIMULATION ONLY (honest as of 2026-09- | 1 | `platform-gateway/cain_enclave_attestation.py` |
| CAIN-INV-0199 | Skills - Governed Capability Layer for Autonomous Agents | 2 | `platform-gateway/cain_skills.py` |
| CAIN-INV-0231 | 14.0 STANDALONE CLEAN-ROOM VERIFIER (ENGINE B) ======================= | 2 | `scripts/cluster14/standalone_verifier_14.py` |
| CAIN-INV-0253 | Governance contracts (CAIN IP Evolution 2): one signed contract per pe | 1 | `sdk/python/src/cainstudio/contracts.py` |
| CAIN-INV-0290 | Governed Tool Creation and Dynamic Discovery (Evolution #9, Parts V.8  | 3 | `cain45/tooling.py` |
| CAIN-INV-0293 | 14.0 AGENT IDENTITY & ATTESTATION FABRIC ============================= | 2 | `scripts/cluster14/cain_agent_identity_14.py` |
| CAIN-INV-0346 | Cluster REST API Router ============================ Phase 2 - 15 Dist | 2 | `platform-gateway/cluster_api.py` |
| CAIN-INV-0358 | Epoch 13: 25 Formal Master Security Invariants (I01 - I25) =========== | 1 | `quarantine/epoch13_concurrent_session_unverified/platform-gateway/cain_formal_invariants_13.py` |
| CAIN-INV-0374 | Evolution 12 interaction: trust negotiation, autonomous interaction co | 2 | `cain/govnetwork/interaction.py` |
| CAIN-INV-0458 | Governance constraint lattice and policy-tightening proofs (IP Evoluti | 1 | `platform-gateway/cain_governance_lattice.py` |
| CAIN-INV-0548 | 14.0 AGENTIC RISK COMPOSITION ENGINE ================================= | 2 | `scripts/cluster14/cain_agentic_risk_engine_14.py` |
| CAIN-INV-0565 | BFT clean-room judge (ZERO CAIN imports; stdlib + `cryptography`) | 1 | `platform-gateway/frontend/proof/bundle/bft-ip-forensics-2026-10-05/cleanroom/verify_pbft_certificates.py` |
| CAIN-INV-0601 | Trust Fabric - Phase 3 Frontier Agentic Intelligence & Runtime Securit | 2 | `cain/frontier_phase3.py` |
| CAIN-INV-0604 | Production Autonomous Guardian Sentinel (Moat #7) ==================== | 1 | `deploy/scripts/cain_sentinel_guardian.py` |
| CAIN-INV-0621 | Randomized governance-sequence search (property-based testing without  | 1 | `cain/govruntime/proptest.py` |
| CAIN-INV-0636 | 14.0 AGENTIC ADVERSARIAL RED TEAM SUITE (120 VECTORS) ================ | 2 | `scripts/cluster14/cain_agentic_adversarial_suite_14.py` |
| CAIN-INV-0640 | 14.0 AGENT MEMORY SOVEREIGNTY ENGINE ================================= | 2 | `scripts/cluster14/cain_memory_sovereignty_14.py` |
| CAIN-INV-0654 | 14.0 MCP TRUST FABRIC (2026 SPECIFICATION) =========================== | 2 | `scripts/cluster14/cain_mcp_trust_fabric_14.py` |
| CAIN-INV-0703 | Private - Private AI Agent Environment Real implementation of private  | 2 | `platform-gateway/cain_private.py` |
| CAIN-INV-0715 | ecosystem pages: one page per product, per evidence bundle, per tested | 2 | `platform-gateway/cain_ecosystem_pages.py` |
| CAIN-INV-0721 | Trust Fabric - Actuarial Risk Engine & Cyber Insurance Underwriting (M | 1 | `cain/insurance.py` |
| CAIN-INV-0747 | 14.0 A2A / INTER-AGENT TRUST FABRIC ================================== | 2 | `scripts/cluster14/cain_a2a_trust_fabric_14.py` |
| CAIN-INV-0753 | 14.0 WORLD MODEL & BELIEF STATE ENGINE =============================== | 2 | `scripts/cluster14/cain_world_model_14.py` |
| CAIN-INV-0754 | 14.0 AGENTIC INCIDENT RECONSTRUCTION & COUNTERFACTUAL ENGINE 3.0 ===== | 2 | `scripts/cluster14/cain_agentic_incident_14.py` |
| CAIN-INV-0779 | Offline verifier for CAIN SCITT receipts and log consistency | 1 | `platform-gateway/frontend/proof/bundle/auditor-kit/scitt_verify_offline.py` |
| CAIN-INV-0867 | TRUST FABRIC 14.0 — THE AGENTIC TRUST INTELLIGENCE KERNEL ============ | 2 | `scripts/cluster14/cain_trust_agentic_14_kernel.py` |
| CAIN-INV-0874 | Canonical execution memory model (Prompt #8, Phases 1, 4-6, 11, 17) | 2 | `clawx/execution_memory.py` |
| CAIN-INV-0913 | 14.0 VERIFIER-OF-VERIFIERS & META-ASSURANCE ENGINE =================== | 2 | `scripts/cluster14/cain_verifier_of_verifiers_14.py` |
| CAIN-INV-0965 | Subdomain routing and execution engines for CAIN Trust Fabric: - verif | 2 | `platform-gateway/routers/subdomains.py` |
| CAIN-INV-0983 | Developer Portal -- roles, learning paths, panels, onboarding | 3 | `platform-gateway/portal.py` |
| CAIN-INV-0986 | Tool rules: a tenant's own policy over what its agents may do | 2 | `platform-gateway/tool_rules.py` |
| CAIN-INV-0997 | Trust Fabric - OPA / Rego Policy Bridge & Transpiler ================= | 1 | `cain/opa.py` |
| CAIN-INV-1024 | Exhaustive reference model of single-slot PBFT agreement for N=4, f=1 | 1 | `scripts/cain42_bft/pbft_reference_model.py` |
| CAIN-INV-1031 | 14.0 PLAN INTEGRITY & LONG-HORIZON CONTROL ENGINE ==================== | 2 | `scripts/cluster14/cain_plan_control_14.py` |
| CAIN-INV-1042 | 14.0 TOOL INTENT / TOOL RESULT INTEGRITY ENGINE ====================== | 2 | `scripts/cluster14/cain_tool_integrity_14.py` |
| CAIN-INV-1045 | 14.0 INDIRECT PROMPT INJECTION / CONTEXT POISONING DEFENSE ENGINE ==== | 2 | `scripts/cluster14/cain_indirect_injection_defense_14.py` |
| CAIN-INV-1048 | 14.0 AGENT OBSERVABILITY FABRIC ==================================== I | 2 | `scripts/cluster14/cain_agentic_observability_14.py` |
| CAIN-INV-1052 | 14.0 AGENT SKILL SECURITY ENGINE ===================================== | 2 | `scripts/cluster14/cain_agent_skill_security_14.py` |
| CAIN-INV-1062 | 14.0 COMPUTER-USE / BROWSER AGENT CONTROL ENGINE ===================== | 2 | `scripts/cluster14/cain_computer_browser_agent_14.py` |
| CAIN-INV-1149 | Developer experience content -- the hero quickstart and the docs hub | 2 | `platform-gateway/devx.py` |
| CAIN-INV-1158 | Action risk: how dangerous is the action itself, independent of how it | 2 | `platform-gateway/action_risk.py` |
| CAIN-INV-1194 | Epoch 6.7: REAL environmental attack campaign | 2 | `platform-gateway/cain_epoch6_real_campaign.py` |
| CAIN-INV-1213 | Product pages and the evidence library (cain_ecosystem_pages): /produc | 2 | `platform-gateway/routers/ecosystem_pages.py` |
| CAIN-INV-1236 | E22 incident forensics (spec §27) | 1 | `cain/e22/forensics.py` |
| CAIN-INV-1303 | 14.0 CAUSAL AGENT TRAJECTORY ENGINE ================================== | 2 | `scripts/cluster14/cain_agent_trajectory_14.py` |
| CAIN-INV-1337 | Epoch 11.15-11.21: world-model calibration (verified experience only), | 2 | `clawx/control_plane/reliability.py` |
| CAIN-INV-1430 | 14.0 AGENT INTENT & GOAL INTEGRITY ENGINE ============================ | 2 | `scripts/cluster14/cain_goal_intent_integrity_14.py` |
| CAIN-INV-1451 | 15 -- Goal/Plan Integrity REST API. - POST /fabric/plan/commit -- comm | 2 | `platform-gateway/plan_integrity_api.py` |
| CAIN-INV-1457 | 22.0 — Dispute / Forensic Engine and Economic Trust | 1 | `clawx/economic/forensics.py` |
| CAIN-INV-1519 | Symbolic policy verification for agent tool calls: first-order predica | 1 | `platform-gateway/cain42_symbolic.py` |
| CAIN-INV-1560 | Evolution 11 seeded property search (stdlib PRNG only; counterexamples | 1 | `cain/govproof/proptest.py` |
| CAIN-INV-1576 | Beginner-onboarding pages rendered from the canonical content module | 2 | `platform-gateway/pages.py` |
| CAIN-INV-1612 | 14.0 AGENT EVALUATION FABRIC ================================= Reprodu | 2 | `scripts/cluster14/cain_agent_evaluation_14.py` |
| CAIN-INV-1656 | 14.0 CONTINUOUS FRONTIER AI RESEARCH INTELLIGENCE & DAILY UPDATE ENGIN | 2 | `scripts/cluster14/cain_frontier_intelligence_14.py` |

**Same-project verification only. No third party has reviewed or reproduced these results.**

