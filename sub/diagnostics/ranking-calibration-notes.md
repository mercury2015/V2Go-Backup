# Ranking calibration review

- Minimum sample size for interpreting a score band: **50 retested nodes**
- Score bands present: **12**
- This report is advisory only. It does not change ranking weights or rewrite generated subscriptions.

## Score-band outcomes

| Previous Xray result | Previous score band | Retested | Current roundtrip success | Current roundtrip failure | Prior successes persisted | Interpretation |
|---|---:|---:|---:|---:|---|
| failed | 0-19 | 0 | 0 (—) | 0 | — | No current retest sample |
| failed | 20-39 | 0 | 0 (—) | 0 | — | No current retest sample |
| failed | 40-59 | 1,763 | 8 (0.5%) | 1,755 | — | 0.5% new Xray success |
| failed | 60-79 | 28 | 0 (0.0%) | 28 | — | Small sample (28/50) |
| failed | 80-99 | 0 | 0 (—) | 0 | — | No current retest sample |
| failed | 100+ | 0 | 0 (—) | 0 | — | No current retest sample |
| passed | 0-19 | 0 | 0 (—) | 0 | — | No current retest sample |
| passed | 20-39 | 0 | 0 (—) | 0 | — | No current retest sample |
| passed | 40-59 | 0 | 0 (—) | 0 | — | No current retest sample |
| passed | 60-79 | 0 | 0 (—) | 0 | — | No current retest sample |
| passed | 80-99 | 0 | 0 (—) | 0 | — | No current retest sample |
| passed | 100+ | 408 | 309 (75.7%) | 99 | 309/408 (75.7%) | Persistence cohort |

## Review guidance

Fewer than two previously-unverified score bands meet the 50-node sample threshold. Collect additional runs before making score-weight changes.

Current-roundtrip success and historical-success persistence are different metrics. A prior score can reflect verification evidence from an earlier run, so this report is a persistence/calibration check, not a causal benchmark. Compare multiple successful collection runs before changing weights.
