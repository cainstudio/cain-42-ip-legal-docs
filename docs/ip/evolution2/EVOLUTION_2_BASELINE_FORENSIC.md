# Evolution 2 — baseline forensic audit (2026-10-04)

The repository was re-audited from scratch. Earlier reports were not trusted.

## Starting point: Evolution 1 plus a partial Evolution 2

| Item | What was found |
|---|---|
| Evolution 1 | `57611d6` (code) and `04b4e23` (bundle). 985 tests. The fabric was a library with no route and no SDK, and the bundle was served only on clawx.click. |
| Partial Evolution 2 | WIP commit `f7a85a2` (03:43Z) from an earlier session that stopped at a usage limit. Its message says it was "NOT deployed" and its dedicated tests were "NOT written yet". |
| Uncommitted Evolution 2 work, 05:45–05:55Z | `tests/test_contract_evolution2.py` (75 tests), `tests/test_contracts_api.py`, `tests/test_sdk_contracts.py`, `sdk/python/src/cainstudio/contracts.py` and `scripts/contract_attack_engine.py`. Also edits to `cain_governance_contract.py`, `cain_contract_keys.py`, `contract_verify_offline.py` and `sdk/.../client.py`. All of them name Evolution 2 in their own text, and no other session was running. They are adopted as this evolution's work. |
| Other sessions' uncommitted files | `cain/substrate/*`, `cain45/l5/cognitive_evidence.py`, several untracked `platform-gateway/cain_*.py`, site JSON, CHANGELOG.md and others. They are not this evolution's work and were left untouched. |
| Live state | Blue (:8088) was last restarted at 02:18:31Z and green (:8098) at 02:19:10Z, both before `f7a85a2`. `/fabric/contracts/status` returned 404 on both, so no contract route was live. Since that restart, only contract-fabric files changed under platform-gateway/, cain45/ and cain/. |

## Re-verification (run in this session, not copied from reports)

- The five contract test files gave **1233 passed / 0 failed**.
- The generated attack engine ran **1500 iterations** (23 attack classes, seed 7) and found **0 findings**. 77 accepted mutants are all on the documented KNOWN_UNSIGNED or BY_DESIGN lists, such as derived quorum fields, the envelope schema label, and above-threshold extra signatures.
- The earlier session's uncommitted code had already fixed two attack-engine findings:
  - an export could drop, duplicate or reorder receipts (now prevented by a per-contract receipt chain plus a signed export head);
  - replay bound only some of its inputs (now `replay_inputs_match` checks every input that has a signed counterpart).

## Defects found in this audit (each fixed and regression-tested, failing before the fix and passing after)

| ID | Severity | Defect | Fix | Regression test |
|---|---|---|---|---|
| E2-F1 | HIGH (availability) | The `/fabric/contracts/*` handlers were `async def` but did blocking work on the event loop: SQLite, Ed25519 and, for exec contracts, a sandboxed child process. One slow invocation stalled every request on that gateway instance. | `_offloop`: each handler body runs in `asyncio.to_thread`, which copies the context so the tenant bound by `frontier20_gate` reaches the thread. | `test_slow_invocation_does_not_block_the_event_loop` |
| E2-F2 | MEDIUM (evidence integrity) | An E8 refusal took its reasons from `e8.evidence[-1]`. Under concurrency that entry can belong to another invocation, so the wrong reasons were signed into this receipt. | Use this action's own entry, matched by `action_hash`. | `test_e8_refusal_reasons_are_this_actions_own` |
| E2-F3 | MEDIUM (correctness; fails closed) | E8 needs strictly increasing per-agent sequence numbers, but the fabric assigned them outside any lock. A concurrent invocation by the same agent could commit first. The other invocation was then refused `TOKEN_SEQUENCE_REPLAY` **after its use had been spent**: 1 of 120 legitimate uses in an 8-thread run. Blue and green share one registry, so this happens across processes too. | The next sequence number is now above the registry's shared high-water mark. A refusal whose only reason is the sequence is retried (at most 3 times); nothing was spent or run, and E8 re-checks every attempt against live state. Any other reason refuses immediately. | `test_out_of_order_e8_commit_does_not_burn_a_legitimate_use`, `test_sequence_retry_never_masks_a_real_refusal`, `test_blue_green_processes_share_use_bound_and_e8_registry` (real OS processes) |

## Limitations found (not fixed in Evolution 2, recorded in LIMITATIONS)

1. **The quorum is not deployed.** `cain_contract_quorum` is tested only with in-process replicas behind a fault-injecting transport, and the gateway router builds fabrics without a quorum. Production consistency comes from SQLite `BEGIN IMMEDIATE` on one host, shared by the blue and green processes. That is linearizable on one host and has no replication.
2. **E8 is per tenant.** Each tenant fabric has its own E8 `ActionCommitBoundary`, with its own key and a SQLite registry in the tenant directory. It uses the same `cain45.l5.kernel` class as the hosted MCP E8 gate but is not the same instance. The kernel's in-memory `evidence` list grows without bound for the life of the process. That is a pre-existing kernel property, also present in the hosted gate. The durable record is the signed receipt chain plus SCITT.
3. **The trust root is online.** `ContractKeyRing` defaults the root key to `/root/.cain-contract-root/root_ed25519.pem` on the gateway host. It is "offline-capable" by design but online in practice, so a host compromise is a root compromise. No HSM or TPM is involved.
4. **Signing times are self-asserted.** `authorized_at_ms` and receipt times come from the signer. Only SCITT inclusion provides an external time.
5. **Revocation can only be proven by presence.** Offline, a verifier can confirm a revocation that is present but cannot prove that none exists. For that, check SCITT or the live API.
6. **Only 4 of the Frontier 20 are integrated:** RIG (the authority source), OpenShell (exec), MemVault (memory read/write) and SCITT (evidence register). The other 16 are out of scope until 2026-11-03 under the owner's four-product directive; see `CAIN_FRONTIER20_CONTRACT_INTEGRATION.json`.
7. **The SDK module is not released.** `cainstudio.contracts` is in the repository and tested, but the published `cainstudio` is still 0.5.0.
8. **Publisher countersignature.** `publisher_attest.py` refuses while any source `*.py` in the tree is uncommitted, and other sessions' files are. See the evidence report for how this was handled.
