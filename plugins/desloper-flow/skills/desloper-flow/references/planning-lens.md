# PLANNING LENS — PRD → Slices → TDD

How Phase 2 turns three reports into executable units, and how Phase 3 executes them. Self-contained; no external PRD/issue/TDD skill required.

> If the host has richer PRD / issue-breakdown / TDD skills installed, prefer them and use this as the structure floor.

## Step 1 — PRD.md (severity-ranked digest)

Merge the three explore reports into one `.desloper/runs/<date>/PRD.md`:

- One section per axis (Consistency / Optimization / Security).
- Within each, list findings sorted critical → high → medium → low.
- Dedupe: the same file:line surfaced by two agents = one entry, highest severity wins.
- Apply the SEVERITY FLOOR: critical+high+medium are in scope; low goes to a "Deferred backlog" list (never fixed this run).

## Step 2 — Vertical slices

Split the in-scope findings into **vertical slices**. A good slice:

- Is **one TDD-able unit** — a single coherent change you can prove with a test or guard under a green suite.
- Has a **disjoint file scope** where possible (lets slices run in parallel worktrees).
- Respects the caps: ≤ `config.maxFilesPerSlice` files; ≤ `config.maxSlices` slices total. Over cap → keep top-severity slices, defer the rest to PR notes.
- Touches NO `config.neverTouch` path.

Each `slices/NN-<slug>.md` declares:

```
title:      <imperative, what it does>
severity:   critical | high | medium
problem:    <the finding, 1–3 lines>
fix plan:   <the change, concrete>
file scope: <explicit list of files this slice edits>
type:       behavioral | security | refactor
```

`type` drives the execution method (below).

## Step 3 — Execution method (Phase 3)

**behavioral / security slice → TDD red→green→refactor:**
1. RED — write a failing test that proves the bug/hole exists (or pins the new behavior). Confirm it fails for the right reason.
2. GREEN — minimal change to make it pass. No gold-plating.
3. REFACTOR — clean up under green (apply the review-lens toolkit). Tests stay green.

**pure refactor slice → refactor under the existing green suite:**
- No new red test. The existing tests are the safety net.
- If there's no coverage at all for the touched code, add a characterization test FIRST (pin current behavior), then refactor. Behavior must not change.

Iteration cap per slice: 2 review→execute loops with the executor; still red → orchestrator finishes it himself. No admitted slice gets dropped.

## Anti-patterns

- Horizontal slices ("all the tests", then "all the code") — forbidden; slice vertically.
- Slices with overlapping file scope running in parallel — serialize them.
- Refactor slices that quietly change behavior — that's a behavioral slice; needs a test.
- Fixing `low` findings — don't; they're deferred backlog.
