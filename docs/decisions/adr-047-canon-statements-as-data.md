# ADR-047: the proof-carrying canon — statements as data, facts, ratification

> [Русская версия](../ru/decisions/adr-047-canon-statements-as-data.md)

> **Status:** Accepted · **Date:** 2026-12-15 (implemented 2026-12)
> **Essence:** the project canon's invariant statements become data with evidence: machine-checkable probes (facts), human ratification anchored by a sha256 hash of the statement text, and author axioms. `devst docs verify` reports coverage honestly — proved / ratified / axiom / sorry / failed — and a project-wide honesty mode decides whether gates warn or block.
> **Related:** [Feature 27](../features/27-proof-carrying-canon.md) (the implementation) · [Feature 14](../features/14-spec-items-as-data.md) (the human-verification machinery this mirrors) · the generated-canon pattern ([ADR-030](./adr-030-architecture-roles-and-boundaries-as-data.md))

## Context

Invariant knowledge lived in prose: "the core is pure", "zero dependencies", "docs and stdout agree". Prose decays silently — nothing fails when it stops being true, and nothing distinguishes a checked fact from a wish. The task-registry work had already made spec items machine-checkable data; the canon needed the same treatment one level up.

## Decision

- Statements live in `docs/invariants.md` under a dedicated section; each carries an id and a status.
- Machine probes are real checks executed on demand (`devst facts`): purity, dependencies, version sync, strictness, glossary sync, map freshness, log budget, locale coverage.
- A human ratifies with a level and an actor; the statement text is hashed, so post-hoc edits make the mark loudly stale. Axioms record author decrees verbatim.
- Coverage is honest: `sorry` is visible debt, `failed` is a broken promise — and the mode (`docsHonesty`: advisory / machine / judgment) decides how hard the gates push.

## Consequences

- "Is X still true?" is a command, not an archaeology dig; CI and the session brief carry the coverage counter.
- The canon cannot be silently rewritten — the hash makes drift loud.
- Statements the code cannot evidence remain `sorry`, visibly.
