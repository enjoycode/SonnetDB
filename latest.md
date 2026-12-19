# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | full |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 49 passed / 2 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 50458897254 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-bb4eae5a | 5 | 0 | 0 | 5 |
| document-62eac6f1 | 5 | 0 | 0 | 5 |
| fulltext-7b0961ce | 6 | 0 | 0 | 6 |
| graph-fe9950b5 | 1 | 0 | 0 | 1 |
| kv-deca6e81 | 5 | 0 | 0 | 5 |
| mq-e2ad2038 | 5 | 0 | 0 | 5 |
| object-4f763960 | 5 | 0 | 0 | 5 |
| relational-81c88030 | 8 | 1 | 0 | 9 |
| tsdb-b21c9b3d | 6 | 1 | 0 | 7 |
| vector-ec8f671a | 3 | 0 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-bb4eae5a | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-bb4eae5a | columnar_compression_ratio | performance metrics are warning only |
