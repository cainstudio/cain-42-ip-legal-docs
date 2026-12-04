# Patent Filing Priority — CAIN-42 / FIRME AI CORPORATION
**Date:** 27 November 2026 · **Prepared by:** AI analyst working inside the repository
**Status:** engineering triage and filing plan. **Not legal advice. No patentability, novelty or freedom-to-operate opinion.** A registered patent attorney and a prior-art search are required before filing.

> **The raw number is 349 patent candidates** in `artifacts/ip/CAIN42_INVENTION_ATLAS.json` (atlas 2026-10-14). They collapse into roughly **30 patent families**, because most entries are implementation variants of the same mechanism. The full 349-row inventory is in `docs/ip/PATENT_CANDIDATE_LIST_2026-11-27.md`.

---

## Bottom line

1. **File the four already-drafted provisionals first.** PP-03 is the most time-sensitive; PP-01, PP-02 and PP-04 have US grace-period deadlines in Sep–Oct 2027. Packets already exist in `docs/ip/filing/`.
2. **File 12 new provisionals within 30–60 days** for the Nov-2026 mechanisms that are not in the October drafts: OMEGA seal, cross-process JIT/revocation, governed revocation lift, governed shared memory, cross-domain memory grants, equivocation anchoring, verifiable erasure/compaction, selective disclosure, batched PBFT anchoring, cross-host epoch rotation, certificate-carrying identification, and Byzantine independence/quorum law.
3. **File 8–12 more within 6–12 months** (effect–intent reconciliation, drift/sweep/lease, delegation attenuation, MCPGate, trust kernel, salami defense, causal authority graph, execution-binding-at-commit, compliance/WORM notary).
4. **Do not patent** the heuristic scanner (FALSEWORK), the fix-and-prove workflow (KEYSTONE), the UI/portal, pricing, or the generic “AGI–RSI superorganism” name. Protect those by trademark, trade secret and defensive publication.

**Filing cost at micro-entity rates:** $65 per provisional. Four drafted = **$260**. Twelve more = **$780**. Attorney review is the real cost ($2k–$7k per application); use the USPTO Pro Bono Program or a law-school clinic if cash is tight. Non-provisionals within 12 months are $10k–$20k each with counsel.

**Assignment:** file as the inventor (Vincent Noriega, plus any actual co-inventors), then record an assignment to **FIRME AI CORPORATION** at the USPTO Assignment Center. The IP assignment register is still unchecked; do not file in the company’s name until the assignment is executed or counsel directs it.

---

## Deadlines and disclosure risk

| Family | First public disclosure | US deadline (1-year grace) | Foreign rights |
|---|---|---|---|
| PP-03 GOV-IR governance | name + one sentence only (2026-10-06) | file **first**, before more detail | **may still be available — file first** |
| PP-01 quorum-committed snapshots | ~2026-09-29 | ~2027-09-29 | likely lost |
| PP-02 mission attenuation | 2026-10-05 | ~2027-10-05 | likely lost |
| PP-04 quorum-authorized kernel execution | 2026-10-05 | ~2027-10-05 | likely lost |
| OMEGA seal / memory / new E3xx–E4xx | published in evidence bundles on the sites, Nov 2026 | ~Nov 2027 | likely lost; file before more detail |

The evidence bundles are public disclosures. Do not publish more implementation detail on the new mechanisms before filing.

---

## Tier 0 — file now (already drafted)

### PP-03 — Byzantine-replicated programmable governance with replica-executed static safety analysis
- **Code:** `cain/govfabric/` (IR, analyzer, registry, replication, engine, compose, proof, federation); 159 tests.
- **Claim sketch:** a straight-line governance language with exactly decidable structural safety; every replica re-runs the analyzer inside the replicated transition; a Byzantine proposer cannot attach a forged “safe” analysis; quorum-certified lifecycle; immutable constitution re-checked at every decision.
- **Why first:** only its name was published, so foreign rights may still exist. File before anything else.
- **Packet:** `docs/ip/filing/PP-03/`.

