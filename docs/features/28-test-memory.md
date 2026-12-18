# Feature 28: test memory

> [Русская версия](../ru/features/28-test-memory.md)

> **Status:** Implemented (M0–M3; spec items verified by the author) · **Updated:** 2026-12-18
> **Essence:** test runs become data instead of scrollback. Every run lands in an append-only journal (`test.run`, with the commit in the payload) and per-test outcomes in a SQLite journal-DB (`tests.db` in the git state cache): file, name, outcome red/green/skip, run, commit, duration, message. Diagnosing a red suite becomes a query, not a reproduction ritual.
> **Key facts:**
> - `devst test triage` — the regression window: last green commit → first red, the tasks and sessions of that window, suspects ranked by the window's files × blast radius, and a targeted re-run command instead of a stash-and-hope run.
> - `test at --commit C` answers "was this suite green at C" without checking out; `test history <file> [name]` traces one test's life; `test flaky` ranks the biggest green↔red swings.
> - Verdicts (`real | flaky | expected`) are set **only by a human** — the machine may suggest after ≥2 swings and never crosses a test off by itself.
> - Retention with a memory policy: green/skip outcomes older than `tests.greenDays` fold into monthly aggregates; failures, verdicts and runs stay forever ("old" means volume, not lost knowledge).
> - `devst test wire` connects pytest, vitest, jest, Go and cargo in one idempotent step (report wiring + per-test recording, backups `.bak-devst`); unwired stacks are reminded loudly, and a JUnit pickup hook records even unwired runs it sees.
> - Wired into the loop: `pnpm test` records by itself (script-swap), the journal feeds the canon predicate "suite green at head", reminders and the desktop; served via MCP as part of the registry surface.
> **Related:** [ADR-048](../decisions/adr-048-test-memory-runs-verdicts-triage.md) · [ADR-049](../decisions/adr-049-test-wire.md) (one-command stack wiring) · [Feature 14](./14-spec-items-as-data.md) (the human verification the verdicts go through) · [Feature 31](./31-code-metrics.md) (the sibling journal-DB pattern)

## Scenarios

1. **Red suite on a Friday.** `devst test triage` — the window says which commits, which tasks, which files are suspects (hot × blast) → a targeted run, not a repo-wide reroll.
2. **"It passed yesterday!"** — `test at --commit <yesterday>` proves or disproves in seconds; `test flaky` shows whether this test swings.
3. **A human looks at a swinging test once** — `test verdict <file> <name> flaky --note "timing"` — and the machine stops treating it as a regression.
4. **A year of runs, a small database** — `test compact` folds old greens into aggregates; the reds and the verdicts remain queryable forever.

## Non-goals

- No test runner of its own: devst records and reasons, the stack runs the tests.
- Machine-set verdicts are forbidden by design — the honesty boundary is the feature.
