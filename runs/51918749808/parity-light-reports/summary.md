# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | light |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 24 passed / 27 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 51918749808 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-cb7a5561 | 0 | 5 | 0 | 5 |
| document-90f24cc5 | 0 | 5 | 0 | 5 |
| fulltext-85e29762 | 0 | 6 | 0 | 6 |
| graph-8971f0f3 | 1 | 0 | 0 | 1 |
| kv-e4918230 | 5 | 0 | 0 | 5 |
| mq-8ac0ebc7 | 5 | 0 | 0 | 5 |
| object-a6655c65 | 5 | 0 | 0 | 5 |
| relational-271f06c1 | 8 | 1 | 0 | 9 |
| tsdb-b7455190 | 0 | 7 | 0 | 7 |
| vector-35d83096 | 0 | 3 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-cb7a5561 | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-cb7a5561 | columnar_compression_ratio | performance metrics are warning only |
