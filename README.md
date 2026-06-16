# skills

Small, reusable [Claude Code](https://claude.com/claude-code) skills, bundled as a plugin marketplace you can install in one line. Add it once, then pull in whatever you need.

## What's in here

| Skill | What it's for |
| --- | --- |
| [`desloper-loop`](plugins/desloper-loop) | A repo janitor that works the night shift. It reads what changed, hunts for duplication, slow code, and security holes, fixes them with tests, and leaves a single PR on your desk for the morning. |

More on the way. The repo is laid out so adding the next one is easy.

## The night shift, step by step

desloper-loop runs once a night and walks the same path every time:

```
   you're asleep
        |
   (1) wake up, check the repo ----> nothing new, or a PR is already open?
        |                                       |
        | there's work to do                    '--> shrug, go back to sleep
        v
   (2) look around    read the diff from three angles:
        |             messy code, slow code, unsafe code
        v
   (3) make a plan    rank by how bad it is, cut it into small testable pieces
        |
        v
   (4) do the work    one piece at a time, write the test first, never break main
        |
        v
   (5) check it       run your verify command. still red? bin the work, ship nothing
        |
        v
   one PR, waiting for you in the morning
        |
        v
   you merge  ----> tomorrow night it picks up right where it left off
```

If something smells wrong it backs out early and quietly. It would rather do nothing than hand you a broken branch.

## Install

In any Claude Code session:

```
/plugin marketplace add Ilyaberbx/skills
/plugin install desloper-loop@skills
```

The first line registers this repo as a marketplace called `skills`. The second installs the skill. Prefer clicking? Run `/plugin`, open **Browse marketplaces > skills**, and install from there.

Working from a local clone instead of GitHub? Point it at the folder:

```
/plugin marketplace add /path/to/skills
```

## Set up desloper-loop

It works on any repo. Drop a `.desloper/config.json` at the root of the repo you want it to look after, or just run it once and let it write sensible defaults for you to tweak later.

The full schema lives in [config.md](plugins/desloper-loop/skills/desloper-loop/config.md). The one setting worth a second look is `verifyCommands`, the check that has to pass green before any PR goes out.

## Run it

- By hand: `/desloper-loop` in a session on the target repo.
- Every night: hook it to a cron or `/schedule` routine. See [cron.md](plugins/desloper-loop/skills/desloper-loop/cron.md).

## Before you wire it to a cron

- Git push access on the repo, plus a way to open PRs (`gh` logged in, or similar).
- A verify command the machine can actually run, that passes when the code is good.
- A browser is nice but optional. UI checks skip themselves when there isn't one.

## Update or remove

```
/plugin marketplace update skills      # grab the latest
/plugin uninstall desloper-loop@skills
/plugin marketplace remove skills
```

## Add your own skill

1. Make a `plugins/<your-skill>/` folder with a `.claude-plugin/plugin.json` and a `skills/<your-skill>/SKILL.md`, the standard [plugin layout](https://docs.claude.com/en/docs/claude-code/plugins).
2. Add one entry to [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json) pointing at it.
3. Open a PR.

## License

[MIT](LICENSE).
