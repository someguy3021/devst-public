# Feature 38: one indexing pipeline — and searching code by meaning

> [Русская версия](../ru/features/38-one-indexing-pipeline.md)

> **Status:** Implemented (pipeline, semantic diff, code search, the `search` facade) · **Updated:** 2026-12-29
> **Essence:** the repository has three indexes — the code graph, the symbol-vector index, the docs canon — and until recently three independent notions of "stale". Now one command (`devst index`) brings all of them fresh after a commit, a default-on post-commit hook does it in the background, the age of each index is visible on every answer that depends on it, and the same indexes power meaning-level tooling: a semantic diff between commits and natural-language search over code symbols.
> **Key facts:**
> - `devst index` runs the steps in order with an honest per-step report (progress on stderr, data on stdout): docs-canon delta, symbol-vector delta, full graph rebuild. Flags pick subsets (`--docs|--dup|--graph`); `--quick` (docs + vectors, no graph) is the post-commit format. One step failing does not sink the rest.
> - Freshness is a property of every answer: blast radius, risk and health outputs show the index age with the exact remedy command; semantic results are tagged per-hit ("the file changed after the scan") instead of refusing — advisory by default, a strict gate is opt-in.
> - The post-commit hook (default on, one-setting opt-out) runs the quick pass in the background; the commit never waits. An interrupted run is honestly marked partial and `dup index --resume` picks it up; a changed embedding model triggers a loud auto-reindex rather than leaving foreign vectors in place.
> - `semantic diff REF` — how a change moved *meaning*, not just text: only changed symbols are re-embedded (a hash cache skips the rest), so the drift of a branch is a one-command question.
> - `code search "…"` — ranked natural-language search over code symbols: vectors rank by intent, full-text by identifier, the code graph contributes callers/callees; filters by language, path and symbol kind; `--explain` shows why a result ranked.
> - `devst search "…"` — one facade fanning out to docs, code, glossary terms and tasks: the "where would I even look" question gets one answer.
> **Related:** [Feature 36](./36-duplicate-detector.md) (the vector index this pipeline keeps fresh) · [Feature 10](./10-code-intelligence-clean-room.md) (the graph) · [Feature 28](./28-test-memory.md) (the journal pattern the freshness stamps follow) · the freshness-as-advisory decision (ADR-056) is ported separately — doc ports are ongoing

## Measured on devst itself

On the development repository (996 files), the quick pass after a small commit
finishes in seconds because only the delta is re-embedded; the graph step stays
an honest "full rebuild" (incrementality is recorded future work). The precise
cohorts history — line-exact counts at eighteen sampled commits via
`git cat-file --batch` — runs in ~7 s end to end, and the trend command answers
in ~1.5 s.

## Scenarios

1. **After every commit** — the hook quietly refreshes the canon and symbol indexes in the background; the next `blast` or `dup check` of the day is not reading yesterday's repository.
2. **Reviewing a branch** — `devst semantic diff main` ranks what the branch *meant* to change; a refactor that moved code but preserved meaning shows low drift, a retuned threshold shows high drift.
3. **Before writing** — `devst code search "where do we normalize user input"` returns the ranked symbols with their callers; combined with the duplicate detector this is the "ask before you write" ritual.
4. **An agent's opening move** — `devst search "deploy"` returns docs, the deploy commands, the glossary term and the open tasks in one call, typed JSON on request.

## Non-goals

- No daemon watching the filesystem: the pipeline is commit-anchored; a watch mode is recorded future work.
- The graph rebuild is not yet incremental — labeled honestly in the output rather than silently slow.
- The facade answers read-only questions; mutating actions stay in their own commands.
