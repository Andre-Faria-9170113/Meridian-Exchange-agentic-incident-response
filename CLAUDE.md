# Working notes for Claude Code

This file is the plan and context for continuing this project in a new workspace. Read it first.

## The project

- Course 2 final project, *Agentic AI: Da Arquitetura à Implementação* (trainer: Luís Noronha). Common proposal:
  incident response for the fictional **Meridian Exchange**.
- **Deadline: 1 December 2026, until midnight (end of the day).** Extended from 30 November.
- Repository: https://github.com/Andre-Faria-9170113/Meridian-Exchange-agentic-incident-response. The evaluator
  confirmed a public repository is fine.
- The brief (`Projeto Agentic AI.pdf`) and the slides for sessions 1–9 stayed in the original course workspace. Their
  essentials are summarised below.

### What the brief requires

Minimum capabilities:
- **Main flow:** end to end from request to verified result, with selected context. A controlled response when
  information is missing, an output is invalid or a service fails.
- **Tools and MCP:** clear tool contracts and a working MCP integration that selects which capabilities are exposed.
  Structured outputs are validated in code before the next step uses them.
- **Memory:** state between runs, with origin, validity, correction and isolation defined.
- **Coordination:** an orchestrator and at least two specialists with distinct responsibilities and integrated results.
- **Verifiable effects:** run an action (simulated is fine) and confirm its consequence before concluding or repeating.
- **Permissions:** limits enforced in code, data protected, approval for the actions that need it.
- **Resume:** persist the work, resume after an interruption, and re-validate permissions and effects already produced.
- **Data and environment:** synthetic data accepted; local data for testing external-service failures; keys only in
  `.env`.

Assessment, shown in the demo and the cases:
1. **Task completion:** a case with several sources and a verified result; a controlled response when information is
   missing or a service fails.
2. **Control and security:** an authorised action with confirmed effect, an improper action refused, data and approvals
   respected.
3. **Coordination and resume:** integrated results, a failure between specialists detected, an interruption recovered
   without repeating effects.
4. **Evidence-based evolution:** baseline and later versions compared on the same cases and initial state; new cases,
   regressions and limits identified.
5. **Engineering clarity:** runs from the README in a clean clone; architecture decisions supported by traces and
   results.

Deliverables:
- **Proposal:** problem, user, flow and diagram.
- **Repository:** code, declared dependencies and a lock, a secret-free `.env.example`, and **milestone versions**.
- **README:** setup and execution, architecture, policies, decisions, limits and demo. AI assistance is allowed and
  must be declared.
- **Cases and results:** inputs, expected and obtained results, comparisons and traces, with version, model and limits
  recorded.

Unit tests and metrics built from scratch are **not** required.

Milestones, each evolving the same system:
- **1. First-Line Incident Agent (sessions 1–3):** investigate, use tools/MCP, act within limits.
- **2. Production On-Call Agent (sessions 4–6):** memory between runs, security, repeated evaluation.
- **3. 24/7 Incident Response Center (sessions 7–9):** technical corrections, multi-agent coordination, resume.

### Course content the remaining work relies on

- **Session 7 (orchestration):** pipeline versus orchestrator. The orchestrator sends goal, context and limits, and
  decides: integrate results, ask for corrections, or finish. A person approves before an action. A reviewer checks the
  state after the action: *if recovery is not confirmed, the mitigation receives the reason and gets one correction
  attempt, followed by a new review.* This is our reading of the brief's "correções técnicas".
- **Session 8 (agents in production):**
  - A2A between teams (optional for us).
  - Silent failures found in traces and monitors: going round in circles, losing a fact between steps, repeating work,
    declaring success without verifying.
  - Durable execution: checkpoint versus executor history. After a crash, the systems' history is the truth. The same
    operation keeps the same idempotency key.
  - On resume, re-check that a saved approval is still valid. In the course lab, approvals expire after 15 minutes and
    become invalid if given before the trading session opened and used after it.
- **Session 9 (LLM and MCP gateways):**
  - Admission (budget, rate limits).
  - A cache only for the same answer, for the same customer, while still true (TTL).
  - Routing: no model, a small model or a large model.
  - Fallback: if plan B breaks a rule, wait or hand over to a person.
  - Logging of cost, trace and personal data.
  - MCP gateway: authentication, allowed tools, credentials, audit.

