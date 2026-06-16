---
name: scaffold-readme
description: |
  Generate a clear, well-structured README.md for a project from its actual
  contents. Use when a repo has no README, or the README is stale and you want
  one regenerated from the code, scripts, and config that exist now.
---

# scaffold-readme

A small original example skill (authored by Ithelastghostl) that ships with the
library so the structure is demonstrated and the IDE's Skills pill isn't empty.

## What it does

Given a project directory, produce a README that covers:

1. **What it is** — one-paragraph summary inferred from the code/package metadata.
2. **Setup** — install/build/run commands derived from `package.json`/`Makefile`/etc.
3. **Layout** — the top-level directories and what each holds.
4. **Usage** — the primary entry points and how to invoke them.

## How to use

Run it against the open project; review the generated README before committing —
it's a draft from current contents, not a substitute for project-specific context.
