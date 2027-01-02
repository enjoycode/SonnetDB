# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | full |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 49 passed / 2 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 53273681987 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-682bb5b9 | 5 | 0 | 0 | 5 |
| document-645d7fd6 | 5 | 0 | 0 | 5 |
| fulltext-22d4e270 | 6 | 0 | 0 | 6 |
| graph-7694f951 | 1 | 0 | 0 | 1 |
| kv-7c5445d7 | 5 | 0 | 0 | 5 |
| mq-770232eb | 5 | 0 | 0 | 5 |
| object-41650477 | 5 | 0 | 0 | 5 |
| relational-25a2774d | 8 | 1 | 0 | 9 |
| tsdb-9e597515 | 6 | 1 | 0 | 7 |
| vector-039cdb85 | 3 | 0 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-682bb5b9 | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-682bb5b9 | columnar_compression_ratio | performance metrics are warning only |