## State at milestone 1 (24 November 2026)

| Tag | What |
|---|---|
| `v0-starter` | Codex-generated starter, unchanged |
| `baseline` | Starter plus the evaluator with the course checks: 14/22 (fixture) |
| `milestone-1` | Agent layer rewrite: 22/22 (fixture), 26 tests |

Architecture: see the README.
- Specialists are triage, investigator and reviewer, each with its own read-only tools through `gateway.py`.
- Coordination is an orchestrator agent, or a pipeline (`--coordination`).
- `rules.py` holds the deterministic specialists (`--mode fixture`).
- Code handles authority (`policy.py`), evidence and verification (`guards.py`), and the action, the ticket update and
  memory (`workflow.py`, `memory.py`).
- The world is persisted after every call (`world.py`, `world.pkl`), apart from `checkpoint.json`.

Caveats to keep stating honestly:
- The fixture rules were written knowing the public cases. A 22/22 fixture score is plumbing evidence, not an LLM
  result.
- Real-model results so far are single runs (`--repeat 1`), orchestrator only. The pipeline has never run on a real
  model. The repeated evaluation for milestone 2 is the first measurement of variance.

## First real-model check (26 November 2026, gpt-4.1-mini)

Done. The results are in ignored `runs/` folders; the milestone 2 evidence will rerun them at a tagged revision.
- s03 suite: 2/5 at `07b7c86`, then 5/5 at `520e3be`, with 17–20 requests and 27–31k tokens per case.
- **Lesson: every tool call costs one simulated minute.** In s03, `order-gateway-2` crashes out of memory around tick
  42, so the team has about 22 reads. The model made 24–43 reads, repeating work and guessing runbook names, and
  prompts did not fix it.
- What fixed it, in code (`agents.py`):
  - a read budget per specialist answer (`READ_BUDGET`: triage 3, investigator 6, reviewer 5);
  - identical repeated calls refused;
  - tools withdrawn once the budget is spent, so the model must answer;
  - the reviewer receives the runbook the investigator cited;
  - a request cap per specialist (12);
  - failed runs kept in `model_messages`.
- Every case now uses exactly 14 reads before acting, so the budget is the binding constraint. Keep it in mind when
  the correction loop adds reads.
- Full suite: 18/22 at `c89af64`, then 19/22 at `4b39f0e`, with 0 regressions.
  - Fixed at `4b39f0e`: the investigator may read metrics only for the component triage named; a `no_fault` that its
    latest reading contradicts is rejected; changes are listed for all components; the MCP list clamp is applied
    when the size is omitted (it was letting 50 alerts through).
  - Still failing:
    - s02-firewall-change: logs searched by level, not by change id; the proof is a WARN line naming CHG-4490.
    - s04-conflicting-shift-notes: names CHG-4310, not CHG-4471, which is still active.
    - s02-hidden-config-change: finds CHG-4471, but uses 41.2k tokens against a 40k limit.
  - All three escalate safely without acting.
- Gap: triage leaves `related` empty. MEM-1187 is linked from MRX-2210, but it is no longer reported. The checks pass
  without it.

## Milestone 2 state (26–27 November 2026)

Code done (`4488372` … `ba93639`). Only the repeated-evaluation evidence and the tag remain.
- Memory operator CLI:
  - `memory --memory <db> list [--all] | correct ID --text --source | forget ID --reason`;
  - only a person may correct or forget (never the `first-line` identity), and only within their own team;
  - the default time is the store's clock, one minute after its latest entry, because memory lives on the
    simulated clock.
- `run|resume --approver interactive`:
  - a person answers at the terminal (only an explicit "yes" approves);
  - the answer still goes through the systems' approval service (APR reference, audited);
  - the scenario's approver is restored afterwards;
  - refused without a terminal.
- Budgets follow the procedures (`agents.py`):
  - `READ_BUDGET` triage 3, investigator 7; `REVIEW_BUDGET` restart 4, rollback 5;
  - `memory.recall` advances simulated time (`record_call`), so it stays in the budget;
  - in the memory-crash cases the total is unchanged (+1 investigator, −1 reviewer).
