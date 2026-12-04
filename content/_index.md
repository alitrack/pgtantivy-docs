---
title: pgtantivy
weight: 1
---

# pgtantivy

**Chinese-first BM25 full-text search for PostgreSQL** — [tantivy](https://github.com/quickwit-oss/tantivy) + [jieba-rs](https://github.com/messense/jieba-rs) via [pgrx](https://github.com/pgcentralfoundation/pgrx). MIT licensed, clean-room design (architecture notes from ParadeDB's BSD-3 `pg_search`, no code).

> PostgreSQL native FTS does not segment Chinese: a 60-char sentence becomes **one token**. On a 100k-row Chinese corpus, 50 real queries returned **0/50 hits**. pgtantivy segments with jieba and ranks with BM25 — **recall@10 = 1.00**.

- A real index access method: `CREATE INDEX ... USING pgtantivy` + `WHERE body @@@ '查询'` plans as a Bitmap Index Scan
- Server-side hybrid search: BM25 + pgvector ANN fused with Reciprocal Rank Fusion
- Persistent, incremental, trigger-synced; snapshot bundles + S3/object-store transfer (download or range-read)
- PostgreSQL **17 / 18 / 19**, one extension, MIT

Quick links: [Overview](/docs/introduction/overview/) · [Installation](/docs/get-started/installation/) · [Quickstart](/docs/tutorial/quickstart/) · [SQL API](/docs/reference/sql-api/)
