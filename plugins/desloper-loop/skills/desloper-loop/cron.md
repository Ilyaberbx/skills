# DESLOPER CRON

The skill is trigger-agnostic. This is the trigger. Fire `/desloper-loop` once a night.

## Schedule (DST-aware, preferred)

Use a `/schedule` cloud agent (routine):

- prompt: `/desloper-loop`
- cron: `0 6 * * *`
- timezone: your local IANA zone (e.g. `Europe/Paris`) ← tracks DST automatically, always true 06:00 local

```
/schedule create
  name: desloper-nightly
  prompt: /desloper-loop
  cron: 0 6 * * *
  tz: Europe/Paris
```

## Fallback (raw UTC cron, no TZ field)

If the runner takes raw UTC only, pin the current season and document the drift:

- `0 4 * * *` UTC = 06:00 CEST (summer, UTC+2).
- WARNING: in winter (UTC+1) this fires 05:00 local. Re-pin at the DST switch, or accept ±1h drift. A 6am refactor at 5am hardly matters.

Pick whatever offset matches your zone; the skill does not care what time it runs.

## What the trigger does

Nothing but invoke `/desloper-loop` on a fresh checkout. NO guard logic here — all guards (branch-exists, watermark-equal, cold-vs-incremental) live in the skill. The trigger stays dumb.

## Server prereqs

- Fresh `git clone` + dependency install each run (use the repo's package manager — pnpm/npm/yarn/cargo/go, etc.).
- Git auth to push the work branch + open a PR (`gh` authenticated, or equivalent).
- The commands in `config.verifyCommands` are runnable in the environment (the hard gate).
- A browser is OPTIONAL — UI verification downgrades gracefully if absent (and only runs at all when `config.uiVerify` is enabled).
