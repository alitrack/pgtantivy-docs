---
title: Requirements
weight: 1
---

# Requirements

| dependency | version | notes |
|:---|:---|:---|
| PostgreSQL | **17 / 18 / 19** | one `.so` per major version — build with the matching feature (`pg17` / `pg18` / `pg19`); PG18 support added in v0.5.0 |
| pgrx | **0.20** | v0.5.0 upgraded from 0.13.1; pgrx 0.20 supports PG 15–19 but this crate targets 17/18/19 |
| Rust | **1.99.1+** | required by pgrx 0.20 |
| tantivy | 0.24 | search engine core |
| jieba-rs | 0.7 | Chinese segmentation |

The index-AM handler's `IndexAmRoutine` handling differs per major version and is gated explicitly: PG17/PG18 `palloc` a copy (core `pfree`s it in `DefineIndex`), PG19 uses a process-lifetime `static`; PG18+PG19 read `TupleDesc` attributes via the `TupleDescAttr()` C-shim; PG18's `relopt_parse_elt` gained an `isset_offset` field (set to 0 here).
