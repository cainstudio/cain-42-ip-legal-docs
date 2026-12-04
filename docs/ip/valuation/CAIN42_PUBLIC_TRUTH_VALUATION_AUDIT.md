# CAIN-42 Public Truth Valuation Audit (2026-10-04)

The claims below affect what a diligence team would believe. Each was checked against code, measurements or live HTTP today.

| # | Claim | Where | Status | Effect on value |
|---|---|---|---|---|
| 1 | "20 New Enterprise Products — Now Live in Production" and "LIVE IN ENFORCE" | the homepages of cainstudio.online, mcpgate.online and clawx.click (curl, 2026-10-04) | **Contradicted for 16 of 20.** LatentGuard has no model access; CXL-Sentry, Hardware Sentry and the Actuation Guard have no hardware; most are ~200-line heuristics | high negative: credibility discount on everything else |
| 2 | Fleet status reports "100% OPERATIONAL" and `GENUINE_LINUX_KERNEL_AND_POSIX_SANDBOX` | `/fabric/frontier/fleet-status` | modules respond, but "operational" means only that they import and answer | medium negative |
| 3 | Frontier grades: 15 products at A/A+, "ready for immediate deployment", "among the most sophisticated … in existence" | `FRONTIER_20_FINAL_GRADES.md` | **Unsupported.** Every product shows the same "250 tests"; self-graded | negative if shown to an investor |
| 4 | "2,213,993 LOC", "104 of 104 live", replacement $3.65M, "weighted enterprise valuation" $3.9M | `cain42-valuation-audit-2026-10-03/36_*.md` (uncommitted) | LOC is ~1.16M tracked (0.95M unique), generated files included. "Weighted valuation" averages things that cannot be averaged. eBPF, STARK and BlueField claims are false | negative |
| 5 | $6.27B valuation; decacorn trajectory | `docs/valuation/CAIN42_EXPANDED_VALUATION_REPORT_OCT2026.md` | no basis; revenue is $96 | severe negative if seen |
| 6 | $1B strategy; $4.55M ARR in Year 1 (2026) | `AGENTS.md`, `docs/strategy/` | a plan, not evidence. 2026 has under 3 months left and ARR is ~$0 | neutral if labelled as a plan; negative if presented as a forecast |
| 7 | SCITT receipts verify offline | auditor kit | **True.** Verified live (memory note, 2026-10-04: 118/118) | positive |
| 8 | Recorded decisions are PBFT-anchored | `/integrity` consensus anchor | **True** for recorded calls (45/45 in the 2026-10-02 audit) | positive |
| 9 | Hosted decision p50 | earlier site text | **True when caveated.** ~0.8–2.3 s recorded; 19–64 ms unrecorded | neutral |
| 10 | `/not-yet` honesty page | sites | **Positive practice.** It was outdated on 10-02 ("multiple replicas") | positive if kept current |

## Recommendations (none are applied by this report)
1. Replace claim #1 with accurate four-product wording, using `build_pages.py` per the owner's homepage rule. The owner was asked on 2026-10-04 and has not answered.
2. Mark #3, #4 and #5 SUPERSEDED, with a pointer to this directory, or move them out of the repo before anyone outside sees them.
3. Label #6 as a target plan everywhere it appears.

Valuation effect: until #1–#5 are resolved, a diligence team would reasonably discount every self-reported figure by 20–40%. That discount is applied to the "Strategic IP" and "Company" rows of the final matrix. It is not applied to the replacement cost, which was measured independently.
