# Official test-period receipts (closed testing)

Official responses and evidence screenshots for each manual test upload: `<YYYYMMDD>/records.jsonl`. Record using `python -m agent.submission.official_test record-upload`.

- Store only official response text, submission ID, screenshots, and sha256.
- **Never store** passwords, cookies, session tokens, or any credentials. The tool refuses to write if it detects such strings.
- Local evidence is gitignored (only this README is tracked).
- Closed-test data must not be mixed with competition `submissions\<T>\receipts.jsonl`.