### PP-01 — Quorum-committed authorization snapshots for low-latency BFT authorization
- **Code:** `platform-gateway/governance_snapshot.py`, `fabric_control_plane.py`, `cain_pbft_engine_33.py`.
- **Claim sketch:** commit a short-lived authorization snapshot by 2f+1 signatures; issue permits inside the verified snapshot without a new consensus round; defer non-permits asynchronously; force BLOCKED if a permit’s ordering is deferred/missing/unverifiable; post-commit stages may only add denials.
- **Why:** the latency/security trade-off is the core commercial claim.
- **Packet:** `docs/ip/filing/PP-01/`.

### PP-02 — Monotonic goal-attenuation lattice over an owner-signed mission
- **Code:** `cain/govmission/` (`lineage.py`, `objective.py`, `ledger.py`), `platform-gateway/mission_stage.py`; 40/40 attack scenarios blocked.
- **Claim sketch:** derive the root objective from a signed Mission Governance Object; every subgoal/plan/action must attenuate on capabilities, risk, scope, outcomes, constraints and budgets; optimization signals have no effect; any malformed input denies.
- **Why:** solves “the agent invented a subgoal to disable monitoring.”
- **Packet:** `docs/ip/filing/PP-02/`.

### PP-04 — Quorum-authorized, scope-narrowed kernel execution with kernel-observation receipts
- **Code:** `cain/govbpf/`, `cain/ebpf_enforcer.py`; 28 tests; zero-import verifier.
- **Claim sketch:** 2f+1-signed execution authorization bound to a compiled eBPF program hash, workload binary and write scope; compile narrowed; verify loaded hash before spawn; kill on enforcement loss; signed receipt of kernel observations.
- **Why:** binds a distributed authorization to the exact kernel program.
- **Packet:** `docs/ip/filing/PP-04/`.

---

## Tier 1 — file within 30–60 days (12 new families)

### 1. OMEGA SEAL — numbered, single-use, per-decision authorization receipt
- **Code:** `platform-gateway/cain_omega_seal.py`, `fabric_control_plane.py`, `routers/omega_lab.py`.
- **Claim sketch:** issue an Ed25519-signed seal over a canonical decision record; bind a globally numbered sequence and label; allow redemption exactly once within a short TTL; refuse if the verdict is not ALLOWED, blocked, enforcing, or any deny/hold/error stage is present; bind the seal to the signed record hash.
- **Why now:** it is the commercial “receipt” and is already live on every gateway decision. It is the clearest patentable unit in the stack.
- **Prior-art risk:** transparency receipts (SCITT), signed audit logs, single-use tokens. The combination with a decision record and a numbered redemption ledger is the differentiator. **Yellow.**

### 2. Cross-process single-use JIT capability with shared nonce ledger and immediate revocation epoch
- **Code:** `cain/jit_capability.py` (shared SQLite nonce store, `CAIN_JIT_NONCE_DB`), E343-G/E344-P/E345-R.
- **Claim sketch:** a short-TTL capability token consumed once via an atomic `INSERT OR IGNORE` in a shared nonce store; a per-call revocation epoch checked against the same store; a revoked principal’s token is refused before the nonce claim; cross-process replay returns a typed refusal.
- **Why:** closes the single-process replay gap; measured at 0 post-fence reads.
- **Prior-art risk:** OAuth token revocation, JWT `jti`, capability tokens. The combination with a shared nonce ledger and per-call epoch is the claim. **Yellow.**

### 3. Governed revocation lift: threshold-signed, epoch-bound, time-boxed, quota-limited, policy-bound
- **Code:** `cain/jit_capability.py`, E346-L/E350-G/E352-Q/E353-P/E354-P/E360-R/E357-A/E358-C.
- **Claim sketch:** lift a live revocation only with two distinct external approvers over the exact epoch; at most 300 s; one lift per epoch; lifetime and rolling-window quotas; a separate policy-admin key signs the policy; every lift is a v2 policy-bound entry in an append-only hash-chained ledger; the lift is refused if a PBFT anchor cannot commit it.
- **Why:** recovery is the hard part of a kill switch; this is a complete, tested contract.
- **Prior-art risk:** break-glass access, multi-approval workflows. The epoch/quota/policy-binding combination is the differentiator. **Yellow.**

