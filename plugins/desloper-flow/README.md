# desloper-flow

A repo janitor that works the night shift. While you sleep it reads what changed, cleans up the mess, closes security holes, and leaves one PR on your desk for the morning.

```
/plugin marketplace add Ilyaberbx/skills
/plugin install desloper-flow@skills
```

## How a night goes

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
   (4) do the work    one piece per worktree, test first, never break main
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

It runs the show and farms the actual digging and fixing out to smaller helper agents. It only rolls up its own sleeves when a helper gets stuck.

## It brings its own brain

The look-around, plan, and fix steps lean on four checklists bundled right here in [`skills/desloper-flow/references/`](skills/desloper-flow/references), so nothing else needs to be installed. If you already have something sharper on hand (a real code-review, security-review, or TDD skill), desloper reaches for that instead and treats the bundled checklist as the floor.

## Point it at your repo

The repo-specific knobs live in `.desloper/config.json` at the target repo's root. Run it once and it writes the file for you, guessing good defaults from your lockfiles and branches. Full schema: [config.md](skills/desloper-flow/config.md).

The knobs: `baseBranch`, `workBranch`, `verifyCommands` (the gate that has to go green), `rulesDirs`, `neverTouch`, how many slices it's allowed per night, and whether to bother with browser checks.

## What it leaves behind

Two small files ride along in the PR (they are not gitignored):

- `.desloper/state.json` keeps the watermark, so the next run only looks at what's new. It only lands on your base branch once you merge.
- `.desloper/runs/<date>/` holds that night's plan and notes, in case you want to see its reasoning. It keeps the last three.

## Run it every night

Wire `/desloper-flow` to a cron or `/schedule` routine. See [cron.md](skills/desloper-flow/cron.md).

## What it needs

- Git push access plus a way to open PRs (`gh` logged in, or similar).
- A verify command that runs and goes green when the code is healthy.
- A browser, optionally. UI checks step aside when there isn't one.

## License

[MIT](../../LICENSE).
