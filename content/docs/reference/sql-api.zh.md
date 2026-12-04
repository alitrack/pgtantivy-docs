---
title: SQL API
weight: 1
---

# SQL API

## 索引生命周期

| 调用 | 用途 |
|:---|:---|
| `pgtantivy_create(name, json_rows, language)` | 从 JSON 行（`id` + `text`）构建持久化索引；`chinese` / `english` 分词器 |
| `pgtantivy_load(name)` | 重启后把索引（重新）加载进当前 backend |
| `pgtantivy_list()` | 名称、加载状态、文档数 |
| `pgtantivy_version()` | 扩展版本 |
| `pgtantivy_add(name, json_rows)` | 增量 upsert（同 id 覆盖） |
| `pgtantivy_remove(name, ids[])` | 增量删除 |

## 检索

| 调用 | 用途 |
|:---|:---|
| `pgtantivy_search(name, query, k)` | BM25 top-k，词间 AND 语义；返回 `(id, score)` |
| `pgtantivy_snippet(name, query, text)` | 高亮片段，`[HIGHLIGHT]...[/HIGHLIGHT]` 标记 |
| `pgtantivy_hybrid(fts_idx, query, vec_table, vec_col, id_col, weights, metric, candidates, k, rrf_k)` | BM25 + pgvector ANN 的 RRF 融合（v0.4.0+） |

## 索引访问方法（v0.3.0+）

```sql
CREATE INDEX ... USING pgtantivy (col) WITH (text_column, id_column, language)
WHERE col @@@ 'query'          -- 走 tantivy 侧车的 Bitmap Index Scan
SET pgtantivy.merge_threshold  -- 段合并阈值（默认 8，0 = 关闭）
```

## 过期（漂移）

| 调用 | 用途 |
|:---|:---|
| `pgtantivy_drift_check(name)` | true = 上次构建/写入后 WAL 已推进（集群全局信号） |
| `pgtantivy_touch(name)` | 把漂移锚点推到现在 |

## Bundle 与 S3

| 调用 | 用途 | 起始版本 |
|:---|:---|:---|
| `pgtantivy_export_index(name, dest, writer_id, keep)` | 本地快照 bundle（FNV manifest、双写者围栏、保留策略） | ≤ v0.4.0 |
| `pgtantivy_bundle_info(path)` | 读取 bundle 的 manifest JSON | ≤ v0.4.0 |
| `pgtantivy_import_index(path, new_name)` | 校验并把 bundle 注册为新索引 | ≤ v0.4.0 |
| `pgtantivy_export_to_s3(...)` | 把 bundle 发布到 S3（manifest 最后传 = 发布标记） | ≤ v0.4.0 |
| `pgtantivy_list_s3(...)` | 已发布版本（opstamp, bundle, n_docs），最新在前 | ≤ v0.4.0 |
| `pgtantivy_import_from_s3(...)` | 下载 + FNV 校验 + 注册 | ≤ v0.4.0 |
| `pgtantivy_load_s3(..., warm_terms)` | 经 S3 range-read 直读 bundle（方式 2） | ≤ v0.4.0 |
| `pgtantivy_reload_s3(name, target)` | NULL = 跟最新；bundle 名 = 定版/回滚 | ≤ v0.4.0 |
| `pgtantivy_s3_status(name)` | UP-TO-DATE / LAGGING / SOURCE-UNKNOWN | ≤ v0.4.0 |

## 触发器与 GUC

| 项 | 用途 |
|:---|:---|
| `pgtantivy_sync_trigger(idx, id_col, text_col)` | 行触发器过程；每索引每事务一次 tantivy commit |
| `pgtantivy.index_dir` | 索引目录（默认 `$PGDATA/pgtantivy`） |
| `pgtantivy.merge_threshold` | 自动段合并（默认 8，0 = 关闭） |
| `PGTANTIVY_S3_CACHE_BYTES` | S3 split-cache 字节预算（默认 128 MiB，0 = 不限） |

自 v0.4.0 起未变：中文优先 BM25（jieba）、片段高亮、混合检索、漂移检测、快照 bundle、S3 传输（方式 1 下载 + 方式 2 range-read）、触发器自动同步、多副本版本发布协调器。
