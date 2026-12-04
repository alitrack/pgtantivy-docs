---
title: 环境要求
weight: 1
---

# 环境要求

| 依赖 | 版本 | 说明 |
|:---|:---|:---|
| PostgreSQL | **17 / 18 / 19** | 每个大版本一个 `.so`——用对应 feature 构建（`pg17` / `pg18` / `pg19`）；PG18 支持自 v0.5.0 起 |
| pgrx | **0.20** | v0.5.0 从 0.13.1 升级；pgrx 0.20 支持 PG 15–19，本仓面向 17/18/19 |
| Rust | **1.99.1+** | pgrx 0.20 要求 |
| tantivy | 0.24 | 搜索引擎内核 |
| jieba-rs | 0.7 | 中文分词 |

索引 AM 处理器的 `IndexAmRoutine` 处理在每个大版本上有差异，且显式按版本门控：PG17/PG18 `palloc` 一份拷贝（core 在 `DefineIndex` 里 `pfree`），PG19 用进程生命周期 `static`；PG18+PG19 经 `TupleDescAttr()` C-shim 读 `TupleDesc` 属性；PG18 的 `relopt_parse_elt` 新增 `isset_offset` 字段（此处置 0）。
