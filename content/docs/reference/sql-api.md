---
title: SQL API
weight: 1
---

# SQL API

## Index lifecycle

| call | purpose |
|:---|:---|
| `pgtantivy_create(name, json_rows, language)` | build a persistent index from JSON rows (`id` + `text`); `chinese` / `english` tokenizers |
| `pgtantivy_load(name)` | (re)load an index into this backend after restart |
| `pgtantivy_list()` | name, loaded flag, doc count |
| `pgtantivy_version()` | extension version |
| `pgtantivy_add(name, json_rows)` | incremental upsert (same id replaces) |
| `pgtantivy_remove(name, ids[])` | incremental delete |

## Search

| call | purpose |
|:---|:---|
| `pgtantivy_search(name, query, k)` | BM25 top-k, AND semantics across words; returns `(id, score)` |
| `pgtantivy_snippet(name, query, text)` | highlighted fragment, `[HIGHLIGHT]...[/HIGHLIGHT]` markers |
| `pgtantivy_hybrid(fts_idx, query, vec_table, vec_col, id_col, weights, metric, candidates, k, rrf_k)` | BM25 + pgvector ANN fused with RRF (v0.4.0+) |

## Index access method (v0.3.0+)

```sql
CREATE INDEX ... USING pgtantivy (col) WITH (text_column, id_column, language)
WHERE col @@@ 'query'          -- Bitmap Index Scan over the tantivy sidecar
SET pgtantivy.merge_threshold  -- segment merge trigger (default 8, 0 = off)
```

## Staleness (drift)

| call | purpose |
|:---|:---|
| `pgtantivy_drift_check(name)` | true = WAL advanced since the last build/write (cluster-global signal) |
| `pgtantivy_touch(name)` | push the drift anchor to now |

## Bundles & S3

| call | purpose | since |
|:---|:---|:---|
| `pgtantivy_export_index(name, dest, writer_id, keep)` | local snapshot bundle (FNV manifest, dual-writer fence, retention) | ≤ v0.4.0 |
| `pgtantivy_bundle_info(path)` | manifest JSON of a bundle | ≤ v0.4.0 |
| `pgtantivy_import_index(path, new_name)` | verify + register a bundle as a new index | ≤ v0.4.0 |
| `pgtantivy_export_to_s3(name, endpoint, bucket, region, ak, sk, prefix, writer_id, keep)` | publish a bundle to S3 (manifest last = published marker) | by v0.4.0 |
| `pgtantivy_list_s3(...)` | published versions (opstamp, bundle, n_docs), newest first | ≤ v0.4.0 |
| `pgtantivy_import_from_s3(...)` | download + FNV verify + register | ≤ v0.4.0 |
| `pgtantivy_load_s3(..., warm_terms)` | open the bundle directly over S3 (range-read, approach 2) | ≤ v0.4.0 |
| `pgtantivy_reload_s3(name, target)` | NULL = follow newest; bundle name = pin/rollback | ≤ v0.4.0 |
| `pgtantivy_s3_status(name)` | UP-TO-DATE / LAGGING / SOURCE-UNKNOWN | ≤ v0.4.0 |

## Triggers & GUCs

| item | purpose |
|:---|:---|
| `pgtantivy_sync_trigger(idx, id_col, text_col)` | row-trigger procedure; one tantivy commit per index per transaction |
| `pgtantivy.index_dir` | index directory (default `$PGDATA/pgtantivy`) |
| `pgtantivy.merge_threshold` | automatic segment merging (default 8, 0 = off) |
| `PGTANTIVY_S3_CACHE_BYTES` | S3 split-cache byte budget (default 128 MiB, 0 = unbounded) |

Unchanged since v0.4.0: Chinese-first BM25 (jieba), snippets, hybrid search, drift detection, snapshot bundles, S3 transfer (approach 1 download + approach 2 range-read), trigger auto-sync, multi-replica version-release coordinator.
