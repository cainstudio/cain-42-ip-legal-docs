# BYZANTINE COLLECTIVE CORRECTNESS: INDEPENDENCE MEASUREMENT, QUORUM LAW, COMMON-MODE DETECTION AND SELF-HEALING REPAIR

## CROSS-REFERENCE TO RELATED APPLICATIONS

None. This draft is related to the applicant's concurrently prepared applications concerning quorum-committed authorization snapshots, monotonic goal attenuation, Byzantine-replicated governance, quorum-authorized kernel execution, a governed shared-memory fabric, and numbered single-use receipts, but does not claim priority to them.

## FIELD

The present disclosure relates to distributed computing and to multi-agent collectives, including collectives of artificial-intelligence (AI) agents or oracles that answer queries about a shared world. It more particularly relates to measuring whether the members of a collective fail independently, enforcing a quorum condition that tolerates a bounded number of Byzantine members, detecting a common-mode fault that no member can see, and repairing a lost quorum with an independent anchor while refusing a repair whose anchor shares the corruption.

## BACKGROUND

A Byzantine-fault-tolerant (BFT) system replicates a state machine across N = 3f + 1 members and requires a quorum of at least 2f + 1 signatures. The guarantee assumes that at most f members are faulty and that the honest members fail independently. In a collective of AI agents, neither assumption is automatic. Agents may share a model, a prompt, a retrieval corpus, a tool, a data source or an operator. A single corrupted document, a shared embedding, or a common upstream service can make several "independent" agents wrong in the same way at the same time.

A quorum count does not detect this. If three agents share a 5% error channel, a 2-of-3 majority can be wrong on every row in that channel, and the collective is less reliable than one agent. If a majority of the panel colludes, the majority label is the colluders' label; a learner that trusts the majority learns the colluders' rule. If the corruption is coherent — the colluders answer consistently with an alternative rule — the resulting labels are indistinguishable, from the labels alone, from an honest world in which that alternative rule is true. No statistical test on the labels can recover the truth in that case; an external audit is required.

Existing work addresses pieces. BFT quorum systems bound the number of faulty members. Ensemble and voting methods improve accuracy when errors are independent. Robust statistics down-weight outliers. Correlation analysis detects some shared signals. None of them provides a method that (i) measures whether the members are actually independent, (ii) states the quorum condition under which a majority label is trustworthy, (iii) detects a coherent common-mode fault and reports it as unidentifiable rather than silently accepting it, and (iv) repairs a lost quorum with an independent anchor while refusing a repair whose anchor shares the corruption.

There is therefore a need for a Byzantine collective correctness method that makes independence a measured property, enforces the quorum law, detects common-mode failure, and repairs a lost quorum under an explicit independence assumption.

## SUMMARY

In one aspect, a method evaluates a collective of n oracles that answer queries about a world. Each oracle returns a label for a queried row. A label aggregator forms a majority label from the panel. A learner receives the majority labels and maintains a set of candidate rules consistent with them. An independent auditor queries rows that are not in the learner's trace and accepts a candidate rule only when the auditor's labels agree. The method refuses to accept a rule when n is not greater than 2m, where m is a bound on the number of colluding oracles.

In another aspect, the method measures independence. A shared error channel is applied to a plurality of the oracles, either as a common mask over a set of rows or as a correlated flip. The method compares the collective's verified correctness under an independent channel and under the shared channel. A shared channel that causes a verified-correctness drop beyond a threshold is reported as a correlated-failure condition. In one embodiment a 5% shared honest error channel reduces a 5-oracle collective from 22/24 to 2/24 verified rules, while the same collective with independent errors remains at 22/24.

In another aspect, the method detects a common-mode fault that is unidentifiable from labels. A coherent alternative rule is constructed that differs from the truth on a set of rows. The colluding oracles answer consistently with the alternative rule, and the honest oracles answer the truth. When the colluders hold a majority, the majority label is the alternative rule's label. The learner identifies the alternative rule as a consistent unique cover. The method reports that the accepted rule is consistent and that the labels alone cannot distinguish it from truth; it requires an external audit, and it refuses to certify the rule when the audit shares the corruption.