### 4. Governed shared memory with a memory-authority firewall
- **Code:** `cain/cain2027/e380m`, `e381m`, `e383m`; `cain/memory.py`.
- **Claim sketch:** per-tenant append-only signed log; every record carries writer identity, confidence, provenance and `grants_authority:false`; an action gate refuses any action whose only justification is memory; cross-mission reads are explicit; conflicts are shown, never auto-resolved.
- **Why:** the “one memory” pillar; the no-authority invariant is the patentable safety property.
- **Prior-art risk:** agent memory (Mem0, Zep), audit logs. The authority-firewall combination is the differentiator. **Yellow.**

### 5. Cross-domain federated memory with signed, scoped, revocable grants and inclusion proofs
- **Code:** `cain/cain2027/e382f`, `e384f`, `e386f`, `e387f`.
- **Claim sketch:** a grantor signs a read grant bound to grantee, kinds, mission, expiry and scope; the reader gets only matching records with inclusion proofs; revocation and nonce replay survive restart; cross-domain writes are refused; conflicts are surfaced and contested facts are audited first.
- **Why:** lets two companies share agent context without merging trust domains.
- **Prior-art risk:** OAuth scopes, data-sharing agreements. The signed grant + inclusion proof + revocation durability is the claim. **Yellow.**

### 6. Memory equivocation detection via an external head anchor and freshness window
- **Code:** `cain/cain2027/e382`, `e385`, `e387`, `e388`, `e389`.
- **Claim sketch:** anchor the tenant chain head in an independent quorum at an interval; detect a self-consistent fork or rewind by comparing the served head to the anchored head; serve the anchored prefix or an inclusion proof when freshness cannot be proven; bound the unanchored suffix.
- **Why:** a local hash chain cannot detect a store that serves two valid histories; this is the missing control.
- **Prior-art risk:** transparency logs, bitemporal databases. The agent-memory fork/rewind framing is the differentiator. **Yellow/Green.**

### 7. Verifiable compaction and key-level erasure with a prefix-root certificate
- **Code:** `cain/cain2027/e392m`, `e393m`, `e394m`.
- **Claim sketch:** encrypt each record with a per-record key; destroy the key and issue a signed destruction receipt; compact a certified prefix, delete the payload, `VACUUM`; publish a signed certificate binding `{from, to, count, prefix_root, tail_hash}`; an auditor reproduces the prefix root from a small pre-deletion commitment.
- **Why:** resolves “delete the data” vs “keep the audit trail” with cryptography.
- **Prior-art risk:** secure deletion, Merkle logs. The prefix certificate + retained suffix link is the claim. **Green/Yellow.**

### 8. Field-level selective disclosure with client-enforced scope and revocation freshness
- **Code:** `cain/cain2027/e395m`, `e397m`, `e398m`.
- **Claim sketch:** commit each record field-by-field under a signed Merkle root; serve only fields allowed by a signed grant with inclusion proofs; the client verifies the grant subject/expiry, rejects any field outside scope, requires completeness, and verifies the proofs; the client re-checks revocation at a policy-defined interval, so a cached grant’s exposure is bounded by its TTL.
- **Why:** the only way to show an auditor a decision without leaking the payload.
- **Prior-art risk:** selective disclosure, BBS+, Merkle proofs. The client-enforced grant + revocation freshness is the claim. **Green/Yellow.**

### 9. Synchronous batched PBFT anchoring with per-entry inclusion proofs and leased crash recovery
- **Code:** `cain/jit_batch_queue.py`, `cain/jit_receipt_store.py`, E362-B/E368-B/E373-D/E374-L/E377-R/E378-Q.
- **Claim sketch:** queue statement commitments; one leader claims a batch under a lease; commit the batch Merkle root in one PBFT round; write per-entry inclusion proofs; each process commits its ledger row under a serialized transaction; an expired batch is reclaimed with the same batch id and root; a receipt store records every anchor attempt and exposes duplicate digests.
- **Why:** reduces anchor cost 4× while keeping each entry independently verifiable; crash recovery is measured.
- **Prior-art risk:** batch notarization, Merkle logs, leased queues. The synchronous batch + proof + recovery combination is the claim. **Yellow.**

