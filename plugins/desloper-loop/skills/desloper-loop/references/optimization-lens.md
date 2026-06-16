# OPTIMIZATION LENS — Performance

Agent B's checklist. Two sub-lenses; the scope decides which fire. Sort findings by severity. Each finding: file:line, the waste, measured-or-reasoned impact, fix idea. Don't micro-optimize cold paths — chase real hot paths and obvious waste.

> If the host has a richer performance/profiling skill installed, run it and treat this as the floor.

## Sub-lens 1 — Client / UI heavy ops

- **Re-render storms** — work in render that should be memoized; unstable deps (new object/array/fn each render) feeding memo/effect hooks; missing list keys.
- **Oversized work on the main thread** — heavy compute (parsing, sorting big arrays, crypto, image work) blocking interaction. Move off-thread or memoize.
- **Layout thrash** — repeated forced reflow/measure in loops; animating non-compositor properties.
- **Bundle waste** — large eager imports that should be lazy/code-split; pulling a whole library for one helper.
- **Network waterfalls** — sequential fetches that could be parallel; missing cache/dedupe; refetching unchanged data.

## Sub-lens 2 — Server / data path

- **N+1 queries** — per-row queries inside a loop. Batch / join / `IN (...)`.
- **Missing cache** — pure, hot, idempotent reads recomputed every request. Cache them (in-memory, or a shared cache like Redis if the repo already uses one — e.g. an `ioredis`/cache wrapper). Cite the repo's existing cache util rather than inventing a new pattern.
- **Unbounded work** — loading whole tables into memory, no pagination, no limit.
- **Redundant IO** — same query/file/HTTP call repeated within a request; serial awaits that could be `Promise.all`.
- **Hot-loop allocation** — per-iteration allocation / regex compile / JSON parse that hoists out.
- **Chatty external calls** — no batching, no connection reuse, no backoff.

## Severity guide

- **critical** — user-visible jank or a query that falls over under load.
- **high** — clear waste on a hot path with a known fix.
- **medium** — measurable improvement, contained scope.
- **low** — speculative / cold path. (Desloper DEFERS low.)

Note: the tech names above (Redis/ioredis, React-style hooks) are EXAMPLES. Map each check to whatever stack the repo actually uses.