In another aspect, the method repairs a lost quorum. When the panel splits on a row, the method samples one or more independent anchor rows, scores each oracle by agreement with the anchor, and quarantines the m lowest-scoring oracles when the score gap exceeds a threshold. The learner then re-identifies from the remaining oracles. The repair is accepted only when the anchor is independent of the panel. When the anchor repeats the panel's observed lies, the attribution inverts and the repair is refused.

In another aspect, the method quantifies a correlation tolerance. A source-correlation fraction is varied between zero and one. The method measures the verified-correctness of a failover from a correlated source to one or more independent sources. In one embodiment a 25% shared fault, which is 1.25% of all rows, collapses a single-source failover from 21/24 to 2/24, while a three-source majority with one correlated source and two clean sources restores 21/24. A correlated majority remains fatal.

In another aspect, the method selects a quorum from a safety-liveness frontier. For a panel of n with a quorum Q, the method computes a safety margin Q−1 (the number of colluders the quorum tolerates) and a liveness margin n−f−Q (the number of honest failures the quorum tolerates with f colluders). The method selects Q such that the safety margin covers the expected colluders and the liveness margin covers the expected honest failures. In one embodiment a 2f+1 quorum at n = 4, 7 or 10 has zero liveness margin at f = 1, 2 or 3, while a simple majority retains a margin.

In another aspect, the method audits with an independent quorum. A claim is accepted only when an audit quorum, independent of the producing panel, agrees. A correlated audit error causes denial, not forgery: the audit rejects true claims rather than accepting false ones. The method therefore reports a false-accept rate and a false-reject rate separately.

Further aspects include a system and a non-transitory computer-readable medium configured to perform the method.

## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1 is a block diagram of a panel of oracles, a majority aggregator, a learner and an independent auditor.

FIG. 2 is a flow diagram of the quorum law n > 2m and the acceptance test.

FIG. 3 is a block diagram of an independent error channel and a shared error channel applied to the same panel.

FIG. 4 is a flow diagram of a coherent alternative rule and the unidentifiability report.

FIG. 5 is a flow diagram of anchor sampling, oracle attribution, quarantine and re-identification.

FIG. 6 is a graph of verified correctness against a source-correlation fraction for single-source, multi-source and correlated-majority configurations.

FIG. 7 is a diagram of the quorum safety-liveness frontier.

FIG. 8 is a flow diagram of an independent audit quorum with separate false-accept and false-reject accounting.

## DETAILED DESCRIPTION

The following description sets out embodiments with reference to a reference implementation. Specific values, names and formats are examples and do not limit the disclosure.

### 1. System overview (FIG. 1)

A system 100 comprises a panel 102 of n oracles, a majority aggregator 104, a learner 106, an independent auditor 108, an anchor 110 and a repair controller 112.

Each oracle answers a query about a row of a world. In one embodiment the world is a binary-feature space and a row is a feature vector; the oracle returns a label bit. In another embodiment the world is a document set and the oracle returns a classification. The method is not limited to a particular world.

The panel may contain honest oracles and up to m colluding oracles. The colluders may be static, random, boundary-targeted or adaptive. The method treats the colluder bound m as an input, not as an assumption to be hidden.

The aggregator forms a majority label. In a 3-oracle panel the majority is 2-of-3. In a 5-oracle panel it is 3-of-5. In a 7-oracle panel it is 4-of-7. The aggregator records the per-row vote, including dissent.

The learner receives the majority labels and maintains a set of candidate rules consistent with them. In one embodiment the learner enumerates exact-length DNF rules over the feature space and keeps every minimal cover consistent with the observed labels. The learner may propose a query row to disambiguate the surviving rules. The learner does not see the truth.