### 10. Cross-host epoch-root rotation with remote-only verification
- **Code:** `cain/cain2027/e399r`, `e400r`, `e402r`.
- **Claim sketch:** each epoch header commits the previous root; sign and notarize each header; replicate to a second host; verify only the remote copy (entries, per-epoch proofs, root chain, receipts) while the local replica is treated as unavailable.
- **Why:** proves the remote replica is sufficient, not just a backup.
- **Prior-art risk:** transparency log rotation, key transparency. The cross-host remote-only verification is the claim. **Green/Yellow.**

### 11. Certificate-carrying exact identification with class-complete certificates and contamination-priced audits
- **Code:** `cain/cain2027/e306`–`e354` (E306, E310–E318, E324, E331-T, E332, E333, E334, E335, E336, E338, E339, E340-P, E343, E346, E348, E350, E353, E354, E358, E361-R, E368-X, E369-U, E372-N/T, E375, E376-M).
- **Claim sketch:** identify a rule from noisy labels; build a certificate over the declared hypothesis class; accept only after an independent audit of the certificate; price the audit as a minimax schedule over certificate families; detect in-class drift with the certificate and out-of-class drift with a rotating sweep; recover only through a certificate-gated candidate.
- **Why:** the deepest, most novel algorithmic family; it has sealed, replicated results and a clear system framing.
- **Prior-art risk:** active learning, version spaces, equivalence queries, group testing. The certificate + contamination-priced audit + class-complete construction is the claim. **Yellow; Alice risk must be managed by tying to a technical system.**

### 12. Byzantine independence measurement, quorum law and common-mode recovery
- **Code:** `cain/cain2027/e356`, `e359`, `e360`, `e362`, `e363a`, `e366`, `e367`, `e368`, `e368a`, `e370`, `e371a`.
- **Claim sketch:** measure whether oracle members fail independently; enforce `n > 2m` with an independent audit quorum; detect common-mode error by shared-row correlation; attribute and repair a lost quorum with an independent anchor; refuse to repair when the anchor shares the corruption.
- **Why:** every vendor claims “multi-agent”; almost none can answer “what happens when two agents collude or share a fault?”
- **Prior-art risk:** BFT quorum theory, correlation analysis. The measurement + repair + audit-quorum combination is the claim. **Yellow.**

---

## Tier 2 — file within 6–12 months

1. **Effect–intent reconciliation** — signed proposal/decision/effect comparison; detects unauthorized effects, silent failures, orphan effects/decisions, parameter substitution, double effects (`e384m`).
2. **Drift detection with certificate + rotating sweep + lease** — bounded detection latency, re-verify before use (`e353`, `e358`, `e363l`, `e364`, `e369`, `e372t`, `e375`, `e376m`).
3. **Delegation attenuation with parent-bound signatures and root revocation** — fields narrow, expiry cannot grow, revoked root kills descendants (`e401m`, `cain/identity_federation/`).
4. **MCPGate default-deny with per-call JIT permits** — tool policy, replay prevention, quarantine, budget (`cain/mcp_proxy.py`, E343-G).
5. **Trust kernel 16-stage causal execution context** — canonical JSON, Ed25519 attestation, Merkle roots, 26 invariant checks (`cain_trust_kernel.py`). Broad; prior art heavy.
6. **Salami/trajectory continuity** — cumulative sliding-window authority budget, hash-chained events, semantic drift (`CausalTrajectorySecurityEngine`).
7. **Causal authority graph anomaly detection** — orphan authority, unexpected delegation, escalation, trust laundering, identity/resource substitution, cross-tenant leakage, causal discontinuity.
8. **Execution binding re-derived at commit** — 16-field digest signed into decision receipt and single-use commit token; recompute at commit; record per-field drift (E2 C1).
9. **Use-index certificates without total order** — at most k uses across replicas; quorum intersection; f+1 proof to move index (E2 C2; prior art strong).
10. **Compliance/WORM notary** — RFC 3161 timestamp + hash chain + offline verifier for Article 12/19 records (`cain.worm_export`, compliance engine).
11. **Temporal trust decay and asymmetric recovery** — half-life decay, negative dominance, hysteresis, domain isolation. Math-heavy; file only with a system claim.
12. **Physical/world-bound authorization** — reality dependency graph, actuation guard, drone airspace. **Simulated only**; file only when real hardware evidence exists.

