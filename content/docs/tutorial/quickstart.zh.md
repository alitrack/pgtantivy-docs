---
title: 快速上手
weight: 1
---

# 快速上手

以下示例假定已执行 `CREATE EXTENSION pgtantivy;`。

## 建持久化索引

```sql
SELECT pgtantivy_create('docs_idx',
  (SELECT json_agg(json_build_object('id', doc_id, 'text', body))::text
   FROM docs),
  'chinese');
-- → 持久化到 $PGDATA/pgtantivy/docs_idx/（MmapDirectory，重启后仍在）

SELECT pgtantivy_load('docs_idx');   -- 重启/新会话后重新加载
SELECT * FROM pgtantivy_list();      -- 名称、加载状态、文档数
SELECT pgtantivy_version();
```

## 检索与高亮

```sql
-- BM25 检索（词间 AND 语义），top-k
SELECT id, score FROM pgtantivy_search('docs_idx', '量子 计算', 10);

-- 高亮片段（中文安全）
SELECT pgtantivy_snippet('docs_idx', '量子比特', body) FROM docs WHERE doc_id = 1;
```

## 增量写入

```sql
-- upsert 语义：同 id 覆盖
SELECT pgtantivy_add('docs_idx',
  '[{"id": 90001, "text": "量子比特的相干时间是量子计算核心指标"}]');
SELECT pgtantivy_remove('docs_idx', ARRAY[90002]);
```

## 漂移检测（诚实的过期信号）

索引是快照：构建之后的堆表 DML 不会被重新索引。每次构建/写入都会记录当时的 WAL 插入 LSN，可与活位置比较：

```sql
SELECT pgtantivy_drift_check('docs_idx');  -- 刚构建/写入后为 false
SELECT pgtantivy_touch('docs_idx');        -- 把锚点推到现在
```

注意：LSN 是集群全局的——*任何*表的 DML 都会推进它，所以 drift 是过期**信号**，不是正确性闸门。过期索引在 `pgtantivy_load` 时会告警，但仍可查询。

## 真正的索引访问方法（v0.3.0+）

```sql
CREATE INDEX docs_fts ON docs USING pgtantivy (body)
  WITH (text_column = 'body', id_column = 'doc_id', language = 'chinese');

-- 以 Bitmap Index Scan 走 tantivy 侧车索引（无堆回表）
SELECT * FROM docs WHERE body @@@ '量子 计算';

-- 段合并：自动 + 手动阈值（默认 8，0 = 关闭）
SET pgtantivy.merge_threshold = 8;
```

## 触发器自动同步

```sql
CREATE TRIGGER pgtantivy_sync
  AFTER INSERT OR UPDATE OR DELETE ON docs
  FOR EACH ROW EXECUTE PROCEDURE
  pgtantivy_sync_trigger('docs_idx', 'doc_id', 'body');
-- INSERT/UPDATE/DELETE 在 COMMIT 后可见；ROLLBACK 干净丢弃；
-- 一次 1000 行 INSERT 只产生一个段，而不是一千个。
```
