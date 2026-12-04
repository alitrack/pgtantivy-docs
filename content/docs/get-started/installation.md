---
title: Installation
weight: 2
---

# Installation

pgtantivy ships as source; build the `.so` for your target major version.

## Build from source

```bash
# PostgreSQL 17
cargo build --release --no-default-features --features pg17
# PostgreSQL 18 (since v0.5.0)
cargo build --release --no-default-features --features pg18
# PostgreSQL 19
cargo build --release --no-default-features --features pg19

# or, if your PG is pgrx-managed:
cargo pgrx install --pg17   # (or --pg18 / --pg19)
```

Then place the built `.so` + SQL where your PostgreSQL can see them (packaging or `cargo pgrx install` handles this), and enable the extension:

```sql
CREATE EXTENSION pgtantivy;
```

## Index location

The index directory defaults to `$PGDATA/pgtantivy`; override per session or per role:

```sql
SET pgtantivy.index_dir = '/data/fti';
```

## Verify

```sql
SELECT pgtantivy_version();
SELECT * FROM pgtantivy_list();
```

Prebuilt release artifacts: check the [releases page](https://github.com/alitrack/pgtantivy/releases) — if no artifact matches your platform, build from source as above.