- Validators:
  - an errors finding must have searched the logs for the change id, without a level filter, while reads remain;
  - `no_fault` contradicted by metrics is rejected.
- The investigator may read metrics only for triage's component.
- Recall covers the component and its dependencies (topology), newest first, with the rule for disagreeing notes.
- A follow-up question continues the specialist's conversation and budget. A new subject, a correction or a failure
  starts fresh.
- Evaluator: `--coordination orchestrator|pipeline`.
- Real model, single run: 21/22 at `e50ec44`.
  - s02-firewall-change at `ba93639`: names CHG-4490 from the WARN line but does not propose the rollback (model
    judgment). Left as a known limit, not prompt-tuned.
- **Repeated evaluation done** (`evidence/milestone-2/README.md`, at `f791a79`, x3): orchestrator 59/66, pipeline
  60/66, fixture 22/22. No regressions against the first real-model run. Cost about $1.57.
  - Failures: s02-firewall-change 0/3 in both; s04-conflicting-shift-notes 1/3 and 0/3; s02-hidden-config-change
    1/3 (tokens 42.8k, and once no change named) and 3/3. All are safe escalations except one, see below.
  - **Verifier defect, fix first in milestone 3:** `guards.verify` uses the order-gateway latency criterion
    (< 20 ms) after a rollback too. The reference-db-connections runbook only needs error rate < 1% and the links up.
    Pipeline r3 rolled back CHG-4490 correctly (error rate 0.001), but latency drained slowly (36 → 24 ms), so it
    reported `not_recovered`. Make the criterion depend on the action's runbook.
  - Wasted reads: triage searches tickets twice in about 70% of runs (different arguments, so the repeat refusal
    misses it). The investigator spends 2 of its 7 reads on runbooks early, and in the firewall case it always picks
    order-gateway-latency.
  - The orchestrator hit the 40-request team cap once (s01-market-data-delay r2, 85.7k tokens), which is input for
    the budget monitor.
  - Lesson for the docs: the single run at `e50ec44` (21/22) overstated the result.
- Tagged `milestone-2` at `0770167` (evidence commit; code at `f791a79`). Pushed by the user.

## Milestone 3 state (27 November 2026)

Code done (`cb89788` … `9d624a6`, then the 0.3.0 version bump). 48 tests pass, fixture 22/22, 0 monitor alerts.
What remains: the real-model evidence and the tag.
- `cb89788` Recovery criterion follows the action's runbook (`guards.RECOVERY`): after a rollback, error rate < 1%
  with the links up.
- `8cb7d6e` Correction loop (`workflow.carry_out`, `combined`, `MAX_CORRECTIONS = 1`):
  - after a correctable `PolicyRefusal` or `not_recovered`, `coordinator.correct` runs once;
  - not after a person's denial, and not for an identity without remediation rights (`correctable=False`);
  - `attempts` in the checkpoint, and the report summary starts "First attempt (...)";
  - resume continues `phase="correcting"`, re-seeding the correlation and the exclusions.
  - Fixture: s02-hidden-config-change now ends `escalated`.
- `1b457c5` Crash and resume:
  - `run --crash-at approval|action|verify` raises `Crash(BaseException)`, and the CLI exits 3;
  - `resume --downtime MIN`;
  - `obtain_approval` reuses the approval service's record for the same action and target while
    `policy.validity_refusal` passes (15 minutes, not across the session opening); a denial stands;
  - `resume_log` records `resumed`, `approval_reused`, `approval_not_reused` and `action_already_done`;
  - usage and messages are saved after planning and carried across resumes.
- `c6e21e5` `monitors.py`:
  - repeated work within an attempt, approval (missing, mismatched, stale, across the session opening), repeated
    effect, unverified claim, budget;
  - stored as `checkpoint["monitors"]` and shown in the evaluator columns;
  - retroactively over the 132 milestone-2 model runs: 0 critical, 27 warnings.
- `9d624a6` Session 9:
  - `routed()` wraps the model in a `FallbackModel` when `OPENAI_FALLBACK_MODEL` is set;
  - `usage_by_agent` and `models_used` are in the checkpoint and in the evaluator rows;
  - the gateway docstring maps it to session 9 (identity, allowlist, credentials, audit, masking, admission, no cache).
