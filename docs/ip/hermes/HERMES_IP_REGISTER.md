# CAIN HERMES — IP Register

> Each entry is a **potential invention-disclosure candidate**, not a legal conclusion. No patent filed; no
> prior-art search performed. Overlaps with the existing governance compiler (`govc`), within-fabric semantic diff,
> policy compiler, deployment modes, policy diff and component/agent BOM are excluded to avoid double counting.

| ID | Mechanism | Tier | Code | Tests |
|---|---|---|---|---|
| H-01 | Governance Coverage Proof (requirement→effect chain; consequence-weighted; critical gaps never averaged away) | NOVEL | `cain/hermes/coverage.py` | `tests/test_hermes.py` |
| H-02 | Cross-target governance semantic preservation (heterogeneous compiled controls vs intent) | NOVEL | `cain/hermes/semantic.py` | `tests/test_hermes.py` |
| H-03 | Enforcement Integrity Engine (intended/compiled/deployed/active/reachable/hash/version/evidence/boundary) | NOVEL | `cain/hermes/integrity.py` | `tests/test_hermes.py` |
| H-04 | Governance Drift Engine (5 layers) with a monotonic response ladder; missing layer never CONTINUE | NOVEL | `cain/hermes/drift.py` | `tests/test_hermes.py` |
| H-05 | GovernanceSpec intent representation with order-independent semantic hash + broadening change set | UNUSUAL | `cain/hermes/spec.py` | `tests/test_hermes.py` |
| H-06 | Governance SBOM dependency graph + authority/governance/coverage/evidence/effect impact sets | UNUSUAL | `cain/hermes/sbom.py` | `tests/test_hermes.py` |
| H-07 | Coverage certificate whose classification is recomputed from its links (a re-signed lie is rejected) | UNUSUAL | `cain/hermes/coverage.py` | `tests/test_hermes.py` |
| H-08 | HERMES adversarial governance laboratory (31 categories, deterministic) | ENGINEERING | `cain/hermes/lab.py` | `tests/test_hermes.py` |
| H-09 | P131–P145 governance properties + 3 restriction-only HERMES hosted stages in the live MCP path | ENGINEERING | `cain/hermes/properties8.py`, `hosted_stages.py` | `tests/test_hermes.py` |
| H-10 | `/fabric/hermes` HTTP surface (compile, coverage verify, preservation, integrity, drift) | INTEGRATION | `platform-gateway/routers/hermes.py` | `tests/test_hermes.py` |

## Value (v17 recalculation, `scripts/ip/recalculate_ip_value_v17.py`)

Same register method as v15/v16 (deployed discount, no arbitrary multipliers):

| Scenario | Prompt 6–16 base | HERMES gross | Discount | HERMES net | **Total net** |
|---|---|---|---|---|---|
| LOW | $1,648,600 | $233,000 | −55% | $104,850 | **$1,753,450** |
| BASE | $4,085,000 | $527,000 | −45% | $289,850 | **$4,374,850** |
| HIGH | $7,564,250 | $830,000 | −35% | $539,500 | **$8,103,750** |

**Internal analytical scenario, NOT an appraisal, NOT a financing valuation, NOT a guarantee.** No patent filed;
pre-revenue (founder-attested $97); no incorporation record; no third-party enforcement target certified.
