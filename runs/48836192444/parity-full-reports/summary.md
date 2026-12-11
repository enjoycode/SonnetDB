# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | full |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 49 passed / 2 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 48836192444 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-34477b75 | 5 | 0 | 0 | 5 |
| document-40229afc | 5 | 0 | 0 | 5 |
| fulltext-afd5a16f | 6 | 0 | 0 | 6 |
| graph-ee2f08ff | 1 | 0 | 0 | 1 |
| kv-814b55b4 | 5 | 0 | 0 | 5 |
| mq-6b31a2f6 | 5 | 0 | 0 | 5 |
| object-53fcc93a | 5 | 0 | 0 | 5 |
| relational-39227e25 | 8 | 1 | 0 | 9 |
| tsdb-109a7b09 | 6 | 1 | 0 | 7 |
| vector-1eb78fb8 | 3 | 0 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-34477b75 | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-34477b75 | columnar_compression_ratio | performance metrics are warning only |
