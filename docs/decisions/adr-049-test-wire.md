# ADR-049: test wire — connecting a test stack to memory in one command

> [Русская версия](../ru/decisions/adr-049-test-wire.md)

> **Status:** Accepted · **Date:** 2026-12-17 (implemented 2026-12)
> **Essence:** `devst test wire` connects a project's test stack to test memory in one idempotent command: detect the stack (pytest, vitest, jest, Go, cargo), apply the minimal report + recording wiring with `.bak-devst` backups, and report an honest status — `wired | unwired | manual | unsupported` — instead of pretending.
> **Related:** [Feature 28](../features/28-test-memory.md) (the memory being wired) · [ADR-048](./adr-048-test-memory-runs-verdicts-triage.md) (the recording it enables)

## Context

Test memory (ADR-048) records runs automatically — but only if the stack produces a parsable report and the harness wrapper is in place. Each stack needs a slightly different nudge: a junitxml flag in pytest's addopts and a session-finish plugin; a reporter wrapper script and an npm-script swap for vitest/jest; `go test -json` wrapping; nextest-json for cargo. Hand-wiring per project is exactly the kind of chore nobody does twice the same way.

## Decision

- One command does the whole nudge per stack, idempotently, with backups — safe to re-run.
- Parsers for junit, go-json and nextest-json ship inside devst (zero dependencies), with content sniffing and a `--format` override.
- Honesty statuses: `wired` (report + recording), `unwired` (tests exist, no per-test record — loudly reminded), `manual` (junit output configured, no recording), `unsupported` (said plainly, with the reason).
- A PostToolUse pickup records a fresh JUnit it sees even from unwired runs.

## Consequences

- Recording stops being a per-project art project; `wire --check` verifies the state.
- Stacks outside the five stay honestly unsupported until a real need appears.
