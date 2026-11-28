# Closing a Hunt Without Inflating Severity

Not every hunt ends with a report. A good researcher still needs a useful artifact: a closure ledger that shows what was tested, what evidence would have changed the verdict, and why the remaining lanes are not filing-grade.

This case study uses a sanitized example. No target names, private findings, or unfiled vulnerabilities are included.

## Why a closure ledger matters

Bug bounty triage rewards clear impact. A weak report wastes triage time and damages researcher credibility. A closure ledger prevents three common mistakes:

1. Filing a design observation as if it were a proven exploit.
2. Re-testing the same dead lane because the kill criterion was never written down.
3. Calling a hunt “done” while a high-impact lane is still untested.

The ledger turns “I did not find anything” into an auditable statement: these lanes were tested, these controls held, and these blockers remain.

## Sanitized example

| Lane | Attacker hypothesis | Evidence needed | Result | Verdict |
|---|---|---|---|---|
| H1 | As an attacker, I could bypass a pause gate and move funds. | Fork PoC showing value movement while paused. | Pause check reverted every deposit entry point. | Clean |
| H2 | As an attacker, I could replay a withdrawal authorization. | Second execution succeeds with the same authorization. | Replay reverted after first use; nonce state updated. | Clean |
| H3 | As an attacker, I could use a stale oracle price to misaccount shares. | Fork test with stale price causing unfair mint/redeem. | Staleness check blocked the path; no unfair accounting observed. | Clean |
| H4 | As an attacker, I could abuse an admin-only setter through a public wrapper. | Public call reaches setter without admin role. | Wrapper enforced role check; direct and indirect calls reverted. | Clean |
| H5 | As an attacker, I could force a callback to act on outdated policy. | Callback executes after policy change without re-check. | Destination re-checked live policy before acting. | Clean |
| H6 | As an attacker, I could exploit a backend settlement assumption. | Backend proof that on-chain state is accepted as settled. | Backend behavior not observable from authorized surface. | Blocked |

## Verdict language

Use precise verdicts:

- **Clean:** the control held under the tested conditions.
- **Blocked:** the lane cannot be proven or disproven with the authorized surface.
- **Informational:** the behavior is real but does not meet the program impact table.
- **Not filing-grade:** the mechanism is plausible, but impact, scope, or reproduction is missing.
- **Filing-grade:** scope, attacker model, impact, and reproduction are all proven.

Precise language matters. “Clean” is stronger than “probably fine.” “Blocked” is not a finding. “Informational” should not be dressed up as High.

## Closure criteria

A hunt can close when:

- Every high-impact lane has either a proof, a clean result, or an explicit blocker.
- Duplicate and known-issue sources were checked.
- The remaining ideas require out-of-scope access, privileged assumptions, or backend proof that is not available.
- The final note states what would reopen the hunt.

## Final note template

```text
Verdict: No filing-grade finding.

Tested lanes: H1-H6.
Clean controls: pause gate, replay protection, oracle staleness, role checks, callback policy re-check.
Blocked lane: backend settlement assumption; reopen only with authorized backend evidence or a program clarification.
Duplicate check: completed against disclosed reports and known issues.
Next reopening trigger: new deployment, scope change, or backend test access.
```

A clean closeout is not a failure. It is evidence that the researcher can tell the difference between a real exploit path and a story that only sounds severe.
