# CAIN PROMPT 12 — Technical Roadmap

| # | Workstream | Status | Evidence | Next step |
|---|---|---|---|---|
| 1 | Evolution state, events, graph, replay | IMPLEMENTED | `cain/dynasty/evolution.py`, tests | persist lineage across restarts |
| 2 | Capability delta / authority separation | IMPLEMENTED | P56 | expose as hosted stage input contract |
| 3 | Population authority fabric + conservation | IMPLEMENTED | P57, 100k lab | distributed fabric |
| 4 | Spawn / clone / delegation governance | IMPLEMENTED | P58/P59 | framework adapter |
| 5 | Evidence independence + Sybil defense | IMPLEMENTED | P62 | provenance-root attestation |
| 6 | Memory-mechanism governance | IMPLEMENTED | P60 | wire to a real vector store |
| 7 | World-model federation + disagreement | IMPLEMENTED | P66 | calibration tracking over time |
| 8 | Population immune system + blast radius | IMPLEMENTED | P69/P70 | production signal sources |
| 9 | Promotion gate / rollback / quarantine | IMPLEMENTED | P67/P68 | operator UI |
| 10 | Embodiment governance | SIMULATED | P65 | no hardware; keep SIMULATED |
| 11 | Hosted stages (4) | DEPLOYED (restriction-only) | 44/44 probes | staging soak |
| 12 | Population attack lab | TESTED (100k) | `lab.py` | scale + property-based fuzzing |
| 13 | Mutation suite (40) | TESTED | 40/40 | extend to protocol/evidence modules |
| 14 | Framework integration (population) | DESIGN | — | OpenAI Agents SDK / LangChain adapter |
| 15 | External review package | PARTIAL | `CAIN_PROMPT12_EXTERNAL_REVIEW_PACKAGE.md` | independent review |

**Gate:** every item reaches DEPLOYED only after technical, security, authority, consequence, provenance and
regression tests, an evidence-grade bar and a rollback.
