# ADR-048: test memory — runs as data, human-only verdicts, triage

> [Русская версия](../ru/decisions/adr-048-test-memory-runs-verdicts-triage.md)

> **Status:** Accepted · **Date:** 2026-12-09 (implemented 2026-12)
> **Essence:** every test run is recorded as data: a `test.run` event in the append-only state journal (with the commit in the payload) and per-test outcomes in a SQLite journal-DB (`tests.db` in the git state cache). Diagnosing a red suite is a query — the regression window, the tasks behind it, suspects ranked by blast radius — not a reproduction ritual; flakiness verdicts are reserved to a human.
> **Related:** [Feature 28](../features/28-test-memory.md) (the implementation) · [ADR-049](./adr-049-test-wire.md) (connecting stacks in one command) · the git-native state journal (ADR-038, summary pending port) that carries the record

## Context

"Commit 545231, such time, the tests went red" existed nowhere: run results lived in terminal scrollback and vanished. The next session re-derived everything from scratch, flaky tests were re-litigated by feel, and nobody could answer "was the suite green at commit C" without checking out.

## Decision

- Record, don't reconstruct: the harness records runs automatically (`pnpm test` becomes a recording wrapper; a hook picks up foreign JUnit reports); outcomes are per-test, keyed by commit.
- Red-diagnosis is a query: the last-green → first-red window with the tasks and sessions of that window, suspects = window files × blast radius from the code graph, and a targeted re-run.
- The honesty boundary is the feature: `real | flaky | expected` verdicts are set only by a human; the machine may suggest and never un-fails a test by itself.
- Retention by knowledge density: old greens fold into monthly aggregates; failures and verdicts stay forever.

## Consequences

- "Was it green at C" is answerable in seconds; flakiness is evidence-based.
- The suite-green fact feeds the proof-carrying canon and the session brief; reminders fire on unwired stacks.
- The record is only as good as the wiring: stacks that are not connected are loudly reminded (`test wire`, ADR-049).