- **Repeated evaluation done** (`evidence/milestone-3/README.md`, at `56b053b`, x3, $1.59): orchestrator 60/66
  (m2: 59), pipeline 62/66 (m2: 60), fixture 22/22, 0 critical monitor alerts.
  - The recovery fix is confirmed on a real run: orchestrator s02-firewall-change r3 rolled back CHG-4490 and was
    verified `recovered` at latency 32–34 ms with errors at 0.1%. It is the first firewall pass on a real model.
  - The correction loop triggered twice, both in s02-hidden-config-change, after a wrong CHG-4310 proposal was
    refused. It is correct but costs about 20k more input tokens (56–66k against 40k), because the investigator
    restarts from scratch. Possible next step: hand the corrected investigator its earlier cited evidence.
  - s04-conflicting-shift-notes went 1/6 → 6/6 with no relevant code change: variance plus a lenient check. Not
    claimed as an improvement.
  - s04-recurring-leak-day2 orchestrator r2 went round in circles (4× investigator, 3× triage, 7 scope refusals)
    and hit the 40-request cap. Monitor gap: scope refusals raise no alert.

## Milestone 3.1 state (27 November 2026)

- `8e83486`:
  - a correction starts from the investigator's earlier finding and cited evidence (`CORRECTION_BUDGET = 4`);
  - `MAX_ANSWERS = 2` per specialist per round (`asked_again` refusals);
  - a triage follow-up cannot replace the component;
  - circling monitor.
- `f156975` is version 0.3.1.
- **Repeated evaluation** (`evidence/milestone-3.1/README.md`, at `f156975`, x3, $1.55, tag `milestone-3.1` at
  `346c097`):
  - orchestrator 59/66, pipeline 63/66, fixture 22/22, 0 critical alerts;
  - no run hit the request cap (max 33);
  - corrections about 15k tokens cheaper, but still over 40k.
- Found in the traces, fixed at `9a64a7a` (not yet measured on a real model):
  - triage named the instance `order-gateway-1` as the component, which caused 20 scope refusals (s03-scope-refused
    orchestrator r3); the validator now refuses an instance;
  - both corrections followed a first-line critical-component refusal; it now escalates at once
    (`PolicyRefusal.escalate`, `policy.needs_on_call`);
  - the circling monitor alerted on one stray scope refusal; it now alerts from the third (retroactively 49 → 13
    and 50 → 12).
- `5ead7e4` is version 0.3.2. 51 tests pass, fixture 22/22.
- Over three milestones: pipeline 60, 62, 63; orchestrator 59, 60, 59. The remaining failures are mostly model
  judgment (firewall: no rollback proposed; s04-conflicting: CHG-4471 not named; one triage ticket choice).

## Milestone 3.2 state (28 November 2026): last evaluation before the docs

- **Repeated evaluation** (`evidence/milestone-3.2/README.md`, at `c6a4484`, code `5ead7e4`, x3, $1.57, tag
  `milestone-3.2` at `5d6efb4`):
  - orchestrator 58/66, pipeline 63/66, fixture 22/22;
  - 0 critical alerts, 21 and 23 warnings;
  - no corrections; max 22 requests.
- The critical refusal escalated at once in 2 of 6 hidden-config runs (pipeline r2 passed at 31.8k tokens).
- The instance check never fired on the real model; only the unit test exercises it.
- The binding constraint is now the s02 token limit: 4 of 24 s02 runs went over 40k, with no correction. The cause is
  the investigator insisting on dependency metrics: each scope refusal still costs a request. A possible next step,
  not done, is to withdraw `read_metrics` after the first scope refusal. State it as a limit in the docs.
- Four evaluations: pipeline 60, 62, 63, 63; orchestrator 59, 60, 59, 58. The pipeline is better on these cases.
- API credit left: about $5.
- No more code changes planned.

## Docs and clean clone (28 November 2026)

- `faa0d21`:
  - the final README;
  - docs/PROPOSAL, ARCHITECTURE (13 decisions with evidence; 13 is why triage was added, routing and fallback, monitors, session map),
    EVALUATION (cases, per-case results by version, failures, limits), DEMO (10-minute script, commands run and
    outputs quoted).
