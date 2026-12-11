# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | light |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 24 passed / 27 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 48836192444 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-a8ad0645 | 0 | 5 | 0 | 5 |
| document-9b2cb87f | 0 | 5 | 0 | 5 |
| fulltext-fcab6436 | 0 | 6 | 0 | 6 |
| graph-df4b2740 | 1 | 0 | 0 | 1 |
| kv-5cb554e4 | 5 | 0 | 0 | 5 |
| mq-a877c03b | 5 | 0 | 0 | 5 |
| object-aa82d00f | 5 | 0 | 0 | 5 |
| relational-5abfe69a | 8 | 1 | 0 | 9 |
| tsdb-4ebfad2b | 0 | 7 | 0 | 7 |
| vector-6c50fca8 | 0 | 3 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-a8ad0645 | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-a8ad0645 | columnar_compression_ratio | performance metrics are warning only |