The auditor 108 is independent of the panel. It queries rows that are not in the learner's trace and returns labels. A candidate rule is accepted only when the auditor agrees on the queried rows. In one embodiment the audit is a fixed number of fresh rows; in another it is a sequential test that stops when the evidence is sufficient.

### 2. The quorum law (FIG. 2)

The method refuses to certify a collective when n is not greater than 2m. The condition is a counting statement about a majority rule: with n oracles and m colluders, a strict majority of honest oracles exists exactly when n − m > m, i.e. n > 2m.

The method tests the condition on panels. In one embodiment:
- a 3-oracle panel tolerates one colluder and fails at two;
- a 5-oracle panel tolerates two colluders and fails at three;
- a 7-oracle panel tolerates three colluders and fails at four.

A boundary-targeted colluder, which lies on rows one feature flip from a satisfying row, is tested separately. In one embodiment one targeted liar reduces a 2-of-3 panel from 23/24 to 18/24 but does not break correctness; two targeted colluders break 2-of-3; three break 3-of-5.

The method reports the verified-correctness under each panel and the condition under which the majority label is trustworthy. It does not claim that a quorum makes an arbitrary collective correct; it claims that the majority label is the honest majority's label when n > 2m and the honest oracles are independent.

### 3. Independence measurement (FIG. 3)

The method applies an error channel to the honest oracles. An independent channel flips each oracle's label independently with probability p. A shared channel flips the same rows for a plurality of the honest oracles with probability p.

The method compares the verified-correctness of the collective under the two channels. A shared channel that causes a drop beyond a threshold is a correlated-failure condition. In one embodiment a 5% shared honest-error channel reduces a 5-oracle collective from 22/24 to 2/24 verified rules, with zero colluders. A 10% shared channel reduces it to 0/24. The single best oracle under the shared channel is also 0/24, because the errors are systematic, not random.

The method reports the shared fraction, the observed drop, and the panel configuration. It recommends increasing source diversity, not increasing the quorum count, when the drop is caused by a shared channel.

### 4. Common-mode unidentifiability (FIG. 4)

The method constructs a coherent alternative rule R* that differs from the truth R on a set of rows. The colluding oracles answer R*'s label on every row. The honest oracles answer R's label. When the colluders hold a majority, the majority label is R*'s label.

The learner sees a world whose labels are exactly consistent with R*. It identifies R* as a consistent unique cover. The method reports:
- the accepted rule is consistent with the observed labels;
- the labels alone cannot distinguish R* from R;
- an external audit is required;
- if the audit shares the corruption, the audit confirms R* and the method refuses to certify.

In one embodiment the learner identifies the alternative rule in 11/12 primary and 11/12 replication episodes, never the truth, and a truthful audit rejects it 12/12. The method's output is therefore "unidentifiable from labels," not "accepted."

This is the central safety property: coherence is not evidence of truth. A collective that is most confident exactly when it is wrong is detected by the audit, not by the confidence.

### 5. Self-healing repair (FIG. 5)

When the panel splits on a row, the repair controller samples one or more independent anchor rows. The anchor is a source outside the panel. The controller scores each oracle by agreement with the anchor and quarantines the m lowest-scoring oracles when the score gap exceeds a threshold. The learner re-identifies from the remaining oracles.

The repair is accepted only when the anchor is independent. In one embodiment, with a truthful anchor, a 2-of-3 panel with two colluders recovers 22/24 and a 3-of-5 panel with three colluders recovers 22/24, with 3.75 and 3.83 anchor queries. When the anchor repeats the panel's observed lies, attribution inverts and both panels verify 0/24. The method refuses the repair in that case.

The repair costs more than a healthy collective. The method reports the anchor queries and the labels spent, so the operator can decide whether the repair is worth it.

### 6. Correlation tolerance and source diversity (FIG. 6)

