# Official test-period DataPacks (closed testing)

**Test** DataPacks manually downloaded from the competition portal: `<YYYYMMDD>/<original-filename>__<first-12-sha-characters>.json` and `__inventory.json` (field inventory and read-only validation). Import using `python -m agent.submission.official_test datapack --file ... --date T`.

- Never imported into competition directories `data\official_datapack\` or `data\settlement\`. The organizer will clear test data before the competition.
- Contents are gitignored (only this README is tracked).
