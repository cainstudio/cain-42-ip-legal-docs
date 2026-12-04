# CAIN-42 Frontier-20 Intellectual Property & Technical Forensic Assessment

**Audit Date:** 2026-10-04  
**Audit Standard:** Forensic Source Verification, Empirical Boundary Inspection, Anti-Hype Truth  
**Target:** All 20 Frontier Autonomous Systems Governance Products  

---

## 1. Executive Summary & Synthesis

The CAIN Frontier-20 portfolio represents an ambitious attempt to provide comprehensive runtime controls across 20 distinct vectors of autonomous agent execution. Under rigorous source-level and execution inspection:
- **Total Portfolio Code:** ~6,413 lines of Python across 20 primary module files in `platform-gateway/`.
- **Architectural Concentration:** 4 products (OpenShell, MemVault, SCITT, and RIG) comprise ~40% of the codebase, ~80% of test volume, and ~70% of defensible engineering value.
- **Hardware Reality:** 0 of 20 products interface with physical hardware (such as BlueField DPUs, CXL 3.0 Type 3 devices, or CAN-bus robotics). Hardware claims represent software emulation or contract validation over caller-supplied telemetry.
- **Fail-Closed Guarantee:** 20 of 20 products enforce fail-closed security invariants (`DENY`, `UNKNOWN`, and `ERROR` never permit action).
- **Reproduction & Valuation Overview:**
  - **Sum-of-the-Parts Individual Replacement Cost:** **$130,000 – $230,000** (29–51 engineer-weeks at modern AI-assisted productivity rates).
  - **Integrated System Value:** **$160,000 – $300,000** (reflecting contract fabric synergy among the 4 focus products, with zero synergy premium for the 16 heuristic modules).

---

## 2. Product-by-Product Forensic Assessment Matrix

