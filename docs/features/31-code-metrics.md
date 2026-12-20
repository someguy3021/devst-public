# Feature 31: code metrics

> [Русская версия](../ru/features/31-code-metrics.md)

> **Status:** Implemented (miles M0–M5; spec items await human verification) · **Updated:** 2026-12-18
> **Essence:** `devst stats` answers "what is in this repository, how much of it, what is it made of, how did it grow, where is it heavy and risky" — volumes by file role and format, growth from git history, complexity and duplication, code cohorts with a survival curve, snapshot memory with a diff — in one command, from the same parser cascade as the code graph, with honest precision labels on every number.
> **Key facts:**
> - File roles are first-class: logic / test / types / config / docs / generated; volumes are reported per role and per format (25+ formats, four families), with a code / comment / blank split.
> - Counting rides the ADR-028 cascade: exact AST-derived comment ranges where a parser slot exists (TypeScript scanner trivia, Lezer `Comment` nodes, php-parser, luaparse), a line state-machine everywhere else — and the output labels each file `t2` (exact) or `t0` (approx), with a slot-fallback counter instead of silent degradation.
> - "Exclude but show" (the author's explicit requirement): vendor, generated and configured-out code never inflates "our code" — it is always printed on its own line with per-source counters (ignore / health-exclude / generated).
> - Dynamics from the same numstat log in one git call: cumulative monthly growth with a logic/tests split, velocity, per-author totals, co-change coupling (wide commits >50 files are skipped, honestly counted).
> - Quality: complexity tops (AST branch/function counts where a slot exists, keyword heuristics elsewhere) and duplicate clusters — normalized 6-line shingles with confidence levels (high = 3+ files, medium = 2, low = same file).
> - Cohorts by birth quarter with a survival ratio; `--precise` re-counts lines exactly at sampled commits via `git ls-tree` + `cat-file --batch` (18 samples in ~5 s on devst itself).
> - Snapshot memory: `stats save|list|diff` into a SQLite journal (WAL, append-only — the same pattern as test memory), diff by role and by per-file movement.
> - Served everywhere: human output, `--json` with a `_meta` envelope, MCP tools `get_code_stats` / `get_repo_trends`, an MD/CSV report (`stats report --out F`), and a metrics card in the desktop "Code" panel; output in all three interface languages.
> **Related:** [Feature 10](./10-code-intelligence-clean-room.md) (the cascade and gitstats this builds on) · [ADR-051](../decisions/adr-051-code-metrics-cascade-and-snapshots.md) (the decision) · [ADR-028](../decisions/adr-028-parser-cascade-t0-t1-t2.md) (the cascade pattern) · [Feature 28](./28-test-memory.md) (the journal-DB precedent)

## Measured on devst itself

Running `devst stats` against the development repository (751 files, v0.14.0,
Windows, snapshot of 2026-12-20): **1.1 s** for the snapshot — 108,963 lines of
own code in 751 files, test-to-code 0.41, engine mix 371 exact / 489 approx,
excluded-but-shown 286,004 lines. `stats trend` 0.7 s, `stats couple` 0.8 s,
`stats quality` 1.3 s, `stats cohorts` 1.2 s, `--precise` 4.8 s for 18
line-exact samples.
The cohorts say the code born in Q3-2026 is 79% alive, Q4-2026 — 99%. The
duplicate clusters caught a real four-file copy-paste in devst's own source on
the first run (and the run also caught a fresh bug of the feature itself: a
SQLite reserved word as a column name — fixed the same day).

## Scenarios

1. **"What do we even have?"** — `devst stats` once: roles, formats, ratios, top files, excluded-on-a-separate-line. No `analyze` needed; the T0 path works out of the box.
2. **A weekly ritual** — `devst stats save` after each session; a month later `devst stats diff A B` shows what grew and what died, per role and per file.
3. **An agent's question** — `get_code_stats` / `get_repo_trends` over MCP return the same aggregates as typed JSON, freshness included.
4. **A report for humans** — `devst stats report --out metrics.md` writes a markdown digest (roles table, formats, growth list, excluded section, ratios); `--format csv` feeds a spreadsheet.

## Non-goals

- Test coverage is a different feature (`devst coverage`, Istanbul normalization); metrics report the test *ratio*, not coverage.
- No external engines (cloc/scc/tokei): zero runtime dependencies, the cascade is the engine.
- Line-level (not file-level) cohort survival without sampling is future work; the default survival is volume-based and labeled as such.
