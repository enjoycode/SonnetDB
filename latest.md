# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | full |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 49 passed / 2 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 47507061861 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-dab3c34d | 5 | 0 | 0 | 5 |
| document-f0572e8e | 5 | 0 | 0 | 5 |
| fulltext-46ab4bb0 | 6 | 0 | 0 | 6 |
| graph-71338161 | 1 | 0 | 0 | 1 |
| kv-291afc84 | 5 | 0 | 0 | 5 |
| mq-fdb1db8b | 5 | 0 | 0 | 5 |
| object-aa031161 | 5 | 0 | 0 | 5 |
| relational-daa7a7f4 | 8 | 1 | 0 | 9 |
| tsdb-efc827d6 | 6 | 1 | 0 | 7 |
| vector-befd3847 | 3 | 0 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-dab3c34d | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-dab3c34d | columnar_compression_ratio | performance metrics are warning only |
