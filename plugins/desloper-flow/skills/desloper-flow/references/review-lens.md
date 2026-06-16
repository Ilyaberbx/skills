# REVIEW LENS — Codebase Consistency

Agent A's checklist. Hunt for duplication, bloat, and architecture drift over the scope set. Sort every finding by severity (critical / high / medium / low). Each finding: file:line, what's wrong, why it matters, fix idea.

> If the host has a richer code-review or architecture skill installed, run it and treat this as the floor.

## 1. Duplication (DRY)

- **Copy-paste blocks** — same logic in 2+ places. Extract a shared function/hook/util.
- **Parallel structures** — near-identical functions differing by a constant or a type. Parameterize.
- **Reinvented helpers** — a local helper that duplicates something already in the repo's `shared/` / `utils/` / `lib/`. Before proposing a NEW util, grep for an existing one (`format*`, `truncate*`, `parse*`, etc.). Reuse beats rewrite.
- **Duplicated constants / magic values** — same literal scattered around. Hoist to a named constant.

## 2. Bloat & shape

- **Fat functions/components/services** — long imperative bodies doing many things. Split by responsibility.
- **Deep nesting** — replace nested conditionals with guard clauses (early return).
- **Complex inline conditions** — extract multi-predicate booleans into named explaining variables that read like a sentence.
- **Dead code** — unused exports, unreachable branches, commented-out blocks.
- **Redundant comments** — comments restating the code. Delete; let names carry meaning.

## 3. Consistency with repo rules

- Read every dir in `config.rulesDirs` plus any nested `.claude/rules/` in scope. Flag violations.
- Match the surrounding code's naming, file layout, and idioms. A change that's locally clever but globally inconsistent is a finding.
- Public surface drift: if a module's exports/routes/owned tables changed, its context doc (`MODULE.md`/`README.md`) must match. Stale context doc = finding.

## 4. Fowler refactoring catalog as default toolkit

Ask "why wasn't this refactoring applied?" — silence is a finding. Common ones: Extract Function, Replace Nested Conditional with Guard Clauses, Introduce Explaining Variable, Remove Dead Code, Inline Variable, Replace Magic Literal with Named Constant, Move Function.

## Severity guide

- **critical** — duplication/abstraction failure that's actively causing bugs or blocking other work.
- **high** — clear DRY/architecture violation a reviewer would block a PR on.
- **medium** — real cleanup with bounded blast radius.
- **low** — cosmetic / taste. (Desloper DEFERS low — list, don't fix.)
