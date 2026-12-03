---
name: dependency-bumps
description: Where tool versions are pinned in BamDoodle besides the manifests, to check on any dependency/toolchain bump
metadata:
  type: feedback
---

On a dependency bump, pnpm is pinned in three places: root `package.json` packageManager, `mise.toml`, and `Dockerfile` (`npm install -g pnpm@...`); the Dockerfile was missed on 2026-12-03.
**Why:** `just check` and CI's pnpm/action-setup read packageManager, so a stale Dockerfile pin still passes locally.
**How to apply:** grep for the old version string across Dockerfile, mise.toml, .github/workflows, AGENTS.md, docs/decisions/0001-stack.md and `.claude/skills/`.
