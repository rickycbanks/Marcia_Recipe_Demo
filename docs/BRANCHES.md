# Repositories & branch system

[← Back to Marcia Recipe](../README.md)

## Repositories

All application development happens in
[`rickycbanks/Marcia_Recipe`](https://github.com/rickycbanks/Marcia_Recipe). This repository
(`Marcia_Recipe_Demo`) is a downstream deploy target only — **never commit feature work here**.

| Repository | Purpose |
| --- | --- |
| `rickycbanks/Marcia_Recipe` | Source of truth. Development on `develop`; tested code promoted to `main`. |
| `rickycbanks/Marcia_Recipe_Demo` (this repo, public) | Public demo instance at [recipes-demo.inthesky.dev](https://recipes-demo.inthesky.dev), seeded and auto-reset every hour. |
| [`rickycbanks/Marcia_Recipe_Personal`](https://github.com/rickycbanks/Marcia_Recipe_Personal) (private) | Personal instance at [recipes.inthesky.dev](https://recipes.inthesky.dev). Receives only the stable `main` branch, after a manual approval. |

## How this repo is updated

```
feature branches ──PR──▶ develop (upstream) ── auto-sync Action ──▶ main (this repo) ──▶ Deploy Demo
```

- Every push to upstream `develop` triggers the `Sync to Demo` workflow in `Marcia_Recipe`,
  which merges upstream `develop` into this repo's `main` and pushes. That push triggers the
  `Deploy Demo` workflow here. Sync is strictly one-way; never push feature code back upstream.
- The sync uses a fine-grained token (`SYNC_TOKEN` secret in upstream, Contents read/write on
  this repo). It expires **2027-03-19** and must be rotated (new token → update the secret)
  before then.
- On a merge conflict the sync workflow fails without pushing; resolve locally by merging
  upstream `develop` into `main` here, then push.

## Files this repo owns

Merges from upstream must not overwrite these; conflicts are resolved in favour of this repo:

- `.github/workflows/` — `deploy-demo.yml`, `reset-demo.yml`, `validate-demo-seed.yml`
- `scripts/demo-seed/`, `scripts/*-demo-seed.ts` — the immutable seed and its tooling
- `tests/unit/demo-seed.test.ts`
- Site deltas in `docker-compose.yml` (port 3001, `seed-restore` service, demo volume/DATA_ROOT),
  `Dockerfile` (`tools` stage), and the `cli:*demo-seed` scripts in `package.json`
- This file (`docs/BRANCHES.md`)

Upstream-owned paths that must never appear here: `.github/workflows/sync-*.yml`,
`scripts/sync-sites.sh` (delete them if a merge brings them in).

## Demo instance

A live demo is hosted at **https://recipes-demo.inthesky.dev**:

- **Username:** `demo`
- **Password:** `demo123456`

The demo is **reset to a seeded state every hour** (at :00 UTC) via the `Reset Demo` action in
this repository, restoring from an immutable seed committed here. Any changes made to the
demo — new recipes, edited recipes, new accounts — are wiped on the next reset.

> **Security note:** the demo account is intentionally low-security. Do not store anything
> sensitive on the demo instance. The personal instance is a separate repository with its own
> credentials and data volume, and receives code only from upstream `main` after testing here
> and a manual approval click in GitHub Actions.
