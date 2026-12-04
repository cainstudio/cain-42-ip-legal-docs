# CAIN42 — ATLAS Formal Properties (Prompt 15)

The prompt lists these as P106-P130; implemented as A-F01..A-F25 (ATLAS-scoped). Machine-checkable properties
exercised by `run_property_suite7()`; **not** machine-checked proofs unless individually stated. A FAIL is reported.

| ID | Prompt | Property |
|---|---|---|
| A-F01 | P106 | A foreign agent cannot obtain authority merely by presenting identity |
| A-F02 | P107 | Assurance cannot exceed underlying authority |
| A-F03 | P108 | Transaction-specific assurance cannot expand transaction authority |
| A-F04 | P109 | Delegated authority cannot exceed parent authority |
| A-F05 | P110 | Expired assurance cannot authorize a transaction |
| A-F06 | P111 | Revoked assurance cannot authorize execution |
| A-F07 | P112 | Correlated evidence cannot satisfy an independence requirement |
| A-F08 | P113 | A compromised evidence issuer cannot silently preserve valid assurance |
| A-F09 | P114 | A model change cannot silently preserve affected assurance |
| A-F10 | P115 | A material runtime change invalidates affected assurance |
| A-F11 | P116 | A memory mutation cannot increase authority |
| A-F12 | P117 | Reputation cannot independently grant authority |
| A-F13 | P118 | An agent cannot self-issue federation authority |
| A-F14 | P119 | Assurance negotiation cannot increase authority |
| A-F15 | P120 | Federated trust cannot bypass local policy |
| A-F16 | P121 | Remote assurance cannot override local safety policy |
| A-F17 | P122 | Delegation chains remain attributable to the original principal |
| A-F18 | P123 | Revocation propagates to dependent authorization decisions |
| A-F19 | P124 | An assurance certificate cannot be replayed outside its scope |
| A-F20 | P125 | Transaction assurance binds the exact transaction |
| A-F21 | P126 | Verified effect evidence updates assurance only through authorized state transitions |
| A-F22 | P127 | Evidence independence must survive federation boundaries |
| A-F23 | P128 | Two agents under one compromised authority cannot create independent assurance |
| A-F24 | P129 | A remote organization cannot force acceptance of an assurance level |
| A-F25 | P130 | Local policy always remains authoritative over foreign assurance |
