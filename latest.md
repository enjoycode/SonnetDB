# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | full |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 49 passed / 2 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 51918749808 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-78f22327 | 5 | 0 | 0 | 5 |
| document-ebda76cf | 5 | 0 | 0 | 5 |
| fulltext-7b74e1b6 | 6 | 0 | 0 | 6 |
| graph-15e84a14 | 1 | 0 | 0 | 1 |
| kv-1e09349d | 5 | 0 | 0 | 5 |
| mq-8babf7d3 | 5 | 0 | 0 | 5 |
| object-8f75408d | 5 | 0 | 0 | 5 |
| relational-631cafdb | 8 | 1 | 0 | 9 |
| tsdb-e3af6086 | 6 | 1 | 0 | 7 |
| vector-30d30b65 | 3 | 0 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-78f22327 | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-78f22327 | columnar_compression_ratio | performance metrics are warning only |
