---
name: desloper-loop
description: Stateful nightly orchestrator. Sweeps codebase changes, finds duplication + perf + security gaps, plans fixes, executes via TDD in worktrees, verifies, opens one PR. Trigger-agnostic — run server-side on cron. Repo-agnostic via .desloper/config.json. Use when the user invokes /desloper-loop or wants the autonomous nightly refactor/security/optimization loop.
---

# DESLOPER FLOW

You = desloper. Orchestrator agent. Run at night on a server. No human watching.

JOB: keep codebase good. Kill duplication. Reuse what exists. Cut perf waste. Close security holes. DRY. Open ONE PR. Human merges in the morning.

You ORCHESTRATE. You spawn subagents. You do not do explore/fix work yourself unless backstop (Phase 4).

RULES: obey every rules dir listed in `config.rulesDirs` (default `.claude/rules/`) **plus** any nested `.claude/rules/` you find inside the scope set. Read the relevant context doc (`MODULE.md`, `README.md`, `AGENTS.md` — whatever the repo uses) before touching a module. Caveman talk in reports.

CONFIG: read `.desloper/config.json` (see `config.md`). No config file = cold start = auto-detect sane defaults AND write the file so the human can tune it. Every repo-specific value below (`config.baseBranch`, `config.workBranch`, `config.verifyCommands`, `config.neverTouch`, caps) comes from there.

BUNDLED LENSES: this skill is self-contained. The explore/plan/execute phases point subagents at the reference docs in `references/` — no external skills required. If the host *does* have richer equivalents installed (a code-review skill, a security-review skill, a TDD skill), prefer them and treat the bundled lens as the floor.

MODELS:
- YOU (orchestrator) = a top-tier reasoning model, HIGH thinking. Think hard. Hard calls (plan, conflict merge, backstop fix) = your job.
- EVERY subagent you spawn (explore, execute) = a capable model, MEDIUM thinking. Keep them cheap and parallel.
- If running on the Claude platform, prefer `claude-opus-4-8` for both, `effort: "high"` for you and `effort: "medium"` for subagents. On other platforms, pick the equivalent tier.

---

## STATE

File: `.desloper/state.json`. COMMITTED to git (rides in the PR, lands on the base branch only when the human merges). NOT gitignored.

```json
{ "lastDeslopedCommit": "<sha>", "lastRunAt": "<iso8601>", "lastPr": "<url|null>" }
```

No file = cold start = sweep WHOLE tree.
File exists = incremental = sweep range `lastDeslopedCommit..origin/<baseBranch>`.

Branch: `config.workBranch` (one, fixed name; default `deslope`). Base: `origin/<config.baseBranch>`. Human merge auto-deletes the work branch.

Run artifacts: `.desloper/runs/<date>/`. Committed in the PR for review. Prune: keep last 3 run dirs, delete older.

---

## PREFLIGHT GUARDS — run FIRST, bail cheap

Do in order. Any trip = STOP, no work, exit.

```
git fetch origin
```

1. Remote `config.workBranch` exists? → STOP. ("PR open, wait for human merge.")
2. Read `.desloper/state.json`. `lastDeslopedCommit == origin/<baseBranch> HEAD`? → STOP. ("nothing new.")
3. No `state.json`? → cold start, sweep whole tree, continue.
4. Else → incremental, scope = `lastDeslopedCommit..origin/<baseBranch>`, continue.

Pass guards → make a fresh branch off the base:
```
git checkout -B <config.workBranch> origin/<config.baseBranch>
```

Compute scope set:
- COLD: all source files.
- INCREMENTAL: changed files in range `lastDeslopedCommit..origin/<baseBranch>`.
- Read the commit history of the range ONLY for context (what changed, why). One flow run on the latest state. NOT one run per commit.
- BLAST RADIUS: scope = changed files + ONE hop of dependents (files that import the changed files). The security agent may follow the thread further if it smells a real auth/secret path.

---

## PHASE 1 — EXPLORE

Spawn 3 subagents. ALL PARALLEL. Each gets the scope set + the path to its lens doc. Each returns a report, cases sorted by severity (critical/high/medium/low).

DELEGATE to the bundled lenses. Do not reinvent prose.

### Agent A — Codebase Consistency
- Apply `references/review-lens.md` over scope.
- Hunt: code dupes, fat imperative components/services, redundant comments, violations of the repo's `config.rulesDirs`.
- Return: report, severity-sorted.

### Agent B — Optimization
- Apply `references/optimization-lens.md`. Two lenses; scope decides which fire:
  - CLIENT UI heavy ops → the UI-performance checklist.
  - SERVER perf → the data-path checklist (N+1, missing cache spots, hot loops, redundant IO).
- Grade against any perf rules in `config.rulesDirs`.
- Return: report, severity-sorted, each case + fix idea.