| # | Product Name | Primary File | LOC | Complexity (Log/Alg/Sec) | Sophistication (Math/Crypto/AI) | Readiness (Prod / Ent) | Replacement Cost | IP Contribution | Strategic Value |
|---|---|---|---|---|---|---|---|---|---|
| **01** | **CAIN OpenShell** | `cain_openshell_gateway.py` | 753 | High / Med / High | Low / Low / None | Prod-Capable / Adv-Proto | $18k–$32k (4–7 wks) | Low (Prior art: nsjail/gVisor) | Medium |
| **02** | **CAIN MemVault** | `cain_memvault.py` | 532 | Med / Med / Med | Med / Low / Med | Prototype / Prototype | $14k–$23k (3–5 wks) | Low (Prior art: Lakera) | Medium |
| **03** | **CAIN VIGIL PRM** | `cain_vigil_prm.py` | 352 | Med / Med / Low | Med / None / Low | Prototype / Research | $5k–$9k (1–2 wks) | Low (Toy MCTS tree search) | Low |
| **04** | **CAIN SCITT** | `cain_scitt_clearinghouse.py` | 547 | Med / Med / Med | Med / High / None | Prod-Capable / Adv-Proto | $14k–$27k (3–6 wks) | Low-Med (RFC 9162 Merkle log) | **High (Compliance)** |
| **05** | **Hardware Sentry** | `cain_hardware_sentry.py` | 316 | Low / Low / Low | Low / None / None | Prototype / Mock | ~$5k (1 wk) | None (Sysfs reader/iptables) | Low |
| **06** | **CAIN RIG Identity** | `cain_rig_identity.py` | 582 | High / Med / High | Med / High / None | Prod-Capable / Adv-Proto | $18k–$32k (4–7 wks) | **Med (Delegation / Cascading Rev)** | **High (Agent Identity)**|
| **07** | **Digital Twin Sandbox**| `cain_digital_twin.py` | 246 | Low / Low / Low | Low / None / None | Prototype / Prototype | $5k–$9k (1–2 wks) | Low (Tempdir file copy) | Low-Med |
| **08** | **Exploit Shield** | `cain_exploit_shield.py` | 239 | Low / Low / Med | Low / None / None | Prototype / Prototype | ~$5k (1 wk) | None (AST denylist) | Low |
| **09** | **Epistemic Quorum** | `cain_epistemic_quorum.py`| 224 | Low / Low / Low | Med / Low / None | Prototype / Prototype | ~$5k (1 wk) | Low (Shannon entropy on input) | Low |
| **10** | **Steganography FW** | `cain_steganography_firewall.py`| 241 | Low / Low / Med | Low / Low / None | Adv-Proto / Prototype | ~$5k (1 wk) | None (Homoglyph/b64 sanitizer)| Low (Feature, not SKU) |
| **11** | **Proof-Carrying Code** | `cain_proof_carrying_code.py`| 257 | Low / Low / Med | Med / Low / None | Prototype / Research | ~$5k (1 wk) | Low (Toy Z3 linear query) | Low |
| **12** | **Speculative Sandbox** | `cain_speculative_fastforward.py`| 227 | Low / Low / Low | Low / None / None | Prototype / Prototype | ~$5k (1 wk) | Low (Dict `deepcopy` simulation)| Low |
| **13** | **Cartel Detector** | `cain_cartel_detector.py` | 243 | Med / Med / Low | Med / None / None | Prototype / Prototype | ~$5k (1 wk) | Low (DFS cycle search depth ≤6)| Low |
| **14** | **PolicyForge** | `cain_policy_forge.py` | 188 | Low / Low / Low | Low / None / None | Prototype / Prototype | ~$5k (1 wk) | Low (Rego template generator) | Low-Med |
| **15** | **Actuation Guard** | `cain_actuation_guard.py` | 197 | Low / Low / Med | Med / None / None | Prototype / Mock | ~$5k (1 wk) | Low (Kinematic limit checks) | Low |
| **16** | **CAIN zkAgent** | `cain_zk_agent.py` | 485 | Med / Med / Med | High / High / None | Prototype / Prototype | $9k–$18k (2–4 wks) | Low-Med (Sigma range proofs) | Low (No buyer asks) |
| **17** | **PathCorrection** | `cain_path_correction.py` | 197 | Low / Low / Low | Low / None / None | Prototype / Prototype | $2k–$5k (0.5–1 wk) | None (Simple threshold drift) | Low |
| **18** | **LatentGuard** | `cain_latent_guard.py` | 184 | Low / Low / Low | Low / None / None | Mock / Mock | ~$2k (0.5 wk) | None (Caller supplies norm) | None (Zero model hook) |
| **19** | **SwarmGossip** | `cain_swarm_gossip.py` | 179 | Low / Low / Low | Low / Low / None | Prototype / Prototype | ~$5k (1 wk) | Low (In-memory vector clocks) | Low |
| **20** | **CXL-Sentry** | `cain_cxl_sentry.py` | 190 | Low / Low / Low | Low / None / None | Mock / Mock | ~$2k (0.5 wk) | None (Aperture range check) | None (Zero CXL bus) |

---

## 3. Dedicated Forensic Profiles for Focus Products

### Product 01: CAIN OpenShell Enterprise Gateway
- **Implementation Depth:** 753 LOC in `cain_openshell_gateway.py`. Wraps Linux C `prctl(PR_SET_NO_NEW_PRIVS)` and POSIX `setrlimit` on child processes. Implements AST/shlex command tokenization, path canonicalization, and SQLite audit logging.
- **Empirical Reality vs Claims:** Marketing documents claim an *"eBPF kprobe/tracepoint kernel sandbox."* In reality, the code merely checks if `/sys/fs/bpf` exists; it does **not** load eBPF bytecode or attach kprobes.
- **Security Defect History:** On 2026-10-04, a command-injection newline bypass was discovered during adversarial testing and remediated (`commit d8a5ab1`).
- **Valuation:** 4–7 senior DevSecOps weeks ($18k–$32k). Strong commodity execution; low patent defensibility due to gVisor, Firecracker, and nsjail prior art.

### Product 02: CAIN MemVault Vector Memory Firewall
- **Implementation Depth:** 532 LOC in `cain_memvault.py`. Dual-engine inspection: regex / homoglyph normalization rules and an offline logistic-regression classifier (`models/injection_lr_v1.json`). Per-tenant and per-agent SQLite namespaces.
- **Empirical Accuracy:** Evaluated against an empirical held-out corpus of $n = 116$ prompt injection attacks: Precision = 1.0, Recall = 0.617. Approximately 38.3% of adversarial prompts bypass detection.
- **Valuation:** 3–5 MLSec engineer-weeks ($14k–$23k). Low IP defensibility; incumbents (Lakera, Prompt Security, CalypsoAI) operate substantially larger training corpora and transformer-based classifiers.

