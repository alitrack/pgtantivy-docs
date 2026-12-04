---
title: 安装
weight: 2
---

# 安装

pgtantivy 以源码分发；为目标大版本构建对应的 `.so`。

## 从源码构建

```bash
# PostgreSQL 17
cargo build --release --no-default-features --features pg17
# PostgreSQL 18（v0.5.0 起）
cargo build --release --no-default-features --features pg18
# PostgreSQL 19
cargo build --release --no-default-features --features pg19

# 若你的 PG 由 pgrx 托管：
cargo pgrx install --pg17   #（或 --pg18 / --pg19）
```

把构建出的 `.so` + SQL 放到 PostgreSQL 可见的位置（打包或 `cargo pgrx install` 会处理），然后启用扩展：

```sql
CREATE EXTENSION pgtantivy;
```

## 索引目录

索引目录默认 `$PGDATA/pgtantivy`，可按会话/角色覆盖：

```sql
SET pgtantivy.index_dir = '/data/fti';
```

## 验证

```sql
SELECT pgtantivy_version();
SELECT * FROM pgtantivy_list();
```

预编译发布物：见 [releases 页](https://github.com/alitrack/pgtantivy/releases)——若无匹配平台的产物，按上文从源码构建。
