# Competition Code Freeze

> AI-generated content, subject to human review. NC-9 (whether code changes are allowed during the competition) is **unconfirmed**: until the organizer responds, do not assume changes are permitted during competition.

## Freeze Timing

- **Release candidate:** recommended SHA in `reports/ROUND_06_RELEASE_CANDIDATE.md` (end of Round 06).
- **Official freeze:** 18:00 on the business day before the first competition trading day (NC-15: 10/26 or 10/27). After team lead confirmation, manually create a tag (`git tag competition-freeze <sha>`; the agent does not automatically create tags).
- After freezing, before each daily run: `scripts\verify_release.ps1 -Sha <freeze sha>` (no checkout/reset; run smoke tests in a temporary worktree).

## Freeze Scope

| Category | After Freeze |
|---|---|
| `config/strategy_quant_v1.yaml` (hash in `config/ops.yaml freeze`) | **Changes prohibited** (preflight competition BLOCK) |
| Stock selection / weights / turnover / number of holdings / Crash Guard / LLM signals | **Changes prohibited** |
| `config/competition.yaml`, D-Plan schema, 150-stock list, active ETF list (official inputs) | Change only on formal organizer updates; record in `docs/ORGANIZER_CLARIFICATIONS.md` |
| `market_holidays` in `config/ops.yaml` | Allowed (official TWSE holidays only) |
| `config/organizer_clarifications.yaml` | Allowed (official responses only, with sources) |
| Operations-layer bug fixes (refresh / packaging / archiving / reporting) | Bug fixes only (see workflow); must not change D-Plan decisions |
| Documentation and runbooks | Allowed |

## Bug Fix Approval Workflow (After Freeze)

1. Open an issue documenting symptoms, impact (whether D-Plan decisions are affected), and evidence (log / archive run_id).
2. Determine whether the decision path is affected (`agent/portfolio`, `agent/pipeline.py`, `agent/features`, `agent/engine`, `agent/risk`):
   - Affects decisions → require written team lead approval; while NC-9 is unconfirmed, **default to no change** (use manual runbook handling instead).
   - Does not affect decisions → fix allowed, but require regression test, separate commit, a new row in `docs/STRATEGY_FREEZE_RECORD.md`, rerun W5 baseline (NAV must match), and `verify_release` PASS.
3. Update recommended SHA in `reports/ROUND_06_RELEASE_CANDIDATE.md`; retain old SHA records.

## Rollback Workflow

1. Verify target SHA: `scripts\verify_release.ps1 -Sha <old sha>` → PASS.
2. **Manual** execution (agent does not automatically reset): first `git stash` or verify clean working tree, then `git checkout <old sha>` (or `git switch -c rollback-<date> <old sha>`).
3. `scripts\preflight.ps1 -Mode competition` → must not BLOCK.
4. Operational state (settlement / submissions / archive) does not roll back with git. If restoration is needed, use `agent\ops\backup.py restore` to a new folder for comparison; **do not overwrite** existing records.
5. Record rollback reason, time, and operator in `logs\ops\<T>\manual_decision.md`.

## Daily Backup

`scripts\backup_competition_state.ps1` (excludes `.env` / API keys / raw data) → copy to a second location (IT-approved media).
