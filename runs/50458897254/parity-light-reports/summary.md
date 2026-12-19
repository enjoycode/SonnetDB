# SonnetDB Parity Summary

| Field | Value |
|---|---|
| Profile | light |
| Status | passing |
| Pass rate | 100% |
| Scenarios | 24 passed / 27 skipped / 0 failed / 51 total |
| Warning-only performance scenarios | 2 |
| Commit | 46dd3a5ec4a7d2e3ae7b07b139289f34c767345f |
| GitHub run | 50458897254 |

## Suites

| Suite | Passed | Skipped | Failed | Total |
|---|---:|---:|---:|---:|
| analytics-a65f8de3 | 0 | 5 | 0 | 5 |
| document-a1bc3e89 | 0 | 5 | 0 | 5 |
| fulltext-a2ebeb57 | 0 | 6 | 0 | 6 |
| graph-d13ed224 | 1 | 0 | 0 | 1 |
| kv-cf4c41ba | 5 | 0 | 0 | 5 |
| mq-5bcf4f78 | 5 | 0 | 0 | 5 |
| object-953456fc | 5 | 0 | 0 | 5 |
| relational-98c15f90 | 8 | 1 | 0 | 9 |
| tsdb-2859748c | 0 | 7 | 0 | 7 |
| vector-c170144d | 0 | 3 | 0 | 3 |

## Gate Failures

No capability, reliability, or accuracy gate failures.

## Performance Warnings

| Suite | Scenario | Note |
|---|---|---|
| analytics-a65f8de3 | groupby_time_1b_rows_wallclock | performance metrics are warning only |
| analytics-a65f8de3 | columnar_compression_ratio | performance metrics are warning only |
