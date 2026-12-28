# Linkbase git conventions

How we commit, branch, and merge.

## Commits — Conventional Commits

- Follow **Conventional Commits**: `type: subject`.
- Types: **`feat`**, **`fix`**, **`docs`**, **`refactor`**, **`test`**, **`chore`**.
- Subject is a **short, imperative** phrase (e.g. `feat: add link reordering`, `fix: redirect expired session to sign-in`).

## Branches — type/feature

- Name branches by **type and feature**: e.g. `feat/add-links`, `fix/session-redirect`.
- Each feature is built on **its own branch**.

## Pull requests

- Merge through a **pull request** — **never commit straight to `main`**.
- Keep a **clean history** in PRs.
- A **human review step is required before merge**.
