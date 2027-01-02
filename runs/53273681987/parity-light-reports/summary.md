# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | light |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 24 passed / 27 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 53273681987 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-17975d80 | 0 | 5 | 0 | 5 |
| document-f72e5dac | 0 | 5 | 0 | 5 |
| fulltext-e6b507a7 | 0 | 6 | 0 | 6 |
| graph-da106c6c | 1 | 0 | 0 | 1 |
| kv-d0aa0879 | 5 | 0 | 0 | 5 |
| mq-84ecde83 | 5 | 0 | 0 | 5 |
| object-2c125513 | 5 | 0 | 0 | 5 |
| relational-ca3c94ff | 8 | 1 | 0 | 9 |
| tsdb-3ddda281 | 0 | 7 | 0 | 7 |
| vector-ed8977bc | 0 | 3 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-17975d80 | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-17975d80 | columnar_compression_ratio | performance metrics are warning only |
