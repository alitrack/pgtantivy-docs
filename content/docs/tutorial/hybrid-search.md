---
title: Hybrid Search
weight: 2
---

# Hybrid Search (v0.4.0+)

`pgtantivy_hybrid` fuses BM25 (tantivy) with pgvector ANN using **Reciprocal Rank Fusion**, server-side:

```sql
SELECT id, rrf_score, fts_rank, vec_rank
FROM pgtantivy_hybrid('docs_fts', '量子比特', 'docs_vec', 'embedding', 'id',
                      '[0.95, 0.05, 0.0]', 'cosine', 50, 10, 60);
```

## Design

- One MIT extension + pgvector = Elasticsearch-style hybrid search without leaving PostgreSQL.
- The vector side is **delegated to pgvector** — no second index AM, no extra WAL surface.
- The RRF recipe was validated at **recall 1.000 / MRR 1.000** on a 90k-doc benchmark.
