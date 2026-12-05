# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | light |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 24 passed / 27 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 47507061861 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-63d78ad9 | 0 | 5 | 0 | 5 |
| document-75d6f6eb | 0 | 5 | 0 | 5 |
| fulltext-6b111843 | 0 | 6 | 0 | 6 |
| graph-f0b04bd9 | 1 | 0 | 0 | 1 |
| kv-f745c305 | 5 | 0 | 0 | 5 |
| mq-a3358131 | 5 | 0 | 0 | 5 |
| object-32749e13 | 5 | 0 | 0 | 5 |
| relational-04b10e06 | 8 | 1 | 0 | 9 |
| tsdb-ec65073e | 0 | 7 | 0 | 7 |
| vector-88a37ce2 | 0 | 3 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-63d78ad9 | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-63d78ad9 | columnar_compression_ratio | performance metrics are warning only |
