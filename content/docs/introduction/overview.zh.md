---
title: 总览
weight: 1
---

# 总览

pgtantivy 把**中文优先的 BM25 全文检索**带进 PostgreSQL：单个 MIT 扩展，基于 [tantivy](https://github.com/quickwit-oss/tantivy) 搜索引擎与 [jieba-rs](https://github.com/messense/jieba-rs) 分词，经 [pgrx](https://github.com/pgcentralfoundation/pgrx) 接入。

## 问题

PostgreSQL 原生 FTS（`to_tsvector('simple', ...)`）没有中文分词器：一句 60 字的话会变成**一个词元**。在 10 万行中文语料上，50 条真实查询命中 **0/50**（基准在 `tests/`）。整句成词让每条查询都退化成唯一键探测——这是能力缺口，不是调优问题。

## 你能得到什么

- **jieba 分词 + BM25 排序** —— 每个索引可选 `chinese` / `english` 分词器
- **真正的索引访问方法**（v0.3.0 起）：`CREATE INDEX ... USING pgtantivy (body) WITH (...)`，随后 `WHERE body @@@ '查询'` 走 **Bitmap Index Scan**（BM25 匹配，无堆回表）
- **服务端混合检索**（v0.4.0 起）：`pgtantivy_hybrid` 用 RRF 融合 BM25 与 pgvector ANN——向量部分委托给 pgvector，无第二个索引 AM，无额外 WAL 面
- **高亮片段**：`[HIGHLIGHT]...[/HIGHLIGHT]` 标记（中文安全）
- **持久化 + 增量**：MmapDirectory 落在 `$PGDATA/pgtantivy/<name>/`，upsert 语义的 `add` / `remove`，触发器自动同步（每事务一次 tantivy commit）
- **诚实的过期信号**：每次构建/写入记录 WAL LSN 漂移检测
- **可移植快照 bundle**：FNV 完整性校验、opstamp 版本化、双写者围栏、保留/GC——本地磁盘或 **S3/对象存储**（整包下载，或 range-read 直读）
- **PostgreSQL 17 / 18 / 19**（pg18 自 v0.5.0 起新增），每个大版本一个 `.so`

## 出处

净室设计：架构思路笔记来自 ParadeDB 的 BSD-3 `pg_search`，未使用其代码。本仓全部代码 MIT 许可。
