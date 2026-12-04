# CAIN-42 — IP Forensic Master

**Not legal advice. Not a valuation opinion. Engineering forensic analysis; patentability and
valuation require professional counsel and auditors.** Every figure below carries its assumption.

## 1. What the repository actually contains (measured)
- 7,160 Python files; 436,857 LOC; 511 test files; 372 published evidence bundles; 421 docs.
- E20–E26 governance substrate (`cain/e2x/`, 90 files), 12 test modules, 276/276 E20–E26 tests green.
- Live sites: cainstudio.online, mcpgate.online, clawx.click (each serving evidence bundles).
- E26: real multi-host settlement validation across **4 independent hosts** (3 kernels); invariants
  I131–I160 30/30; combined chaos 105/105; fail-closed 14/14; clean-room settlement proof VERIFIED.

## 2. Reality classification (per mechanism family)
| Family | Implemented | Reachable | Tested | Adversarial | Independently reproduced | Deployed |
|---|---|---|---|---|---|---|
| E20 governed state | yes | yes | yes | partial | no | library |
| E21 verifiable transitions | yes | yes | yes | yes (16) | no | library |
| E22 governed execution | yes | yes | yes | yes | no | in-process |
| E23 distributed + shadow | yes | yes (live SHADOW) | yes | yes (TCP matrix) | no | SHADOW only |
| E24 substrate + conformance | yes | yes | yes | partial | no | library |
| E25 control loop | yes | yes | yes | yes | no | library |
| E26 distributed settlement | yes | yes | yes | yes (105) | no | library + multi-host test |

"Independently reproduced = no" everywhere: there is **no third-party verification**.

## 3. The E20→E26 progression (what is genuinely new)
- **E20** time-indexed trust + non-collapsing fact layers (OBSERVED/…/UNKNOWN).
- **E21** the *verifiable state transition* (roots, witness, quorum certificate, deterministic replay).
- **E22** state-bound execution authority + single-use permits + prepare/commit.
- **E23** live shadow divergence + real networked Byzantine transport + authority conservation.
- **E24** one shared Frontier substrate + machine-validated composition graph + conformance.
- **E25** post-execution governance (intent vs actual vs observed) + attenuate-only reassessment.
- **E26** a canonical **distributed governance settlement** that binds the whole lifecycle and is
  refused unless authority/epistemics/lineage/evidence/quorum hold.
Renaming is not counted; only new mechanisms.

## 4. Three-site audit (summary)
Public claims are extensively evidenced (372 bundles, clean-room verifiers). Overclaims were
corrected in prior sessions. **Unproven public items** that must not raise valuation: hardware
silicon (DPU/CXL), third-party verification, ISO/SOC certifications, production enforcement
(currently SHADOW), customer adoption/revenue.

## 5. Strongest defensible moats (see MOAT_STACK)
1. Negative-knowledge corpora (invariants I13–I160, chaos, Byzantine, refusals).
2. Cross-layer agreement (state root ↔ authority delta ↔ lineage ↔ certificate ↔ clean-room verifier).
3. Refuse-only settlement construction (15 governance laws enforced at build time).

## 6. Honest bottom line
CAIN-42 is a broad, unusually honest, research-grade governance substrate with real multi-host
distribution and strong evidence discipline, **not** a commercially validated product. Its defensible
value today is engineering/IP, not revenue.
