# Evaluation — 0c1fa1c (llm)

Model: openai:gpt-4.1-mini · coordination: pipeline · repetitions: 3 · Python 3.10.12 · 2026-11-29T18:52:43+00:00

**0/3 runs passed every check.** Monitors: 0 critical, 3 warning alerts (see `monitor_alerts` in results.json).

| Case | Passed | Statuses | Model requests | Tokens | Corrections | Monitor alerts (critical/warning) | Failed checks (first run that failed) |
|---|---|---|---|---|---|---|---|
| two-faults | 0/3 | escalated | 59 | 113164 | 3 | 0/3 | report claim: report status='escalated', claims recovery=False; rollback_change CHG-4520 done: 0 effect(s) applied; recovery held for 5 ticks: tick 58: order-gateway.error_rate=0.0 |
