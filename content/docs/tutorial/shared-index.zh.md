---
title: 共享索引
weight: 3
---

# 共享索引：bundle 与 S3

pgtantivy 提供两条把已建索引搬到其他节点的路径——都带完整性校验、以单调 `opstamp` 版本化、并对双写者设围栏。

## 快照 bundle（方式 1，本地磁盘）

```sql
SELECT pgtantivy_export_index('docs_idx', '/data/bundles', 'writer-A', 5);
-- → /data/bundles/docs_idx-<opstamp>.bundle（manifest + 全部段文件）
SELECT pgtantivy_bundle_info('/data/bundles/docs_idx-1.bundle');
SELECT pgtantivy_import_index('/data/bundles/docs_idx-1.bundle', 'docs_replica');
```

- manifest 记录格式标签、opstamp、writer_id、文档数、构建时 LSN 锚点，以及每个段文件的**大小 + FNV-1a 校验和**。
- 导入前逐文件重验校验和——损坏/被篡改的 bundle 会被**拒绝，绝不静默加载**。
- 首次导出会把索引围栏到其 `writer_id`；之后以不同身份导出会被拒绝（双写者保护）。
- `keep = N` 只保留最新的 N 个 bundle（0/NULL = 全保留）。

## S3 / 对象存储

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

每个 bundle 文件是 `<prefix>/<name>-<opstamp>.bundle/` 下的一个对象；**`manifest.json` 最后上传**，作为「已发布」标记——传了一半的 bundle 对读者不可见。鉴权按调用传参（endpoint/region/keys），兼容任何 S3 兼容存储（已在 MinIO 上验证）。

## 方式 2：经 S3 range-read 直读 bundle

```sql
SELECT pgtantivy_load_s3('http://s3:9000', 'fti-bundles', 'us-east-1',
                         'AK', 'SK', 'fti', 'docs_idx-1.bundle', 'docs_replica_s3dir',
                         'the,highest-frequency,terms');   -- warm_terms（可选）
SELECT * FROM pgtantivy_search('docs_replica_s3dir', 'your query', 20);

-- 版本控制：NULL = 最新已发布版本；指定 bundle 名 = 定版/回滚
SELECT pgtantivy_reload_s3('docs_replica_s3dir', NULL);
SELECT pgtantivy_reload_s3('docs_replica_s3dir', 'docs_idx-3.bundle');

-- 副本滞后健康度：UP-TO-DATE / LAGGING（在服务 op X；源是 op Y）/ SOURCE-UNKNOWN
SELECT pgtantivy_s3_status('docs_replica_s3dir');
```

不整包下载、不落本地索引文件——tantivy 只对查询触碰的部分发 range-GET。冷首读只拉 bundle 的一小部分（spike 的 231 KB bundle 上约 23%）；split cache 预热后的热读约 1%、**延迟降低 7.6 倍**。整文件 split cache 受 `PGTANTIVY_S3_CACHE_BYTES` 约束（默认 128 MiB，`0` = 不限）——预算过小只会把热读退化为重新拉取：变慢，但不会错、不会 OOM。

## 选哪条路？

- **方式 1**（`pgtantivy_import_from_s3`）：整包下载 + 本地 mmap——bundle 小、读频低、同机架时选它。
- **方式 2**（`pgtantivy_load_s3`）：range-read——bundle 大、读频高、跨可用区时选它。

## 集群协调（控制面）

`tools/s3_coordinator.py` 增加一个原子目标对象（`<prefix>/control/<name>.target.json`），提供 `get-target` / `set-target` / `canary` / `release` / `status`：发布前先在隔离会话里对每个节点 canary，全部通过才写目标——换来**定版（pinning）**、**协调回滚**（一次控制面写回滚全舰队）与 **canary 闸门**（节点挂了发布被阻断）。扩展本身零改动；诚实边界：各 backend 按自身循环节拍收敛。
