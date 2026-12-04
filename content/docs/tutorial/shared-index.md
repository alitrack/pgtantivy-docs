---
title: Shared Index
weight: 3
---

# Shared Index: bundles and S3

pgtantivy ships two ways to move a built index to other nodes — both integrity-checked, versioned by a monotonic `opstamp`, and fenced against dual writers.

## Snapshot bundles (approach 1, local disk)

```sql
SELECT pgtantivy_export_index('docs_idx', '/data/bundles', 'writer-A', 5);
-- → /data/bundles/docs_idx-<opstamp>.bundle  (manifest + all segment files)
SELECT pgtantivy_bundle_info('/data/bundles/docs_idx-1.bundle');
SELECT pgtantivy_import_index('/data/bundles/docs_idx-1.bundle', 'docs_replica');
```

- The manifest carries a format tag, opstamp, writer_id, doc count, build-time LSN anchor, and a **per-file size + FNV-1a checksum** for every segment file.
- Import re-verifies every checksum before extracting — a corrupted/tampered bundle is **rejected, never silently loaded**.
- The first export fences the index to its `writer_id`; a later export under a different identity is refused (dual-writer protection).
- `keep = N` retains the N newest bundles (0/NULL = keep all).

## S3 / object storage

```sql
SELECT pgtantivy_export_to_s3(
  'docs_idx', 'http://s3.internal:9000', 'fti-bundles', 'us-east-1',
  'AK', 'SK', 'fti', 'writer-A', 5);
SELECT * FROM pgtantivy_list_s3(
  'http://s3.internal:9000', 'fti-bundles', 'us-east-1', 'AK', 'SK', 'fti', 'docs_idx');
SELECT pgtantivy_import_from_s3(
  'http://s3.internal:9000', 'fti-bundles', 'us-east-1', 'AK', 'SK', 'fti',
  'docs_idx-1.bundle', 'docs_replica');
```

Each bundle file becomes one object under `<prefix>/<name>-<opstamp>.bundle/`; **`manifest.json` is uploaded last** as the published marker, so a half-uploaded bundle is never visible. Auth is per-call (endpoint/region/keys as args) — works against any S3-compatible store (verified on MinIO).

## Approach 2: open the bundle directly over S3

```sql
SELECT pgtantivy_load_s3('http://s3:9000', 'fti-bundles', 'us-east-1',
                         'AK', 'SK', 'fti', 'docs_idx-1.bundle', 'docs_replica_s3dir',
                         'the,highest-frequency,terms');   -- warm_terms (optional)
SELECT * FROM pgtantivy_search('docs_replica_s3dir', 'your query', 20);

-- version control in place: NULL = newest published; a bundle name = pin/rollback
SELECT pgtantivy_reload_s3('docs_replica_s3dir', NULL);
SELECT pgtantivy_reload_s3('docs_replica_s3dir', 'docs_idx-3.bundle');

-- replica lag health: UP-TO-DATE / LAGGING (serving op X; source is op Y) / SOURCE-UNKNOWN
SELECT pgtantivy_s3_status('docs_replica_s3dir');
```

No whole-bundle download, no local index files — tantivy range-GETs only what each query touches. Cold first reads pull a fraction of the bundle (~23% on the spike's 231 KB bundle); warm reads with the split cache primed pull ~1% at **7.6× lower latency**. The whole-file split cache is bounded by `PGTANTIVY_S3_CACHE_BYTES` (default 128 MiB, `0` = unbounded) — a tiny budget degrades warm reads to re-fetching: slower, never wrong, never OOM.

## Which approach?

- **Approach 1** (`pgtantivy_import_from_s3`): whole-bundle download + local mmap — pick it for small bundles, low read rates, same-rack nodes.
- **Approach 2** (`pgtantivy_load_s3`): range-read — pick it when bundles are big, reads are frequent, or nodes cross availability zones.

## Fleet coordination (control plane)

`tools/s3_coordinator.py` adds a single atomic target object (`<prefix>/control/<name>.target.json`) with `get-target` / `set-target` / `canary` / `release` / `status`: a release canaries every node in an isolated session first and publishes the target only if all pass — buying **pinning**, **coordinated rollback** (one control write reverts the fleet), and **canary gating** (a down node blocks the release). The extension itself stays unmodified; honest boundary: each backend converges at its own loop tick.