---

## Tier 3 — do not patent (trademark, trade secret or defensive publication)

- **FALSEWORK heuristic scanner** — static-analysis prior art is dense; the rules are visible in the outputs. Protect the brand and the signed-bundle workflow, not the regex list.
- **KEYSTONE fix-and-prove workflow** — a business/software workflow; likely abstract. Trademark “KEYSTONE”; keep the implementation as trade secret.
- **UI, portal, 400 layouts, pricing pages** — design/trademark, not patent.
- **“AGI–RSI superorganism”** — a name/identity; trademark, not patent. Do not file an abstract “AGI” claim.
- **RSI algorithms as pure math** — Alice risk; publish defensively or keep as trade secret. File only the concrete system that uses them.
- **Insurance/actuarial underwriting** — business method; no insurer behind it yet.
- **Agent marketplace / metering** — business method; crowded.

---

## Coverage of the 349 candidates

| Domain | Candidates | Patent families in this plan |
|---|---:|---|
| GOVERNED_MEMORY | 90 | shared memory/no-authority, cross-domain grants, equivocation, erasure, disclosure, AETHER-33, memory firewall |
| BYZANTINE_CONSENSUS | 87 | snapshots (PP-01), batch anchoring, epoch rotation, quorum law, federation, settlement, DAG, use-index |
| AGENT_IDENTITY_AND_CAPABILITY | 69 | JIT capability, revocation epoch, revocation lift, delegation attenuation, passport, agent hypervisor |
| CRYPTOGRAPHIC_EVIDENCE | 32 | OMEGA seal, receipt store, Merkle inclusion, WORM export, canonical digest |
| VERIFICATION_AND_ASSURANCE | 16 | clean-room verifier, meta-verifier, conformance, invariant checker |
| TOOL_AND_SUPPLY_CHAIN_GOVERNANCE | 14 | MCPGate, artifact attestation, skill supply chain, tool policy |
| PHYSICAL_AI_AND_WORLD_MODELS | 10 | world-bound authorization, actuation guard, reality graph (simulated) |
| EXECUTION_CONFINEMENT | 9 | sandbox, eBPF enforcement (PP-04), kill switch/quarantine |
| AGENT_ECONOMY | 7 | payment mandates, metered actions, insurance notary |
| ADVERSARIAL_AND_INJECTION_DEFENSE | 5 | collusion/common-mode, injection defense |
| GOVERNANCE_RUNTIME | 4 | GOV-IR compiler (PP-03), governance registry |
| PREDICTIVE_AND_PLANNING | 3 | blast radius, predictive trust, consequence governance |
| COMPLIANCE_AND_ASSURANCE | 2 | Article 12/WORM notary |
| TRUST_LIFECYCLE_AND_GRAPH | 1 | trust graph |

---

## Filing mechanics (short)

1. **Create a USPTO.gov account** and use Patent Center.
2. **Check micro-entity status** (income limit $262,380 for the period beginning 2026-09-15; verify on the day). Provisional fee **$65**; small $130; large $325.
3. **File as inventor**, not the company, until the IP assignment is executed. Name every actual inventor; do not omit co-inventors.
4. **Provisional first**, then a non-provisional or PCT within **12 months**. Put the deadline in a calendar.
5. **Record the assignment** to FIRME AI CORPORATION at the USPTO Assignment Center.
6. **Do not mark “patented”**; only “patent pending” after the receipt.
7. **Use the USPTO Pro Bono Program or a law-school clinic** for a free attorney review if cash is tight.

---

## What not to do

- Do not file a broad “AGI–RSI superorganism” or “governed AGI infrastructure” claim; it will be rejected as abstract.
- Do not publish more implementation detail on PP-03 or the new Nov-2026 mechanisms before filing.
- Do not list 349 provisionals. File **4 now + 12 next + 8–12 later**; the rest are variants, defensive publications or trade secrets.
- Do not claim “proven AGI” or “patented” in any filing, deck or page. The status line remains **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**.
