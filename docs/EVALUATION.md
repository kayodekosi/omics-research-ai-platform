# Evaluation - Omics Research AI Platform

`eval/questions.jsonl` holds questions with the expected behaviour (`answer` or `refuse`). `make eval` runs them against the API and reports the pass rate and latency.

## Success targets from the proposal

- [ ] Security audit passes with no data leakage findings.,- [ ] Expert reviewers rate 80% of generated hypotheses as biologically plausible.,- [ ] System uptime measured by Prometheus stays above 99% over a month.

## Adding cases

Add one JSON object per line: `{"question": "...", "expect": "answer"}` or `{"question": "...", "expect": "refuse"}`. Keep at least 20 cases, including ones the assistant must refuse.

---
Copyright (c) 2026 Kayode Okosi.
