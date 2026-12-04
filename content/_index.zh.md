---
title: pgtantivy
weight: 1
---

# pgtantivy

**面向 PostgreSQL 的中文优先 BM25 全文检索** —— [tantivy](https://github.com/quickwit-oss/tantivy) + [jieba-rs](https://github.com/messense/jieba-rs)，经 [pgrx](https://github.com/pgcentralfoundation/pgrx) 构建。MIT 许可，净室设计（架构思路来自 ParadeDB 的 BSD-3 `pg_search`，未使用其代码）。

> PostgreSQL 原生 FTS 不做中文分词：一句 60 字的话会变成**一个词元**。在 10 万行中文语料上，50 条真实查询命中 **0/50**。pgtantivy 用 jieba 分词、BM25 排序 —— **recall@10 = 1.00**。

- 真正的索引访问方法：`CREATE INDEX ... USING pgtantivy` + `WHERE body @@@ '查询'` 走 Bitmap Index Scan
- 服务端混合检索：BM25 + pgvector ANN，RRF（倒数排名融合）合成
- 持久化、增量写入、触发器同步；快照 bundle + S3/对象存储传输（整包下载或 range-read 直读）
- PostgreSQL **17 / 18 / 19**，一个扩展，MIT

快速入口：[总览](/zh/docs/introduction/overview/) · [安装](/zh/docs/get-started/installation/) · [快速上手](/zh/docs/tutorial/quickstart/) · [SQL API](/zh/docs/reference/sql-api/)
