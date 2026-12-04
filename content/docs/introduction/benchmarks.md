---
title: Benchmarks
weight: 1
---

# Benchmarks

Numbers below are reproduced from the repository README (benchmark harness in `tests/bench_*.py`, 100k-row Chinese corpus, recall ground truth in `tests/bench_recall.py`).

| metric | pgtantivy | PG FTS ('simple' + GIN) |
|:---|:---|:---|
| index build (100k rows) | **1.09 s** | 3.16 s |
| warm query latency | 3.1 ms | 0.5 ms\* |
| Chinese recall@10 | **9/9 = 1.00** | **0/50 hits** |

\* PG is "fast" because whole-sentence tokens make every query a unique-key probe with zero usable results — a capability gap, not a performance race.

## Shared-index transport spike

Measured on a 231 KB / 10k-doc bundle, single-term query ([alitrack/pgtantivy-s3dir-spike](https://github.com/alitrack/pgtantivy-s3dir-spike)):

| approach | bytes pulled per read | latency |
|:---|:---|:---|
| 1 — whole-bundle download | 100% of the bundle | baseline |
| 2 — range-read over S3, COLD | **23.2%** (24 range-GETs) | — |
| 2 — range-read over S3, WARM | **~1%** | **7.6× lower** |

The one real risk of approach 2 is cold-read RTT (N range-GETs = N round-trips); `pgtantivy_load_s3` mitigates with a manifest-seeded length cache and an optional `warm_terms` pre-fetch.
