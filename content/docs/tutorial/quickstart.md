---
title: Quickstart
weight: 1
---

# Quickstart

All examples assume `CREATE EXTENSION pgtantivy;` has run.

## Build a persistent index

```sql
SELECT pgtantivy_create('docs_idx',
  (SELECT json_agg(json_build_object('id', doc_id, 'text', body))::text
   FROM docs),
  'chinese');
-- → persisted to $PGDATA/pgtantivy/docs_idx/ (MmapDirectory, survives restarts)

SELECT pgtantivy_load('docs_idx');   -- reload after restart / new session
SELECT * FROM pgtantivy_list();      -- name, loaded, doc count
SELECT pgtantivy_version();
```

## Search and highlight

```sql
-- BM25 search (AND semantics across words), top-k
SELECT id, score FROM pgtantivy_search('docs_idx', '量子 计算', 10);

-- highlighted fragment (Chinese-safe)
SELECT pgtantivy_snippet('docs_idx', '量子比特', body) FROM docs WHERE doc_id = 1;
```

## Incremental writes

```sql
-- upsert semantics: same id replaces
SELECT pgtantivy_add('docs_idx',
  '[{"id": 90001, "text": "量子比特的相干时间是量子计算核心指标"}]');
SELECT pgtantivy_remove('docs_idx', ARRAY[90002]);
```

## Drift detection (honest staleness signal)

The index is a snapshot: heap DML after a build is not re-indexed. Every build/write records the current WAL insertion LSN; compare it to the live position:

```sql
SELECT pgtantivy_drift_check('docs_idx');  -- false right after a build/write
SELECT pgtantivy_touch('docs_idx');        -- push the anchor to now
```

Caveat: the LSN is global to the cluster — DML on *any* table advances it, so treat drift as a staleness **signal**, not a correctness gate. A stale index warns on `pgtantivy_load` but stays queryable.

## Real index access method (v0.3.0+)

```sql
CREATE INDEX docs_fts ON docs USING pgtantivy (body)
  WITH (text_column = 'body', id_column = 'doc_id', language = 'chinese');

-- plans as a Bitmap Index Scan over the tantivy sidecar (no heap recheck)
SELECT * FROM docs WHERE body @@@ '量子 计算';

-- segment merging: automatic + manual threshold (default 8, 0 = off)
SET pgtantivy.merge_threshold = 8;
```

## Trigger auto-sync

```sql
CREATE TRIGGER pgtantivy_sync
  AFTER INSERT OR UPDATE OR DELETE ON docs
  FOR EACH ROW EXECUTE PROCEDURE
  pgtantivy_sync_trigger('docs_idx', 'doc_id', 'body');
-- INSERT/UPDATE/DELETE visible after COMMIT; ROLLBACK discards cleanly;
-- a 1000-row INSERT makes ONE segment, not a thousand.
```
