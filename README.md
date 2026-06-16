# skills

Reusable [Claude Code](https://claude.com/claude-code) skills, packaged as an installable **plugin marketplace**. Add the marketplace once, then install any skill from it.

## What's inside

| Skill | What it does |
| --- | --- |
| [`desloper-flow`](plugins/desloper-flow) | Stateful nightly orchestrator — sweeps changes, finds duplication + perf + security gaps, fixes them via TDD in isolated worktrees, verifies, and opens one PR for you to merge in the morning. |

*More skills coming — the repo is structured to grow.*

## Install

In any Claude Code session:

```
/plugin marketplace add Ilyaberbx/skills
/plugin install desloper-flow@skills
```

- The first command registers this repo as a marketplace named `skills`.
- The second installs the `desloper-flow` plugin from it.

Prefer a menu? Run `/plugin`, pick **Browse marketplaces → skills**, and install from there.

> You can also point at a local checkout instead of GitHub:
> `/plugin marketplace add /path/to/skills`

## Configure (desloper-flow)

desloper-flow is repo-agnostic. Drop a `.desloper/config.json` at the root of the repo you want it to maintain — or let it auto-detect sane defaults on the first run and write the file for you to tune.

See **[config.md](plugins/desloper-flow/skills/desloper-flow/config.md)** for the full schema and auto-detection rules. The one field always worth checking is `verifyCommands` — it's the hard gate that decides whether a PR opens.

## Run it

- **Manually:** `/desloper-flow` in a session on the target repo.
- **Nightly:** wire it to a cron / `/schedule` routine — see **[cron.md](plugins/desloper-flow/skills/desloper-flow/cron.md)**.

## Prerequisites (desloper-flow)

- Git push auth on the target repo and a way to open PRs (`gh` authenticated, or equivalent).
- A green verify command (`config.verifyCommands`) the environment can run.
- A browser is optional — UI checks downgrade gracefully when one isn't reachable.

## Updating & uninstalling

```
/plugin marketplace update skills     # pull the latest skills
/plugin uninstall desloper-flow@skills
/plugin marketplace remove skills
```

## Contributing a new skill

1. Add `plugins/<your-skill>/` following the [Claude Code plugin layout](https://docs.claude.com/en/docs/claude-code/plugins) — a `.claude-plugin/plugin.json` plus `skills/<your-skill>/SKILL.md`.
2. Add an entry to [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) pointing at `./plugins/<your-skill>`.
3. Open a PR.

## License

[MIT](LICENSE).
