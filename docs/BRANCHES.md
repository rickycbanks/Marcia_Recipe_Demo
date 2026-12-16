# About this repository

[← Back to README](../README.md)

This repository builds and deploys the **public demo instance** of
[Marcia Recipe](https://github.com/rickycbanks/Marcia_Recipe).

- **Live demo:** https://recipes-demo.inthesky.dev — sign in with the demo account (see README).
- **Reset to a seeded state every hour** (at :00 UTC) by the `Reset Demo` action; every deploy
  runs the same seed restore automatically.
- The seed lives in `scripts/demo-seed/` and is validated by CI on changes to it
  (`Validate Demo Seed`).
- Feature development happens in the main Marcia Recipe repository; its `main` is merged into
  this repo's `main` by `scripts/sync-sites.sh` (see the dev repo's docs).

**Deploys:** push to `main` → `Deploy Demo` action → build on the Oracle Cloud host
(`~/marcia-recipe-demo`, port 3001 behind Caddy).

> **Security note:** the demo account is intentionally low-security. Do not store anything
> sensitive on the demo instance.