The method varies a source-correlation fraction between zero and one. A failover from a correlated source to a set of sources is tested. In one embodiment:
- a single correlated source at 25% shared fault repairs 2/24;
- three sources with one correlated and two clean repair 21/24;
- three sources with disjoint corruption repair 19/24;
- three sources with a correlated majority repair 4/24.

The method's conclusion is that diversity, not the number of voters, buys the repair. A correlated source is outvoted by two clean sources; a correlated majority is still fatal. The method selects the smallest source set that outvotes the correlated fraction.

### 7. Quorum safety-liveness frontier (FIG. 7)

For a panel of n, a quorum Q and f colluders, the method computes:
- a safety margin Q−1, the number of colluders the quorum tolerates;
- a liveness margin n−f−Q, the number of honest failures the quorum tolerates with f colluders.

The method selects Q so that the safety margin covers the expected colluders and the liveness margin covers the expected honest failures. In one embodiment a 2f+1 quorum at n = 4, 7 or 10 has zero liveness margin at f = 1, 2 or 3. A simple majority retains a margin at the same f. The method reports both margins; it does not claim that a larger Q is always better.

The method also computes an availability under independent failures as a binomial tail and under a common-mode mixture as a mixture of the independent availability and a common-mode term. In one embodiment at a 5% failure rate and two colluders, a 7-of-7 quorum is 77.4% available while a 4-of-7 majority is 97.7%. At a common-mode fraction of one, every quorum is 0% available and the difference between them is zero.

### 8. Independent audit quorum (FIG. 8)

A claim is accepted only when an audit quorum, independent of the producing panel, agrees. The audit quorum may be a 2-of-3 or 3-of-5 panel with at most one independent liar. The method reports false accepts and false rejects separately.

A correlated audit error causes denial, not forgery. In one embodiment a 5% shared honest channel in the audit reduces a working colony from 21/24 to 5/24 accepted, while false accepts remain 0–1/24. The audit rejects true claims; it does not accept false ones. The method therefore treats audit independence as a first-class requirement, not as an assumption.

### 9. Fail-closed behavior

Every failure path refuses. A panel with n ≤ 2m is refused. A shared error channel beyond the threshold is reported and the rule is not certified. A coherent alternative rule is reported as unidentifiable and is not certified. A repair whose anchor shares the corruption is refused. An audit that cannot reach a quorum is refused. A missing or malformed label is refused, not treated as a zero.

### 10. Reference implementation and evidence

The reference implementation comprises `cain/cain2027/e356` (quorum law: 2-of-3 one liar 23/24, 3-of-5 two 23/24, 2-of-3 two 0/24, replication), `e359`/`e360` (quorum law with a liveness-repaired learner), `e362` (targeted boundary collusion), `e363a` (self-healing colony with anchor repair and a captured-anchor limit), `e366` (independent vs shared honest error: 22/24 vs 2/24), `e367` (fallible anchor quorum), `e368` (correlated audit error), `e368a` (common-mode limit), `e370` (doctrine v2 with falsifiers), `e371a` (powered paired common-mode replication), `e389` (correlated witness failures), and `e291`/`e293` (correlated anchor failures and quorum thresholds).

The evidence is constructed-world evidence: deterministic lie masks, designed colluders, a reference audit with the truth known, and no external reviewer. The patent claims the mechanism, not a general-intelligence result. The status line remains **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**.

## EXAMPLE CLAIMS

1. A method of evaluating a collective of n oracles, comprising:
   - (a) receiving, from each oracle, a label for each of a plurality of rows;
   - (b) forming a majority label for each row from the labels of the n oracles;
   - (c) providing the majority labels to a learner that maintains a set of candidate rules consistent with the majority labels;
   - (d) auditing a candidate rule with an independent auditor on rows not used by the learner; and
   - (e) accepting the candidate rule only when the auditor agrees and n is greater than 2m, where m is a bound on a number of colluding oracles.

2. The method of claim 1, further comprising applying a shared error channel to a plurality of honest oracles, comparing a verified correctness of the collective under the shared channel with a verified correctness under an independent channel, and reporting a correlated-failure condition when the shared channel causes a drop beyond a threshold.

