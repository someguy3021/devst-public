# Feature 32: the executable spec

> [Русская версия](../ru/features/32-executable-spec.md)

> **Status:** Implemented (M0–M6; the invariants are simulation- and Apalache-verified) · **Updated:** 2026-12-29
> **Essence:** the documentation gains an executable layer: the behavioral laws of the project live as literate Quint specs (`.qnt.md` — markdown text plus verifiable blocks) inside the very docs they govern. `devst spec lint/run/verify/gate` collect the blocks, simulate them, model-check them and gate commits against quiet weakening; the engine sits behind a Clean-Architecture port and the spec watches the code — never writes it.
> **Key facts:**
> - The rules are data with teeth: every behavioral law of a feature is a Quint block in the feature doc; an `allInvariants` aggregate is mandatory, so "what must always hold" is enumerable, not folklore.
> - Non-invasion: the spec observes the code through `//@ binds:` and `//@ cascade:` annotations — a file change surfaces the spec blocks it affects (blast radius both ways), but no tool ever writes into the code.
> - The engine is behind a port: devst shells out to the external Quint CLI (vendored as an asset); a Clean-Architecture wrapper keeps the option of a future built-in engine without re-homing the specs.
> - The loop: `spec lint` (blocks, links, per-feature coverage obligations), `spec run` (simulation with counterexamples, recorded into test memory), `spec verify` (Apalache model checking, JDK 21+), `spec trace` (ITF traces → a driver skeleton over the real implementation, run in the normal test suite).
> - Anti-weakening: editing an invariant requires a human-approved record (`weakened.json`); in `machine` honesty mode a commit that silently weakens a law is blocked — demonstrated live on devst's own repo, where a weakening commit was rejected by the pre-commit gate.
> - Coverage is universal: every command case maps to exactly one spec zone in `modules.json`; an uncovered zone is visible debt, not a gap that hides.
> - `stitch` (feature 33) maintains the matrix: spec zone ↔ proof (Apalache) ↔ code anchors ↔ behavior driver; `stitch differential` confronts the laws with real data.
> **Related:** [Feature 28](./28-test-memory.md) (where `spec run` records) · [ADR-028](../decisions/adr-028-parser-cascade-t0-t1-t2.md) (the vendored-asset pattern) · the decision records ADR-052..055 (executable documentation, universal coverage) are ported separately — doc ports are ongoing

## Measured on devst itself

devst's own registry semantics (task states, verdicts, verification) are written as
`docs/spec/registry.qnt.md`: six invariants, simulation green, and the bound
implementation runs model traces as a normal vitest file in the devst test suite.
The full invariant set passes Apalache model checking (bounded, honestly labeled
in the output). Weakening an invariant on a branch was blocked by the gate; adding
the human approval record let the same commit through — the gate distinguishes
"broken" from "approved weaker".

## Scenarios

1. **An agent extends a feature** — it adds an action + invariants to the spec first; the simulator catches a conflict with existing laws before any code is written.
2. **A commit touches bound code** — the gate reports "the spec block you inherited is now stale", classified mechanically (blob) or for human review (content); dirty sources are marked WIP instead of silently passing.
3. **A law must change** — the diff shows in invariant terms; the anti-weakening gate demands an explicit approval record, so a quiet relaxation cannot slip through review.
4. **Model meets reality** — `spec trace --init-driver` turns recorded ITF traces into a test driver; the implementation must replay the model step by step (a projection check on every step).

## Non-goals

- The spec never becomes a build step for code: it watches, gates and reports; generation into the codebase is out of scope.
- Apalache is optional depth: the default loop (lint + simulation) needs no Java; `spec verify` requires JDK 21+ and is a tier, not a gate.
- Formal proofs beyond model checking (Lean, inductive proofs) are research territory, recorded in the devst research notes.