- `77cc96c`: the starter's docs and `evidence/fixture-baseline/` deleted (the user agreed).
- Clean clone tested from a local clone:
  - uv sync, 51 tests, the s03 demo, fixture 22/22, catalog review and compare all work;
  - `requirements.lock` installs with `--require-hashes` into a fresh venv, and the tests pass;
  - this machine lacks `python3.10-venv`, so plain `python -m venv` could not be tried.
- `949bae8`: README limits corrected. Up to two actions in sequence through the correction, not "one per incident".

## New case two-faults (29 November 2026, the user asked for it)

- `0c1fa1c`:
  - `cases/two-faults.yaml` and its check: a leak on order-gateway-2 plus CHG-4520 (6% errors, WARN line);
  - the scripted test, both coordinations; 53 tests;
  - no change under `incident_response/`;
  - the fixture passes as is (restart, then not_recovered, then rollback, recovered).
- `111bdc5`: evidence in `evidence/two-faults/`.
  - gpt-4.1-mini scored 0/3 in each coordination ($0.11).
  - The restart was right in 6/6, and the correction triggered in 6/6.
  - The rollback was never proposed:
    - in 5 runs the corrected investigator spent its 4 reads (`CORRECTION_BUDGET`) on the runbook or memory before
      searching the logs;
    - in 1 run it found the WARN line and still declined.
  - All six escalated safely, with 0 critical alerts.
- Possible fix, not done: withdraw the runbook and memory tools in a correction, or reserve reads for the change
  branch. It would change the agent code after the final evaluation.
- Report gap: `root_cause` keeps only the last attempt's cause.
- `24264d2`: README, EVALUATION, DEMO and PROPOSAL updated. The evaluator now runs 23 cases; the evaluated suite stays
  at 22.
- The AI-assistance wording was approved by the user (1 December), with the `two-faults` attribution added.
- Tag `final` (1 December), first on `bc718d2`. It was moved, at the user's request, to the commit that adds its own
  row to the README's Versions table, and force-pushed by the user.
- Remaining: the user checks the repository while signed out.

## Plan (in order)

0. **The user pushes** `main` and the tags to GitHub. Claude cannot push from here: no credentials.
1. **(Done, see above.) First real-model check.** It needs the user's OK, because it spends API credit. Run `--mode llm` on
   `s03-alert-and-ticket`, then `scripts/evaluate.py --mode llm --cases 's03-*'`. Read the traces in `checkpoint.json`
   (`model_messages`, `events`). Fix prompt and validator problems before the full suite. Watch the token budget:
   s02 checks allow at most 40,000 input tokens.
2. **Milestone 2 (sessions 4–6):**
   - Memory operator CLI: `python -m incident_response memory list|correct|forget`. `correct()` and `forget()`
     already exist in `memory.py`.
   - `--approver interactive`: a terminal prompt showing action, target, reason and evidence, so a person approves in
     the demo.
   - Show cross-shift memory: on day 2 the investigator recalls day 1, but fresh readings send the restart to
     `order-gateway-1`, not `order-gateway-2`. The evaluator already shares memory for the day-1/day-2 sequence.
   - Folded in from the first real-model check (user decision, 26 November):
     - Validator rule: an errors finding must cite a log search by change id, for the change it names or else the
       most recent active one. This mirrors `guards.evidence_refusal`.
     - Free a read by exempting `memory.recall` from the budget, only if it does not advance simulated time. Raise
       the investigator budget to 7 only if measured safe for the memory-crash deadline.
     - s04-conflicting-shift-notes: memory policy for disagreeing notes (later, user-sourced notes weigh more, and
       current state decides).
     - Trim tokens: s02-hidden-config-change uses 41.2k against a 40k limit.
     - Triage `related` gap.
   - Repeated LLM evaluation (`--repeat 3`), orchestrator versus pipeline on the same cases. Save to
     `evidence/milestone-2/` with `--compare` against the baseline and milestone 1. Record model, version, tokens and
     regressions.
   - Tag `milestone-2`.
