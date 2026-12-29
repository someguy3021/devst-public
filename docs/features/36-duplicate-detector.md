# Feature 36: the duplicate detector — vector memory of the codebase

> [Русская версия](../ru/features/36-duplicate-detector.md)

> **Status:** Implemented (M0–M3 plus the scale upgrade: full-pair audit, ANN, baseline ratchet) · **Updated:** 2026-12-29
> **Essence:** a semantic layer over the code itself: an embedding index of function/method bodies in `.devst/dup.db` that catches the same functionality under a different name — including across languages — and serves it at three checkpoints (an MCP tool, a commit gate, a live edit hook). Born from the observation that an agent in a large repository sees ~1% of the code and greps by name — and the duplicate is born exactly where the name differs.
> **Key facts:**
> - Symbol extraction for ten languages: a native TypeScript scanner plus embedded parsers (Lezer family, PHP, Lua); a symbol is a file, a name, a kind and a body, hashed for cheap deltas. Generated and vendored code is excluded through the same ignore system as the code graph — one ignore DSL, not two.
> - Hybrid retrieval: vectors catch "the same action under another name" (`parseAmount` vs `parseMonies`), full-text over identifiers catches literal copy-paste; reciprocal rank fusion merges the two, the same recipe as docs search.
> - The model is chosen by measurement, not fashion: on a labeled evaluation corpus the local eg2 embedder beat BGE-M3 on recall; the default scan embeds a 256-dimensional Matryoshka slice (recalibrated thresholds; the full-precision index yields the identical pair set), and a long-lived local encoder service turns a ~105 s cold start into a ~0.5 s warm call.
> - Three checkpoints, one index: MCP `dup_search` ("does this already exist?" before writing), `dup check --staged/--diff` as a commit gate (off / report / strict), and a PostToolUse hook that answers inside the edit loop — median ~0.5 s warm, degrading to an honest silent no-op when the service is down.
> - Only new duplicates are news: a baseline ratchet records what the audit already saw, so the hook reports freshly introduced pairs, not the repository's legacy; `dup status --all` revisits everything, `dup allow` records justified pairs (a symbol or a glob), `dup baseline` sets/clears the ratchet.
> - Severity is contextual: implementation ↔ implementation ranks highest, implementation ↔ test reads as "a test for this already exists", test ↔ test is low.
> **Related:** [Feature 25](../../README.md#whats-inside) (the embedding engine and model cards this reuses) · [Feature 10](./10-code-intelligence-clean-room.md) (the parser cascade) · the decision records ADR-059/060/061/064 (the detector, the embedder runner, the 256-dim scan, the model default) are ported separately — doc ports are ongoing

## Measured on devst itself

The calibration corpus (13 hand-labeled symbols: 8 positive pairs, 7 negatives)
separated positives from negatives with the chosen model where the previous
candidate lost most of the cross-name positives. On devst's own source (~100
indexed symbols in the warm-hook measurement, twelve runs) the hook's median
end-to-end time was ~0.5 s, well inside its budget, with a real find reported
in every run of the series. The full-pair audit over the whole repository rides
a vendored ANN extension once the pair space exceeds a configured cap — the
answer says which mode it used.

## Scenarios

1. **Before writing** — the agent asks the MCP tool "is there already an amount parser?" and gets existing symbols with paths, instead of growing a twin.
2. **While editing** — the hook fires on the saved edit: "⚠ looks like a duplicate of `parseMonies` (0.87)" — the agent reuses, or justifies via the allow-list, without leaving the loop.
3. **At the commit** — `dup check --staged` in the pre-commit gate catches what slipped past the agent's own tools; strict mode exits non-zero, report mode (the default) informs.
4. **Legacy revision** — a human runs `dup status --all` on a quiet afternoon: every pair on the table, the ratchet keeps the revisited ones out of future reports.

## Non-goals

- It is not a code-search UI (that is feature 38): the detector's job is the fence, not browsing.
- No cloud embeddings, ever: everything runs locally and offline; a model card that cannot start is a loud refusal, not a silent fallback.
- Cross-repo deduplication and refactor suggestions (move/merge advice) are parked future work.
