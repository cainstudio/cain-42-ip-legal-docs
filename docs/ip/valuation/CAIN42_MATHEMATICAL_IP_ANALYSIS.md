# CAIN-42 Mathematical IP Analysis (2026-10-04)

Classification:
- **S**: standard mathematics, correctly applied
- **C**: a combination of standard parts that may be new
- **N**: new mathematics

No mechanism was classed N.

| # | Mechanism | Where | Problem solved | Class | Reproduction | Assumptions and limits | Validated | Formally verified | Commercial value |
|---|---|---|---|---|---|---|---|---|---|
| 1 | PBFT, n=3f+1, quorum 2f+1, view change, checkpoints | `cain_pbft_engine_33.py`, `cain_pbft_dag.py` | ordering and agreement with 1 Byzantine replica | S (Castro–Liskov 1999) | hard to get right (the defect history proves it); the design itself is known | f=1; all replicas on one provider; mr-01 places 2 replicas on one host | yes: fault bundles, hourly proofs, documented bug fixes | model-checking of a fast path is claimed (Evo3); not re-run here | medium: certifies decisions |
| 2 | Merkle trees, inclusion and consistency proofs | `cain_scitt_clearinghouse.py` | tamper-evident append-only log | S (RFC 6962/9162) | easy | O(n) recompute per append (measured) | yes: offline verifier, live receipts | no | medium |
| 3 | Ed25519 signatures, RFC 8785 canonical JSON | throughout | authenticity, deterministic hashing | S | easy | key custody sits on one host | yes | n/a | basic hygiene |
| 4 | Argument-bound decision digest plus quorum certificate plus offline verification | `fabric_control_plane.py`, verifiers | prove *which call with which arguments* was authorised, and by whom | **C** | medium | prior art 2026: Notarized Agents, Actions with Receipts, Mandato, AP2 | yes, live | no | **highest in the repo** |
| 5 | Narrowing delegation and cascading revocation | `cain_rig_identity.py`, Evo7 z3 proof | authority can only shrink along a chain | C (macaroons, Biscuit, SPKI) | medium | proof covers a bounded model | yes (tests); z3 proof in CI (Evo7) | **partially**: bounded z3 | medium-high |
| 6 | Half-life trust decay, capped asymmetric update, hysteresis | `cain_trust_kernel.py` | trust that fades and recovers slowly | S (exponential decay, EWMA) | easy | weights and thresholds hand-picked, not fitted to data | unit tests only | no | low |
| 7 | Sliding-window cumulative budget ("salami") | trust kernel, continuous auth | sub-threshold exfiltration | S | easy | window and limit tuning | tests; a live bypass was fixed earlier | no | low-medium |
| 8 | Shannon entropy over votes or degrees | Epistemic Quorum, Cartel | measure disagreement or concentration | S | trivial | inputs come from the caller | unit tests | no | low |
| 9 | UCT / MCTS | VIGIL | lookahead over plan steps | S | trivial | toy rollout policy | unit tests | no | low |
| 10 | Logistic regression injection classifier | MemVault | detect prompt injection | S | easy | n=116 held out; recall 0.617 | measured | no | low-medium; competitors have far larger corpora |
| 11 | Sigma OR-proofs, bitwise range proofs, Pedersen-style commitments | `cain_zk_agent.py` | prove step values lie in a range without revealing them | S (CDS94 / Bulletproofs predecessors) | medium | linear proof size; a Python bignum group derived at runtime; no audit | unit tests | no | low today |
| 12 | Z3 linear-integer check | Proof-Carrying Code | prove an output stays within a limit | S | trivial | 3-variable toy | unit tests | yes, trivially | low |
| 13 | Kinematic limit checks | Actuation Guard | velocity, torque, geofence | S | trivial | no dynamics model | unit tests | no | low |
| 14 | Lattice / IR conformance for the governance compiler | Evo7/Evo8 | compiled policy never exceeds its source authority | C | medium | the lattice is self-defined | CI gate | bounded z3 | medium |
| 15 | Risk floor and blast-radius scoring | `trust_graph.py`, risk stage | rank how severe an action is | S (weighted sums, graph reachability) | easy | weights not calibrated on incidents | tests | no | low-medium |

## Findings
- The mathematics is **standard and mostly correctly implemented**. That is a strength for security and a weakness for IP.
- Defensible mathematical IP, if any exists, is in **#4, #5 and #14**: how standard primitives are composed into verifiable agent authority. Each is a **potential patent candidate, requiring professional prior-art and legal analysis**. The prior-art exposure is **high** for #4 and **medium** for #5 and #14.
- Several docs describe "Von Neumann entropy", "nonlinear MPC" or "zk-STARK". The code implements simpler versions or none. This is standard mathematics wrapped in CAIN terminology, and it should be described plainly.
- Validation is mostly in-repo tests. Nothing has been verified externally.
