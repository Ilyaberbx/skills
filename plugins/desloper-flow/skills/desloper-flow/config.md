# DESLOPER CONFIG

desloper-flow is repo-agnostic. Everything repo-specific lives in **`.desloper/config.json`** at the root of the target repo. This file is COMMITTED (it rides in the PR like `state.json`).

## Schema

```json
{
  "baseBranch": "main",
  "workBranch": "deslope",
  "verifyCommands": ["pnpm verify"],
  "rulesDirs": [".claude/rules"],
  "neverTouch": [
    "**/migrations/**",
    "**/*.sql",
    ".env*",
    "**/*.config.*",
    "**/*lock*",
    "**/*.generated.*",
    "dist/**",
    "build/**"
  ],
  "maxSlices": 7,
  "maxFilesPerSlice": 50,
  "uiVerify": "none"
}
```

| Key | Meaning | Default |
| --- | --- | --- |
| `baseBranch` | Branch the run targets and watermarks against. | auto-detected default branch |
| `workBranch` | Single fixed branch desloper pushes its PR from. | `deslope` |
| `verifyCommands` | Ordered list of shell commands that MUST all exit 0 (the hard gate). | auto-detected (see below) |
| `rulesDirs` | Dirs of style/security/perf rules the agents must obey. | `[".claude/rules"]` |
| `neverTouch` | Globs desloper never edits (needs human eyes). | the list above |
| `maxSlices` | Hard cap on vertical slices per run. | `7` |
| `maxFilesPerSlice` | Hard cap on files edited per slice. | `50` |
| `uiVerify` | `playwright` / `none` — enables conditional, non-fatal browser checks for UI slices. | `none` |

## Cold-start auto-detection

When no `.desloper/config.json` exists, desloper writes one on the first run, detecting:

- **baseBranch** — `git symbolic-ref refs/remotes/origin/HEAD` (falls back to `main`, then `master`).
- **package manager / verifyCommands** — by lockfile:
  - `pnpm-lock.yaml` → `pnpm verify` (or `pnpm run check` / `pnpm test`, first script present in `package.json`).
  - `yarn.lock` → `yarn verify` / `yarn test`.
  - `package-lock.json` → `npm run verify` / `npm test`.
  - `Cargo.toml` → `cargo test`.
  - `go.mod` → `go build ./... && go test ./...`.
  - `Makefile` with a `check`/`verify`/`test` target → `make <target>`.
  - none of the above → leave `verifyCommands` empty and WARN in the run report that the hard gate is disabled until the human fills it in.

Always review the generated file and tune `verifyCommands` — it is the single source of truth that the change is good.

## Monorepo note

For a workspace repo, list one verify command per package, e.g.:

```json
"verifyCommands": ["pnpm --filter @acme/client verify", "pnpm --filter @acme/server verify"]
```

All listed commands must exit 0 or no PR is opened.