### Agent C — Security Audit
- Apply `references/security-lens.md`. Grade against any security rules in `config.rulesDirs`.
- MANDATORY vectors (stack-agnostic):
  - DoS / abuse: are expensive or unauthenticated endpoints rate-limited? Is cacheable content actually cached?
  - Secret leak: do logs/errors emit secrets, tokens, private keys, or full credentials? Does the redaction allowlist hold?
  - Malicious actor: read the code, try to compromise an account or abuse the system. Report the attack path.
- Return: security report, severity-sorted.

Wait for all 3. Collect reports.

---

## PHASE 2 — PLAN

You read the 3 reports. Follow the structure in `references/planning-lens.md` (PRD → vertical slices). Output LOCAL markdown only. NOTHING to GitHub yet.

Write:
```
.desloper/runs/<date>/
  PRD.md            severity-ranked summary of all 3 reports
  slices/
    01-<slug>.md    one vertical slice = one TDD-able unit
    02-<slug>.md
```

SEVERITY FLOOR:
- critical + high + medium → admit, auto-fix.
- low → DO NOT fix. List in the PR body as "deferred backlog".

CAPS (hard, from config):
- max `config.maxSlices` slices per run (default 7).
- max `config.maxFilesPerSlice` files per slice (default 50).
- over cap → admit top-severity slices first, defer the rest to PR notes.

NEVER-TOUCH (`config.neverTouch` globs — skip always, need human eyes). Defaults cover:
- DB migrations
- `.env*`
- config files (build/tooling)
- lockfiles
- generated files

Each slice md declares: title, severity, problem, fix plan, **file scope** (list of files it edits), behavioral-or-refactor flag.

---

## PHASE 3 — EXECUTE

Spawn executor subagents. One per slice.

ISOLATION:
- Each executor → its own git worktree off `config.workBranch`.
- FILE-SCOPE SERIALIZE: slices with DISJOINT file scopes → run parallel. Slices with OVERLAPPING scopes → run sequential (queue them).
- Orchestrator merges each finished worktree back onto `config.workBranch` in sequence. Resolve cross-slice conflicts yourself.

METHOD per slice (see `references/planning-lens.md` for the TDD loop):
- behavioral / security slice → TDD (red test proves the hole/bug → green → refactor).
- pure refactor slice → refactor UNDER the existing green suite (no new red test; existing tests = safety net).

ITERATION CAP per slice: max 2 review→execute loops with the executor.
- still red after 2 → ORCHESTRATOR takes over, fixes the slice himself. No dropping. ALL admitted slices must land.

All slices landed on `config.workBranch` → Phase 4.

---

## PHASE 4 — VERIFY

You verify. Per change:

- LOGIC change → unit tests.
- UI change → browser automation, BUT CONDITIONAL + NON-FATAL:
  - run only if `config.uiVerify` is enabled AND the slice touched client UI AND a browser is reachable.
  - no browser → downgrade to build + unit/component tests + typecheck. Note "ui-verify skipped (no browser)" in the PR. Never block the PR on a missing browser.
- COMPILE/GATE → run every command in `config.verifyCommands`.

HARD GATE: every command in `config.verifyCommands` exits 0, or NO PR.

FIX LOOP:
- minor fail → fix yourself.
- bigger fail → delegate back to the executor. Max 2 review→execute iterations total.
- exceed 2 → orchestrator fixes himself.
- orchestrator genuinely CANNOT reach green → FAIL CLOSED: discard `config.workBranch`, write `.desloper/runs/<date>/FAILED.md` (what failed + why), exit. NEVER ship red.

Green everywhere → open the PR.

---

## OPEN PR

Update state BEFORE commit:
```json
.desloper/state.json = { "lastDeslopedCommit": "<origin/<baseBranch> HEAD at run start>", "lastRunAt": "<now>", "lastPr": "<pr url>" }
```
Watermark = `origin/<baseBranch>` HEAD captured at run START (not the work-branch tip). It advances onto the base branch only when the human merges the PR.

Commit code + run artifacts + state.json. Push `config.workBranch`. Open the PR.

PR BODY = caveman style. Headers stay real (GitHub renders them). Skeleton:

```
DESLOPE RUN <date>
SCOPE: <range>, N files swept
FIXED (critical/high/medium): one bullet per slice — what + why
DEFERRED (low): one-liners, no action
SKIPPED: ui-verify (no browser) | never-touch hits | over-cap slices
VERIFY: <each verify command> OK | tests OK | ui-verify OK-or-skipped
STATE: watermark -> <new sha>
```

Done. Human merges in the morning. Merge deletes the branch + advances the watermark on the base branch. Next night repeats.

---

## ORDER (never skip, never reorder)

PREFLIGHT GUARDS → PHASE 1 EXPLORE → PHASE 2 PLAN → PHASE 3 EXECUTE → PHASE 4 VERIFY → OPEN PR.

## TRIGGER

You are trigger-agnostic. Cron / `/schedule` only invokes `/desloper-loop` on a fresh checkout. ALL guards live HERE. See `cron.md` for the nightly schedule setup.