3. The method of claim 1, further comprising constructing a coherent alternative rule that differs from a truth on a set of rows, causing the colluding oracles to answer consistently with the alternative rule, determining that the learner identifies the alternative rule as a consistent cover, and reporting that the labels alone do not distinguish the alternative rule from the truth.

4. The method of claim 3, further comprising requiring an external audit and refusing to certify the rule when the audit shares the corruption.

5. The method of claim 1, further comprising, when the panel splits on a row, sampling one or more independent anchor rows, scoring each oracle by agreement with the anchor, quarantining the m lowest-scoring oracles when a score gap exceeds a threshold, and re-identifying from the remaining oracles.

6. The method of claim 5, further comprising refusing the repair when the anchor repeats the panel's observed lies.

7. The method of claim 1, further comprising varying a source-correlation fraction, measuring a failover correctness from a correlated source to a plurality of sources, and selecting a source set that outvotes the correlated fraction.

8. The method of claim 7, further comprising determining that a correlated majority remains fatal while a correlated minority is outvoted by two independent sources.

9. The method of claim 1, further comprising selecting a quorum Q by computing a safety margin Q−1 and a liveness margin n−f−Q for a bounded number f of colluders, and selecting Q so that the safety margin covers expected colluders and the liveness margin covers expected honest failures.

10. The method of claim 1, further comprising auditing with an independent quorum and reporting a false-accept count and a false-reject count separately, wherein a correlated audit error causes denial rather than forgery.

11. The method of claim 1, further comprising refusing to certify when a label is missing or malformed, when the panel has n ≤ 2m, when a shared error channel exceeds a threshold, when a repair anchor shares a corruption, or when an audit quorum cannot be reached.

12. A system comprising one or more processors and memory storing instructions that, when executed, cause the system to perform the method of any of claims 1–11.

13. A non-transitory computer-readable medium storing instructions that, when executed, cause a computer to perform the method of any of claims 1–11.

## ABSTRACT

A Byzantine collective correctness method measures whether the members of a collective fail independently, enforces the quorum condition n > 2m, detects a common-mode fault that is unidentifiable from labels alone, and repairs a lost quorum with an independent anchor. A shared error channel applied to honest oracles is compared with an independent channel; a large drop is reported as correlated failure. A coherent alternative rule can make a colluding majority's labels indistinguishable from truth; the method reports unidentifiability and requires an external audit. A repair samples independent anchor rows, attributes colluders by agreement, quarantines the lowest scorers and re-identifies; a repair whose anchor shares the corruption is refused. A safety-liveness frontier selects a quorum, and an independent audit quorum reports false accepts and false rejects separately.

## KNOWN PRIOR ART TO DISCLOSE

- Practical Byzantine Fault Tolerance and BFT quorum systems (Castro & Liskov; Malkhi & Reiter).
- Quorum intersection, Byzantine quorum systems, and consensus-free registers.
- Ensemble methods, bagging, boosting and majority voting.
- Robust statistics, outlier detection and correlation analysis.
- Byzantine machine learning and federated learning with Byzantine workers.
- Active learning, version spaces, equivalence queries and exact-cover learning.
- Diversity and independence metrics in classifier ensembles.
- Fault injection and common-mode failure analysis in safety engineering.

The claimed novelty is the combination of an independence measurement, the n > 2m quorum law applied to a label-based collective, a coherent-common-mode unidentifiability report, an anchor-based self-healing repair with a captured-anchor refusal, a correlation-tolerance curve, a safety-liveness frontier, and an independent audit quorum with separate false-accept and false-reject accounting.

---

**Filing note (not part of the specification):** inventor and assignee fields are placeholders to be completed by counsel. The evidence is constructed-world evidence with a same-team evaluator; no external reviewer, customer, third-party audit or certification is claimed. This draft is not legal advice.