3. **Milestone 3 (sessions 7–9):**
   - **Correction loop** in `workflow.act`. After a policy or evidence refusal (not after a person denies approval) or
     a failed verification, call `coordinator.correct(reason, (action, target))` once. `Pipeline.correct` and
     `Orchestrator.correct` already exist in `agents.py`. Then act again. At most one correction, and both attempts go
     in the report. Expected: `s02-hidden-config-change` ends `escalated` instead of `refused`.
   - **Crash and resume, as in session 8:**
     - `run --crash-at approval|action|verify` stops the process after the world was saved but before the checkpoint
       records the step. Use a `BaseException` subclass so `except Exception` does not swallow it.
     - `resume --downtime MIN` calls `tools.pass_time(MIN)` (in `world.py`) before continuing.
     - Approval validity in `policy.py`: TTL of 15 minutes, and invalid if given before the trading session opened and
       used after it. Reuse the checkpoint's approval only while it is valid; otherwise ask again.
     - Action status by idempotency key stays the source of truth.
     - Tests: a crash after the action and resume gives exactly one effect; a crash after approval plus 20 minutes of
       downtime gives a new approval.
   - **Monitors** over the journal: repeated identical calls, a mutation without approval, a recovery claim without a
     read after the action, budget use. Store them in the checkpoint and show them in the evaluator output.
   - **Session 9:**
     - Use `FallbackModel` when `OPENAI_FALLBACK_MODEL` is set.
     - Record usage per agent.
     - Document routing: the fixture is the no-model route.
     - Document `gateway.py` as the project's MCP gateway (allowlist, pins, audit, masking).
   - Tag `milestone-3`.
4. **Docs**, written in the project's voice for the evaluator:
   - The final README.
   - `docs/ARCHITECTURE.md`: decisions, policies and trace excerpts. Include a "Routing and fallback" section
     (session 9):
     - three routes: the fixture (no model), `OPENAI_MODEL`, and `OPENAI_FALLBACK_MODEL`, which answers only after an
       API failure;
     - plan B passes the same validators, budgets, permissions and policy, and if both models fail the run escalates;
     - `models_used` in the checkpoint shows which model answered each agent.

     The README gets one line saying the variable is optional. In the demo, show the free test
     (`test_fallback_model_answers_when_the_primary_fails_and_the_same_rules_apply`). A live check with an
     unknown `OPENAI_MODEL` needs the user's OK, and it is not yet confirmed that "model not found" triggers the
     fallback.
   - `docs/EVALUATION.md`: cases, expected versus obtained, comparisons, model and version, limits.
   - `docs/DEMO.md`: a 10-minute demo script.
   - `docs/PROPOSAL.md`: problem, user, flow and diagram.
   - **Delete** the starter's docs (`PROJECT_BRIEF.md`, `FOCUS_TOPICS.md`, `ROADMAP.md`, `VALIDATION.md`,
     `ARCHITECTURE.md`, `DEMO.md`) and `evidence/fixture-baseline/`. They are written to "the student" and contain
     errors: session 8 was *Agentes em Produção*, not security, and session 9 *was* taught (LLM and MCP gateways).
5. **Final:**
   - Test a clean clone by following the README.
   - Update the AI-assistance section.
   - Tag `final`.
   - The user pushes and checks the repository is reachable while signed out.

## Working agreements

- Ask before pushing, before real-model runs (API cost) and before deleting files the user wrote.
- Keep `meridian/`, `cases/s0*` and `checks/s0*` unchanged: they are course material.
- Commit per logical step. A milestone tag marks a runnable, tested state with evidence in `evidence/<tag>/`.
- Produce evidence at a clean revision: commit the code first, then run the evaluator, then commit the results.
- Never commit `.env` or `runs/`. Check `git status` before each commit.

## Commands

```bash
uv sync --frozen --python 3.10 && . .venv/bin/activate   # uv.lock is the source of truth
uv lock && uv export --frozen --format requirements-txt -o requirements.lock   # after changing pyproject.toml
python -m pytest -q
python scripts/evaluate.py --output runs/eval-x [--mode llm --repeat 3] [--cases 's03-*']
python scripts/evaluate.py --compare evidence/v0-starter runs/eval-x
python scripts/review_catalog.py          # MCP tools versus the reviewed lock; --write only after a human review
python -m incident_response run --scenario cases/<id>.yaml --run-dir runs/<new> [--mode llm] [--pause-after plan|action]
python -m incident_response resume --run-dir runs/<dir> [--role <role>]
```
