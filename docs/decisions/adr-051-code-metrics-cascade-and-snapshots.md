# ADR-051: code metrics — the counting cascade and snapshot memory

> [Русская версия](../ru/decisions/adr-051-code-metrics-cascade-and-snapshots.md)

> **Status:** Accepted · **Date:** 2026-12-18
> **Essence:** `devst stats` counts code volumes on the ADR-028 cascade — a line state-machine everywhere, exact AST-derived comment ranges where a parser slot provides them, honest `t2`/`t0` labels and a slot-fallback counter instead of silent degradation — and stores snapshots in a separate SQLite journal (`metrics.db`), following the test-memory precedent. Vendor and generated code is excluded from "our code" but always shown on its own line (the author's explicit requirement).
> **Related:** [Feature 31](../features/31-code-metrics.md) (the implementation and the self-measurements) · [ADR-028](./adr-028-parser-cascade-t0-t1-t2.md) (the cascade the metrics reuse) · [ADR-048](./adr-048-test-memory-runs-verdicts-triage.md) (the journal-DB precedent)

## Context

No command could answer "how much code is in this repository and what is it made of": the git analytics aggregated only history deltas, file roles did not exist, and growth over time was invisible. The author set the scope as a full analytics milestone and closed the design forks in a recorded round: the T0+T2 cascade for precision, approximation plus an opt-in `--precise` for cohort history, exclude-but-show for vendor/generated, and the desktop dashboard inside the same feature.

## Options

### A. External engines (cloc/scc) as a dependency or a bundled binary

- Pros: "accurate out of the box".
- Cons: breaks the zero-runtime-dependencies invariant, complicates the SEA bundle, and the honesty labels would be foreign; the embedded cascade already outpaces it on speed for this use.

### B. T0 regexes only

- Pros: one engine, everywhere, fast.
- Cons: comment/complexity counts stay approximate even where an AST is available — against the author's explicit cascade decision.

## Decision

**The cascade, applied to metrics.** T0 line classification for every file; `exactCommentRanges` from the parser slots (TypeScript scanner trivia, Lezer `Comment` nodes, php-parser and luaparse comment arrays) where clean extraction exists; a failed slot falls back to T0 with a counted fallback, never silence. The file universe matches `analyze` (git ls-files). Snapshots live in `metrics.db` in the git state cache — an append-only journal, deliberately separate from the rebuildable graph index. Exclusion is structural: ours and excluded are counted in one pass into separate buckets, so the excluded numbers cannot be lost.

## Consequences

- One command answers composition, growth, quality and age; the same aggregates reach agents (MCP) and the desktop.
- Exact comments in the eight slotted languages; `vue` stays honestly approximate (SFC composite).
- `--precise` samples history via `ls-tree` + `cat-file --batch` — minutes are possible on big repositories, and the output says so.
- Default cohort survival is volume-based (net adds−dels), labeled as such; line-level survival is sampling-only by design.
