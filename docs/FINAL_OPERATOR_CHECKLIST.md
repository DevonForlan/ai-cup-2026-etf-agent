# Final Operator Checklist (Competition Day)

> Print and keep on your desk. Check every item before upload. AI-generated content, subject to human review.

## Previous Evening (T-1; Submission Window Starts at 19:30 on the Calendar Day Before T; Monday's D-Plan Is Prepared Sunday Evening or Monday Morning)
- [ ] Official T-1 settlement double-entered, reconciled MATCH, and `--confirm` completed according to `docs/OFFICIAL_SETTLEMENT_ENTRY_SOP.md`
- [ ] `config/ops.yaml market_holidays` includes official holidays affecting T-1 (official dates only)
- [ ] Run `scripts\competition_dry_run.ps1 -Mode competition -TeamId TEAM_XXX -Date <T>`
- [ ] Console **last 15 lines**: `RUN STATUS : READY_TO_SUBMIT`, `MODE : COMPETITION`, **date = T**, **correct TEAM ID**
- [ ] `FINAL ACTION` is `MARKED` (first time) or `KEPT_IDENTICAL`; if `KEPT_DIFFERENT`, inspect reason and, if needed, use `agent\ops\final.py replace-final` (requires name + reason)
- [ ] `reports\ops_daily\<T>_OPERATOR_SUMMARY.md` contains no BLOCK; data health PASS or understood WARN
- [ ] `agent\ops\healthcheck.py --date <T> --mode competition` → not BLOCKED

## Upload (Manual, Organizer Platform)
- [ ] Open `submissions\<T>\FINAL_CANDIDATE.txt`: confirm `UPLOAD THIS FILE` path and filename `D-Plan_<TEAM>_<T>.json`
- [ ] **Upload only the file in `submissions\<T>\FINAL\`**; do not use candidates\ or dplan_work\
- [ ] (Recommended) `certutil -hashfile <file> SHA256` matches SHA256 in FINAL_CANDIDATE.txt
- [ ] Submit before 08:55; no duplicate uploads on the same day (NC-10, whether the last submission counts, was unconfirmed)
- [ ] Save portal receipt/screenshot to `submissions\<T>\receipt_<HHMM>.png`
- [ ] Record receipt: `.venv\Scripts\python.exe -m agent.submission.receipt --date <T> --team-id TEAM_XXX --sha256 <sha> --method manual_web --receipt-id <portal-number> --official-status accepted --screenshot submissions\<T>\receipt_<HHMM>.png --confirmed-by "name"`
- [ ] State is `SUBMISSION_CONFIRMED` (`READY_TO_SUBMIT` alone means **not submitted**)

## After T Market Close
- [ ] `scripts\archive_daily.ps1 -Date <T>` (internal settlement + audit index)
- [ ] No Unresolved items in `reports\ops_daily\<T>_EOD.md` (or already handled)
- [ ] After organizer settlement publication, enter official T settlement according to SOP
- [ ] `scripts\backup_competition_state.ps1`, copy to second location

## Never Do
- Do not upload any DRY-RUN / HISTORICAL file (banner says `DO NOT UPLOAD`)
- Do not manually edit D-Plan, FINAL, archive, or settlement JSON
- Do not change `config\strategy_quant_v1.yaml` or code during competition (NC-9 unconfirmed)
- Do not put API keys outside `.env` or paste them into conversations or logs