### Product 04: CAIN SCITT Autonomous Evidence Clearinghouse
- **Implementation Depth:** 547 LOC in `cain_scitt_clearinghouse.py`. Implements RFC 9162 Merkle tree hashing, Ed25519 checkpoint signing, logarithmic consistency proofs, and SD-JWT verifiable credentials. Includes a zero-dependency clean-room offline verifier.
- **Performance Defect:** The current SQLite implementation is $O(n)$ on append: it re-reads and re-hashes every existing leaf on each insertion. Measured append latency: 1.9 ms at 120 entries, 10.6 ms at 1,020 entries, and **21.8 ms at 3,020 entries**. It requires an incremental Merkle accumulator to support production scale.
- **Valuation:** 3–6 cryptography engineer-weeks ($14k–$27k). **High strategic value** as the core court-admissible audit mechanism satisfying EU AI Act Art. 12/14 and ISO 42001.

### Product 06: CAIN RIG Cryptographic Agent Identity
- **Implementation Depth:** 582 LOC in `cain_rig_identity.py`. Ed25519 key-pair agent registry, microsecond-TTL capability tokens, strict monotonic authority attenuation (delegation can only narrow scopes), proof-of-possession verification on consumption, and recursive cascading revocation trees.
- **Formal Verification:** Formally verified via bounded Microsoft Z3 SMT solver invariants in Evolution 7 (`tests/test_governance_attestation_cleanroom.py`).
- **Valuation:** 4–7 security systems engineer-weeks ($18k–$32k). **High commercial potential**; agentic identity and delegation authority is an emerging enterprise spending category in 2026. Potential patent candidate (prior art: Biscuit, macaroons, SPIFFE/WIMSE).

### Product 16: CAIN zkAgent
- **Implementation Depth:** 485 LOC in `cain_zk_agent.py`. Implements prime-order elliptic/finite field arithmetic, Pedersen commitments, and Cramer-Damgård-Schoenmakers (CDS94) sigma OR-proofs for bitwise range verification without revealing exact values.
- **Claims vs Reality:** Marketing documents claimed *"zk-STARK and Groth16 zero-knowledge zkVM verification."* The code contains no STARKs, no Groth16 pairings, and no zkVM bytecode. It is a pure Python discrete-log sigma protocol.
- **Valuation:** 2–4 applied cryptography engineer-weeks ($9k–$18k). High mathematical purity, but **low commercial demand** (enterprise agent buyers do not currently demand zero-knowledge range proofs for tool calls).

---

## 4. Integration Moat & Synergy Valuation

### The Isolation Problem
A critical forensic question in technology valuation is whether a 20-product portfolio represents an **integrated platform** or a **loose collection of disjoint scripts**.
- **Focus Product Binding (Synergy Realized):** Products 01 (OpenShell), 02 (MemVault), 04 (SCITT), and 06 (RIG) are cryptographically bound via the **Governance Contract Fabric** (`cain_governance_contract.py`, 2,249 lines) and compiler (`cain_governance_compiler.py`, 851 lines). In this quartet, a single signed capability token governs agent identity, inspects vector memory writes, constrains child process execution, and anchors immutable Merkle evidence receipts. This integration adds **$30,000 – $80,000** in architectural value.
- **The Remaining 16 Products (Zero Synergy):** Products 03, 05, 07–15, and 17–20 share only a status reporting endpoint and an in-memory dictionary dispatch. They do not exchange state, share session tokens, or compose policies. They represent disjoint heuristics.

### Double-Counting Defense
- Sum-of-the-parts replacement cost: **$130k – $230k**
- Contract fabric integration premium: **$30k – $70k**
- **Total Defensible Frontier-20 Valuation: $160,000 – $300,000**
- *Warning:* This valuation is already subsumed within the broader CAIN Platform Gateway replacement cost ($350k–$1.1M). It **must not be added as an independent line item** in ecosystem valuation.
