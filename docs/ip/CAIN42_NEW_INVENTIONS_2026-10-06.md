# CAIN-42 New Invention Findings — deep codebase sweep (CONFIDENTIAL — FIRME AI)

**Date:** 2026-10-06 · **Method:** every major package was checked against both existing IP registers:
- `artifacts/valuation/CAIN42_IP_REGISTER.md`, 8 entries
- `artifacts/e42/.../E42_IP_MASTER_REGISTER.json`, 68 assets

About 20 packages, more than 150,000 lines, appeared in **neither** register. For each one I read its design statement and source and ran its tests.

**Nodes:** the four PBFT servers of each cluster all run the same CAIN container image built from this repository. Every node's technology is therefore in this sweep, and no node holds separate IP.

## Tests run for this sweep (2026-10-06, all passing)

| Package | Tests | Result |
|---|---|---|
| `cain/govfabric` (E15) | `tests/govfabric` | 159 passed |
| `cain/govruntime` (E04) | `tests/govruntime` | 100 passed |
| `cain/acp` (E02) | `tests/acp` | 201 passed |
| `cain/govnetwork` (E12) | `tests/govnetwork` | 26 passed |
| `cain/govbpf` (E13) | `tests/govbpf` | 28 passed |
| `cain/govcounterfactual` (E18) | `test_cain42_e18c_*` | 75 passed |
| `cain/govworld` (E16) | `test_cain42_e16_world_state.py` | 40 passed |
| `cain/trustnet` | `test_cain42_e32c_trustnet.py` | 8 passed |
| `cain45` hypervisor / confinement | `test_cain45_{hypervisor,escape,fail_closed,authority_gaps}.py` | 109 passed, 4 xfailed |
| `cain45/stopping.py` | `test_cain45_stopping.py` | 375 passed |
| `cain45/authoritative_state.py` | `test_cain42_evolution3_*` | 43 passed |
| **Total** | | **1,164 passed, 0 failed** |

## New patent-candidate inventions (5)

| ID | Invention | What it does | Code | Notes |
|---|---|---|---|---|
| N1 | **Quorum-certified programmable governance (GOV-IR)** | Governance rules are written in a small canonical language. Every server statically analyzes each rule for safety. A rule needs approval from k constitutional authorities and a 2f+1 quorum certificate, takes effect at a set governance epoch, and every decision it makes replays byte-for-byte. | `cain/govfabric/` | Closest prior art: policy-as-code (OPA, Cedar), smart-contract governance. The **replica-side static safety analysis + constitutional k-approval + quorum activation** combination is unusual. **Strong candidate.** |
| N2 | **Quorum-authorized kernel execution** | A governed decision becomes a quorum-signed execution authorization bound to the exact kernel (eBPF) program and the exact workload binary. The kernel program is narrowed to the authorized write scope, its loaded hash is checked, and the signed receipt commits to what the kernel actually observed. | `cain/govbpf/` | Prior art: Tetragon, Falco, KubeArmor (eBPF policy) and attestation systems. None found binds a **BFT-quorum authorization to a scope-narrowed, hash-verified kernel program and a kernel-observation receipt.** **Strong candidate.** Library plus lab; not on the live clusters. |
| N3 | **Prediction-bounded authorization (predictive world-state)** | A model's prediction is treated as a signed hypothesis bound to a quorum-certified world-state root and the model's identity and hash. It can only make a decision **stricter**, never looser. | `cain/govworld/` | Prior art: digital twins, model cards, risk scoring. The rule that predictions can only restrict, bound to a certified world root, is distinctive. **Candidate.** |
| N4 | **Authority Continuity Protocol (ACP)** | An action runs only if every server re-checks the authority chain at the same PBFT-ordered position and 2f+1 matching signed receipts accept it. A sealed tool then re-verifies the permit and refuses any argument that differs from what was authorized (confused-deputy guard). A local "allow" alone never executes anything. | `cain/acp/` | Prior art: PBFT, capability tokens. The continuity check **executed by every replica at the ordered position**, plus the sealed-tool argument binding, is a meaningful combination. **Candidate.** |
| N5 | **Counterfactual control quorum** | Before acting, alternative control strategies are simulated across bounded scenarios. Independent evaluators, with correlated evaluators merged into independence groups, vote. Hard constraints are separated from soft preferences, and a Pareto set of acceptable strategies is kept with the rejected ones recorded. | `cain/govcounterfactual/` | **Overlaps existing candidate #8** ("comparative control-selection proof") and #9 ("independence-aware quorum"). This package is their **implementation evidence**: it strengthens #8 and #9 rather than adding a new claim. |

