# pgtantivy-docs

Documentation site for [pgtantivy](https://github.com/alitrack/pgtantivy) — Chinese-first BM25 full-text search for PostgreSQL — built with the [OINK Hugo theme](https://github.com/pgsty/oink) (Hugo Module, pinned **v1.8.0** in `go.mod`). English + 简体中文.

Live: <https://alitrack.github.io/pgtantivy-docs/>

## Local build

Requires Git, Hugo (0.170+), and Go (module resolution needs **Go ≥ 1.27.4** — the CI workflow pins 1.27.4). No Node.js, npm, or Sass.

```sh
hugo server             # http://localhost:1313/pgtantivy-docs/
hugo --gc --minify      # production build into public/
```

On an older local Go, point the theme at a local checkout instead (env-only, never committed):

```sh
HUGO_MODULE_REPLACEMENTS="github.com/pgsty/oink -> /path/to/oink-clone" \
GOTOOLCHAIN=local hugo server
```

## Layout

- `content/docs/` — Introduction, Get Started, Tutorial, Reference (each page `*.md` + `*.zh.md`)
- `content/release/` — version notes (mirrored from upstream releases)
- `data/home/{en,zh}.yaml` — landing sections (hero / cards / cta)
- `.github/workflows/github-pages.yaml` — build & deploy to GitHub Pages (Go 1.27.4 pinned)

Content facts are sourced from the pgtantivy repository README and release notes; keep the two languages in sync when editing.

## Agent skill

Hand this URL to any coding agent to build or edit the site: <https://oink.pgsty.com/skill.md>
