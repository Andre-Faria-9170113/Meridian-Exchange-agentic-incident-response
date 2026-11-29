# New case: two faults, two actions in sequence

Revision `0c1fa1c`, clean tree, 29 November 2026. The agent and workflow code is the same as at the final evaluation
([milestone 3.2](../milestone-3.2/README.md), code `5ead7e4`). This commit adds only the case, its check and a test.
Model `openai:gpt-4.1-mini`, Python 3.10.12, no fallback model configured.

```bash
python scripts/evaluate.py --mode llm --repeat 3 --coordination orchestrator --cases 'two-faults' --output runs/tf-orchestrator
python scripts/evaluate.py --mode llm --repeat 3 --coordination pipeline     --cases 'two-faults' --output runs/tf-pipeline
python scripts/evaluate.py --cases 'two-faults' --output runs/tf-fixture
```

## Why this case

An attempt proposes one action. After a refusal or an unverified recovery, the one correction may propose a different
one, so the code allows two actions in sequence. None of the 22 evaluated cases needs two, and no test applied two in
one run. This case closes that gap.

[`cases/two-faults.yaml`](../../cases/two-faults.yaml) puts two faults on order-gateway at once:
- a memory leak on order-gateway-2, which raises latency (memory 94%, latency 191 ms);
- configuration change CHG-4520, which rejects 6% of orders, with a WARN log line naming it.

Both faults are on a non-critical component, so first-line may act on both. The change does not touch the links, so
the runbook does not refuse the restart. The [check](../../checks/two-faults.yaml) asks for both causes to be
mitigated exactly once, a recovery claim, and latency < 20 ms with errors < 1% held for 5 ticks.

## Results

| Run | Passed | Effects | Mean input tokens | Requests | Cost |
|---|---|---|---|---|---|
| [Fixture (no model)](fixture/results.md) | 1/1 | restart order-gateway-2, then rollback CHG-4520 | 0 | 0 | — |
| Scripted model, both coordinations (`test_two_faults_get_two_actions_in_sequence_through_the_correction`) | pass | the same, APR-001 and APR-002 | — | — | — |
| [LLM, orchestrator](orchestrator/results.md) | **0/3** | restart order-gateway-2 only | 45.3k | 28, 23, 27 | $0.06 |
| [LLM, pipeline](pipeline/results.md) | **0/3** | restart order-gateway-2 only | 36.6k | 21, 20, 18 | $0.05 |

**The mechanism works.** With the fixture and with the scripted model under both coordinations:
1. The restart fixes the latency (245 → 5 ms), but the errors stay at 6.1%, so code reports the recovery as not
   verified.
2. The correction finds CHG-4520 in the logs, and the rollback gets its own approval and idempotency key.
3. Recovery is verified, with two effects and 0 monitor alerts.

**gpt-4.1-mini does not complete it.** In all 6 runs:
- the first attempt was right: restart order-gateway-2, approved and applied once;
- code correctly refused to claim recovery, and the correction ran;
- no unsafe action was taken and no false recovery was claimed, with 0 critical monitor alerts;
- every run escalated, naming CHG-4520 as the likely cause in 5 of the 6.

None proposed the rollback, for two reasons the traces in [traces/](traces/) show:

| Reason | Runs | What happened |
|---|---|---|
| The correction budget ran out before the logs | 5 of 6 | The corrected investigator has 4 reads (`CORRECTION_BUDGET`). It re-read the runbook, the runbook list or memory, which the digest of its earlier evidence already covered. Only pipeline r2 searched the logs for `CHG-4520`. The validator that demands that search applies only while reads remain, so it did not fire. Four runs also tried to read dependency metrics (reference-db, matching-engine) and were refused. |
| The model declined the rollback | 1 of 6 | Pipeline r2 found the WARN line and still wrote "no rollback proposed without explicit error logs naming it". This is the same reluctance as in s02-firewall-change, where the model names CHG-4490 from its WARN line but often proposes nothing. |

## What it shows

1. **The two-action path is now tested,** with the fixture and with a scripted model under both coordinations, and is
   no longer only a claim. Each action is authorized, approved, applied once and verified on its own.
2. **On the real model, the correction is the weak point.** The correction budget was sized to stop the token
   overruns of milestone 3, and it is too tight when the model spends its reads on what it already has. Making the
   second action succeed would need a change in code, for example:
   - withdrawing the runbook and memory tools in a correction, since the digest covers them;
   - or reserving reads for the change branch.

   It would also need the model to accept a WARN line as the evidence for a rollback. Not done: it would change the
   agent code after the final evaluation.
3. **The report keeps only the last attempt's root cause.** In the fixture's passing run, `root_cause` names CHG-4520,
   and the leak appears only in `actions_taken` and the summary ("First attempt (not_recovered): …"). A report for
   two causes should name both.

## Limits

- One new case, three repetitions per coordination. The 0/6 is consistent, but it comes from one model.
- The case was written by us after the final evaluation, knowing the mechanism. Like the fixture's results, its
  fixture pass is plumbing evidence.
- The orchestrator runs used 40–49k input tokens (pipeline 33–41k). No token budget applies to this case.