## New engineering innovations (5)

| ID | Innovation | What it does | Code |
|---|---|---|---|
| N6 | Quorum-governed execution leases and reservations | Execution is a stateful process (propose → quorum → lease → reserve → execute → observe → verify → commit). Nothing executes without quorum-certified governance state. | `cain/govruntime/` |
| N7 | Zone-of-Decision agent hypervisor | An agent never holds execution authority. Its only two paths to an effect are confined code (bubblewrap, cgroup, no network) and MCPGate tool calls, and both re-check authority on every use. | `cain45/hypervisor.py`, `confine.py`, `zod.py` |
| N8 | Governed stopping | STOP, WAIT, ESCALATE and similar dispositions carry no authority. Combining them with a verdict always takes the more restrictive of the two, so "stop" can never become a loophole. | `cain45/stopping.py` |
| N9 | No-single-node authoritative state | One node may observe, cache or propose, but only a PBFT quorum can produce authoritative hypervisor and ZoD state. Every transition is state-root chained. | `cain45/authoritative_state.py` |
| N10 | Proof-carrying machine interaction with anti-Sybil independence | A receiving machine verifies the sender's governance proof without trusting its code. Trust updates discount colluding or same-owner sources. | `cain/govnetwork/`, `cain/trustnet/` |

## Not yet reviewed (next sweep)

These were not examined in this sweep:
- `cain45/l5` (about 120k lines across ~80 fabric modules: agency exchange, agent factory, execution mesh, institutions, learning loop, intent governance)
- `clawx/economic`, `clawx/control_plane`, `clawx/messenger`
- `cain/frontier`, `cain/e21`, `cain/e26`

Of these, `cain45/l5` is the most likely to hold more.

## Value (honest)

