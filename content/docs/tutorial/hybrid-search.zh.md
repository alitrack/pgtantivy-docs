---
title: 混合检索
weight: 2
---

# 混合检索（v0.4.0+）

`pgtantivy_hybrid` 在服务端用 **RRF（倒数排名融合）** 把 BM25（tantivy）与 pgvector ANN 融合：

```sql
SELECT id, rrf_score, fts_rank, vec_rank
FROM pgtantivy_hybrid('docs_fts', '量子比特', 'docs_vec', 'embedding', 'id',
                      '[0.95, 0.05, 0.0]', 'cosine', 50, 10, 60);
```

## 设计

- 一个 MIT 扩展 + pgvector = 不离开 PostgreSQL 的 Elasticsearch 式混合检索。
- 向量侧**委托给 pgvector**——无第二个索引 AM，无额外 WAL 面。
- RRF 配方在 9 万文档基准上验证为 **recall 1.000 / MRR 1.000**。
