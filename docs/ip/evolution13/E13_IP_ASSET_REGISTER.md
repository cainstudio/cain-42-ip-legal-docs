# CAIN-42 E13 — IP Asset Register

No legal conclusions here. "Candidate" means something to raise with qualified patent counsel. It does not mean the
item is patentable.

| Asset | Mechanism | Depth | Reproduction | Prior-art risk | Notes |
|---|---|---|---|---|---|
| Fabric-independent oracle over chain facts | the oracle reasons only on facts the chain established, never on fabric output; it catches both authority violations and over-denial | moderate | 1–2 weeks with fabric knowledge | high (model-based testing, test oracles) | trade-secret value is low; the code is ordinary |
| Multi-step governance attack chains with shrinking | 23 composable steps on a live governance object graph; delta-debugged counterexamples | moderate | 1–2 weeks | high (property-based testing with shrinking, e.g. Hypothesis or QuickCheck) | value only together with the CAIN fabric |
| Append-only counterexample memory as a release gate | hash-chained, trigger-protected; fixedness is a new row; shrink gives BLOCK | low–moderate | days | high (regression corpora, CT-style logs) | value grows with the corpus, which is **empty today** |
| Cross-evolution failure knowledge graph | failures → tests → principles, with test-existence checked | low | days | high | the asset is the curated content (10 entries today) |

## Reproduction cost (E13 only)

About 800 lines of library and CLI plus about 300 lines of tests.

| Item | Estimate |
|---|---|
| Rebuild on top of the CAIN fabric | 2–4 engineer-weeks (≈ $15k–$40k loaded) |
| Rebuild without the fabric | dominated by rebuilding the fabric itself (see E11/E12 analyses) |
| Accumulated corpus | $0 today (0 counterexamples) |

This is honest: E13 adds research infrastructure, not a moat.