| | Before sweep | After sweep |
|---|---|---|
| Patent-level candidates | 9 | **13** (+N1–N4; N5 strengthens #8 and #9) |
| Engineering innovations | 14 | **20** (N5 is listed publicly as an innovation; it also strengthens #8 and #9) |
| IP register value (net, today) | ~$250k | **~$320k** (N1 ~$22k, N2 ~$22k, N3 ~$12k, N4 ~$14k, #8/#9 uplift ~$5k, N6–N10 ~$15k combined) |
| Technology asset value (Valuation A, base) | ~$250k | **~$275k** |

**Why Valuation A rises less than the register:** the asset valuation already counted these packages as *code* to rebuild. Registering them as inventions adds the value of a defensible, documented mechanism on top of that, but not the whole amount again (the no-double-counting rule).

**What would raise these further:**
- File provisionals on N1 and N2. These are the two strongest new candidates.
- Wire N2 to a real host with kernel attestation, or N1 into the hosted gateway.
- Get one outside party to reproduce any of them.

---

# Sweep 2: `cain45/l5` (2026-10-06)

**Method:** read the design statement of each of the ~45 l5 design modules, checked every one against the E42 register (68 assets) and the valuation register (none was covered), and ran each candidate's own tests.

**Tests (2026-10-06, all passing, 1,063 total):**

| Tests | Result |
|---|---|
| e7_world_state | 27 |
| e11 | 8 |
| e14 | 163 |
| e23_meta | 52 |
| l5_adaptive | 100 |
| l5_trajectory | 47 |
| e39_factory | 19 |
| e18 | 259 |
| e13 | 31 |
| e21 | 13 |
| e20 | 131 |
| e16 | 151 |
| e32 | 13 |
| l5_constitution | 49 |

## New patent candidates (5)

| ID | Invention | What it does | Code | Prior art / honesty |
|---|---|---|---|---|
| L1 | **Uncertainty-contracting authority horizon** | Every action carries a multi-dimensional consequence vector (security, data, financial, availability, delegation, irreversibility, cascade, blast, policy conflict, uncertainty). A per-trajectory budget is multiplied by (1 − uncertainty), so the more uncertain the world, the less the agent may do before it must be re-authorized. Prediction errors can only raise uncertainty, and nothing an agent reports can lower it. Property-tested monotone: more consequence or uncertainty never yields a looser verdict. | `cain45/l5/consequence_governance.py`, `world_state.py` | Related to N3 (prediction-bounded authorization), but a different mechanism (horizon contraction). Prior art: risk budgets, MPC receding horizon. **Strong candidate.** |
| L2 | **Autonomy vector with certificates and leases** | Autonomy is a 12-dimension vector, not one level. Each dimension has a current level, a maximum and a policy ceiling, gated by trust. A signed autonomy certificate binds one exact agent configuration to bounded authority. Leases expire, and an emergency human override exists. | `cain45/l5/autonomy.py`, `certificate.py`, `authority.py` | Prior art: SAE driving levels, capability tokens. Multi-axis certified autonomy for software agents is unusual. **Candidate.** |
| L3 | **Self-evolution that cannot self-authorize** | Any change the system proposes to its own architecture, policies or skills must pass simulation, adversarial testing, proof, conformance and canary. Adaptation is never authority. | `cain45/l5/meta_fabric.py`, `adaptive_governance.py`, `learning_fabric.py` | Prior art: CI/CD canaries, ML model governance. The rule that the system cannot authorize its own evolution, applied to agent governance, is distinctive. **Candidate.** |
| L4 | **Mission-to-organization compiler** | Compiles a mission into a machine organization (roles, capabilities, authority, policies, tools, memory), with every role's authority derived from and bounded by the mission, then simulated and red-teamed before it is built. | `cain45/l5/agent_factory*.py` | Prior art: multi-agent frameworks (CrewAI, AutoGen). Authority-bounded compilation is the distinguishing part. **Candidate.** |
| L5 | **4D reachability-bounded trajectory authorization** | For physical or spatial systems: predicted trajectories, reachable sets and interaction graphs feed a consequence field. "Reachability is not permission." A material change forces re-authorization, and anything unmeasurable is UNKNOWN, never benign. It governs proposals from autopilots and robots; it is not one itself. | `cain45/l5/spatial_autonomy.py`, `causal_world.py` | Prior art: NASA UTM / UAS traffic management, reachability analysis. Governance-layer framing for AI proposals. **Candidate (physical AI).** |

## New engineering innovations (9)

| ID | Innovation | Code |
|---|---|---|
| L6 | Taint-surviving intent provenance: a message is not an instruction until its provenance is verified, and taint survives derivation. Prior art: Google DeepMind CaMeL, information-flow control. **Not patentable broadly.** | `intent_governance.py` |
| L7 | Governed capability supply chain: discovery, trust, authority and authorization are separate states. | `capability.py` |
| L8 | Decision-integrity governance: reasoning may propose, evidence must support. | `decision.py` |
| L9 | Governed scientific discovery: hypotheses and experiments under authority. | `discovery_fabric.py` |
| L10 | Machine-native institutions. | `institution_fabric.py` |
| L11 | Continuous trajectory governance: a hash-linked authorization over the evolving trajectory. | `trajectory_governance.py` |
| L12 | Governed learning loop over real governed actions. | `learning_loop.py` |
| L13 | 4D causal world intelligence. Overlaps N3; listed for completeness. | `causal_world.py` |
| L14 | Spatial and physical trust path (E15). | `spatial_physical.py` |

## Value after sweep 2 (honest)

| | After sweep 1 | After sweep 2 |
|---|---|---|
| Patent candidates | 13 | **18** |
| Engineering innovations | 20 | **29** |
| IP register value today | ~$320k | **~$380k** |
| IP maximum defensible | ~$1.0M | **~$1.35M** |
| Technology asset value (A, base) | ~$275k | **~$290k** |

Per-candidate value today / maximum:
- L1: $15k / $80k
- L2: $10k / $60k
- L3: $10k / $60k
- L4: $8k / $50k
- L5: $10k / $70k (physical-AI relevance)
- L6–L14 combined: $7k / $30k

**Diminishing returns:** a buyer does not pay linearly for 47 mechanisms that share one kernel. Many l5 fabrics are TESTED libraries layered on the same E8 kernel, so their value is mostly as a package.

---

# Sweep 3: Node 1 gateway and off-repository code (2026-10-06)

## Off-repository code on Node 1 (45.76.60.231)

| Location | What it is |
|---|---|
| `dagev-x960o26s` (818k lines) | Snapshot of this repository at commit 156e87b8 |
| `cain-release`, `cain-evo-out`, `cain-ops/forensic_snapshot_*` | Copies of gateway and PBFT modules |
| `cain-scratch45` | Withdrawn duplicate hypervisor prototype |
| `pgdeps` | Third-party libraries |
| `tlc-work` | TLA+ PBFT commit-safety model plus a counterexample trace. This is a verification asset, not an invention. |

**Result: no new inventions off-repository.**

**No AGI on Node 1:** no model weights, no training code. The autonomous loops (Sentinel, adversarial worker, control loop, governance learning) are rule-driven automation.

## Unregistered gateway mechanisms

These are IP Evolutions 1–13, the moat engines and the PBFT DAG. Tests were re-run on 2026-10-06: **2,053 passed**. Two tests failed once and passed on rerun, so they are flaky, not broken.

### Patent candidates (3)

| ID | Invention | Code | Tests |
|---|---|---|---|
| G1 | **Governance contract fabric.** One signed, versioned contract binds identity, capability, conditions and evidence across products (RIG, OpenShell, MemVault, SCITT), with a clean-room offline verifier. | `cain_governance_contract.py`, `contract_verify_offline.py` | 1,139 |
| G2 | **Continuous governance attestation.** A verification that held yesterday is not trusted today: a governance bill of materials and change detection automatically demote any attestation whose inputs changed. | `cain_governance_attestation.py` | 128 |
| G3 | **Governance research fabric.** Multi-step attack graphs, an independent oracle, minimal counterexamples and an append-only regression corpus, so governance gets attacked systematically and never regresses silently. | `cain_governance_research.py` | 39 |

### Engineering innovations (9)

| Innovation | Code | Tests |
|---|---|---|
| Governance compiler (source → typed AST → canonical IR), with clean-room verifier. Overlaps N1. | `cain_governance_compiler.py` | 101 |
| Mandatory governance packages at protected boundaries | `cain_governance_package_runtime.py` | 56 |
| Predictive contract forecasting. Overlaps L1/N3. | `cain_contract_forecast.py` | 50 |
| Governance learning: next-attack prediction and tighter-rule proposals. Overlaps L3. | `cain_governance_learning.py` | 230 |
| Differential governance assurance and replay | `cain_governance_assurance.py`, `cain_contract_assurance.py` | 205 |
| Sentinel autonomous containment loop | `cain_sentinel.py` | 15 |
| Epistemic Byzantine swarm defense | `cain_epistemic_swarm_defense.py` | 40 |
| Kernel self-defense subsystem | `cain_kernel_self_defense.py` | 24 |
| DAG-assisted PBFT dissemination with causal evidence. Prior art: Narwhal. | `cain_pbft_dag.py` | 26 |

## Value after sweep 3

| | After sweep 2 | After sweep 3 |
|---|---|---|
| Patent candidates | 18 | 21 |
| Engineering innovations | 29 | 38 |
| IP value today | ~$380k | ~$430k |
| IP maximum defensible | ~$1.35M | ~$1.6M |
| Technology asset value | ~$290k | ~$300k |
| Company value | ~$2.3M | ~$2.4M |

Per-item value today / maximum:
- G1: $15k / $80k
- G2: $10k / $60k
- G3: $10k / $60k
- 9 innovations combined: $15k / $70k

**Why not "hundreds" or an $8M maximum:**
- The repository holds about 2,000 Python modules, but most are integration code, scaffolding, demos, evidence builders, or duplicates (`cain/substrate` alone duplicates about 224k lines).
- After three sweeps there are 59 registered mechanisms in total: 21 patent candidates and 38 engineering innovations.
- Every further package examined has mostly been layers built on these same mechanisms. A buyer pays for distinct mechanisms, not module counts.
- An $8M IP maximum would need granted patents plus revenue attributable to them.

---

# Sweep 4: ClawX, Frontier, E21/E26 and cluster tooling (2026-10-06)

Tests re-run on 2026-10-06, **267 passed**:

| Tests | Passed |
|---|---|
| claims liveness + registry v2 | 15 |
| clawx_economic | 95 |
| clawx21 messenger | 78 |
| trust field | 9 |
| failure domains | 15 |
| software attestation | 17 |
| PBFT evolution 1 (fuzzer) | 38 |

## Patent candidate (1)

| ID | Invention | Code |
|---|---|---|
| P22 | **Liveness-bound signed public claims.** Every public claim is signed and tied to its evidence. Any claim that asserts present operation is automatically re-issued as NOT ESTABLISHED unless a fresh (≤ 2 h) signed, hash-chained operational proof shows a committed write with a verified quorum certificate. The website therefore cannot keep saying "live" after the system stops. | `scripts/cain42_bft/build_public_claims.py` (`LIVENESS_CLAIMS`), `hourly_proof.py`, `verify_claims.py` |

Prior art: status pages, transparency logs, certificate expiry. The distinctive part is the binding of marketing and assurance claims to cryptographic liveness proofs, with automatic demotion.

## Engineering innovations (8)

| Innovation | Code | Notes |
|---|---|---|
| Economic mandate fabric with continuous economic red team | `clawx/economic/` | Prior art: Google AP2 "mandates" (2025). Not a broad patent. |
| Action-bound approval cards (an approval binds one exact action, never "this conversation") | `clawx/messenger/approval_cards.py` | |
| Channel-bound identity with verified cross-channel linking | `clawx/messenger/channel_identity.py` | |
| Structural-first message prompt-injection firewall | `clawx/messenger/message_security.py` | Heavy prior art. |
| Failure-domain graph and quorum-independence proof | `scripts/cain42_bft/failure_domains.py` | Strengthens #9. |
| Software measurement of running BFT replicas (not hardware attestation) | `scripts/cain42_bft/software_attestation.py` | |
| Byzantine-member PBFT message fuzzer, using a real pinned key | `scripts/cain42_bft/pbft_fuzz.py` | |
| Trust debt ledger with trust-state-root lineage and governed recovery | `clawx/control_plane/trust_field.py` | |

## Totals after 4 sweeps

**22 patent candidates + 46 engineering innovations = 68.** About 4,547 tests passed across the sweeps.

| | Today | Maximum defensible |
|---|---|---|
| IP portfolio | ~$450k | ~$1.7M |
| Company | ~$2.4M (unchanged: the increment is below the estimate's resolution) | |

**Coverage:** every package with substantial code has now been examined. What remains is integration, websites, SDK wrappers, evidence builders and duplicates.
