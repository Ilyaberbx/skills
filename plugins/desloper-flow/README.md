# desloper-flow

A stateful, autonomous **nightly orchestrator** for any git repo. It runs while you sleep, keeps the codebase clean and safe, and hands you a single PR to merge in the morning.

```
/plugin marketplace add Ilyaberbx/skills
/plugin install desloper-flow@skills
```

## What it does

Each run, desloper:

1. **Preflight** — guards bail cheaply: a PR already open, or nothing new since the last run, and it exits.
2. **Explore** — three parallel subagents sweep the changed scope through bundled lenses: codebase consistency / duplication, performance, and security.
3. **Plan** — merges the reports into a severity-ranked PRD and splits the work into vertical, TDD-able slices. Fixes critical/high/medium; defers low.
4. **Execute** — one executor per slice in its own git worktree. Behavioral & security slices go red→green→refactor; pure refactors run under the existing green suite.
5. **Verify** — runs your `verifyCommands` as a hard gate. Optional, non-fatal browser checks for UI slices. Fails closed — never ships red.
6. **Open PR** — one PR, caveman-style body, with a watermark so the next run only sees what's new.

It **orchestrates** — it spawns subagents and only does fix work itself as a backstop.

## Self-contained

The explore/plan/execute phases use bundled reference lenses in [`skills/desloper-flow/references/`](skills/desloper-flow/references) — no other skills required. If you *do* have richer equivalents installed (a code-review, security-review, or TDD skill), desloper prefers them and treats the bundled lens as the floor.

## Configure

Repo-specific settings live in `.desloper/config.json` at the target repo root (auto-detected and written on the first run). Full schema and auto-detection rules: **[config.md](skills/desloper-flow/config.md)**.

Key fields: `baseBranch`, `workBranch`, `verifyCommands` (the hard gate), `rulesDirs`, `neverTouch`, slice caps, `uiVerify`.

## State

desloper commits two small files into the PR (not gitignored):

- `.desloper/state.json` — the watermark (`lastDeslopedCommit`, `lastRunAt`, `lastPr`). Advances onto your base branch only when you merge.
- `.desloper/runs/<date>/` — that run's PRD + slice plans, kept for review (last 3 runs retained).

## Run nightly

Wire `/desloper-flow` to a cron or `/schedule` routine — see **[cron.md](skills/desloper-flow/cron.md)**.

## Prerequisites

- Git push auth + PR creation (`gh` authenticated, or equivalent).
- A runnable, green `verifyCommands`.
- Browser optional (UI checks skip gracefully).

## License

[MIT](../../LICENSE).
