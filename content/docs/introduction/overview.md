---
title: Overview
weight: 1
---

# Overview

pgtantivy brings **Chinese-first BM25 full-text search** into PostgreSQL as a single MIT extension, built on the [tantivy](https://github.com/quickwit-oss/tantivy) search engine with [jieba-rs](https://github.com/messense/jieba-rs) segmentation, wired in via [pgrx](https://github.com/pgcentralfoundation/pgrx).

## The problem

PostgreSQL native FTS (`to_tsvector('simple', ...)`) has no Chinese segmenter: a 60-character sentence becomes **one token**. On a 100k-row Chinese corpus, 50 real queries returned **0/50 hits** (benchmark in `tests/`). Whole-sentence tokens turn every query into a unique-key probe — a capability gap, not a tuning problem.

## What you get

- **BM25 ranking with jieba segmentation** — `chinese` / `english` tokenizers per index
- **A real index access method** (since v0.3.0): `CREATE INDEX ... USING pgtantivy (body) WITH (...)`, then `WHERE body @@@ '查询'` plans as a **Bitmap Index Scan** (BM25 matching, no heap recheck)
- **Server-side hybrid search** (since v0.4.0): `pgtantivy_hybrid` fuses BM25 with pgvector ANN via Reciprocal Rank Fusion — vector work is delegated to pgvector, no second index AM, no extra WAL surface
- **Highlighted snippets** with `[HIGHLIGHT]...[/HIGHLIGHT]` markers (Chinese-safe)
- **Persistent & incremental**: MmapDirectory under `$PGDATA/pgtantivy/<name>/`, upsert-style `add` / `remove`, trigger auto-sync (one tantivy commit per transaction)
- **Honest staleness signal**: WAL-LSN drift detection per build/write
- **Portable snapshot bundles** with FNV integrity checks, opstamp versioning, dual-writer fence, retention/GC — on disk or **S3/object storage** (whole-bundle download, or range-read directly over S3)
- **PostgreSQL 17 / 18 / 19** (pg18 added in v0.5.0), one `.so` per major version

## Provenance

Clean-room design: architecture notes were taken from ParadeDB's BSD-3 `pg_search`, no code. Everything here ships under MIT.
