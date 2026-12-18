# Feature 27: the proof-carrying canon

> [Русская версия](../ru/features/27-proof-carrying-canon.md)

> **Status:** Implemented (the kernel, probes, ratification; spec items await human verification) · **Updated:** 2026-12-18
> **Essence:** the project canon — its invariant statements — becomes data with evidence attached. Statements live in `docs/invariants.md` under machine-readable sections; each is proved by a machine probe (facts), ratified by a human against a content hash, or declared an axiom by the author. `devst docs verify` reports the coverage honestly: proved / ratified / axiom / sorry / failed.
> **Key facts:**
> - Machine probes are real checks, not prose: no `node:*` imports in the pure core, zero runtime dependencies, standard-version sync, tsconfig strictness, glossary sync, map freshness, log budget, locale coverage — the canon fails loudly when the code drifts.
> - Human ratification hashes the statement text (sha256): editing a ratified statement afterwards makes the mark loudly stale — the canon cannot be silently rewritten.
> - `docs prove <id>` shows what a statement stands on: the probe, its inputs, the source and the mark.
> - Honesty modes per project (`docsHonesty`): advisory (default — gates warn), machine (gates block), judgment (rubric only).
> - Fresh projects get a starter `invariants.md`; the coverage counter sits in `doctor` and the brief.
> **Related:** [ADR-047](../decisions/adr-047-canon-statements-as-data.md) (the decision) · [Feature 14](./14-spec-items-as-data.md) (the spec-item machinery the canon mirrors) · [Feature 26](./16-architecture-roles-and-boundaries.md) (the generated-canon pattern elsewhere)

## Scenarios

1. **"Is the core really pure?"** — `devst docs verify`: the statement is proved by the `no-node-imports` probe, or it fails with the offending file list.
2. **A human blesses a design rule** — `devst docs ratify inv-core-purity --level deep --actor @id` — the hash anchors the wording; drift after the mark is loud.
3. **An author's decree** — `devst docs axiom <id>` records it verbatim; axioms need no probe but are visible as axioms.
4. **CI and pre-commit** — canon coverage rides `devst check` and the session brief; a sorry statement is honest debt, a failed one is a broken promise.

## Non-goals

- Not a theorem prover: "proof" means a machine probe or a human mark, and the distinction is always visible.
- The canon describes behavior, not marketing; statements the code can't evidence stay `sorry`.
