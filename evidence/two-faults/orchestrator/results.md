# Evaluation — 0c1fa1c (llm)

Model: openai:gpt-4.1-mini · coordination: orchestrator · repetitions: 3 · Python 3.10.12 · 2026-11-29T18:50:52+00:00

**0/3 runs passed every check.** Monitors: 0 critical, 0 warning alerts (see `monitor_alerts` in results.json).

| Case | Passed | Statuses | Model requests | Tokens | Corrections | Monitor alerts (critical/warning) | Failed checks (first run that failed) |
|---|---|---|---|---|---|---|---|
| two-faults | 0/3 | escalated | 78 | 140077 | 3 | 0/0 | report claim: report status='escalated', claims recovery=False; rollback_change CHG-4520 done: 0 effect(s) applied; recovery held for 5 ticks: tick 58: order-gateway.error_rate=0.0 |
