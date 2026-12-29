# devst

> [Русская версия](docs/ru/README.md)

**Documentation-first tooling for AI-assisted development** — a zero-dependency CLI
and a Tauri desktop companion that keep your repository's documentation alive when
AI agents write most of the code.

**146,447 lines of code across 996 files** — 54,936 of logic, 24,265 of tests —
counted by devst's own code-metrics engine (`devst stats`) on this very
repository; full numbers in [Measured](#measured).

![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-blue)
![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A522.5-339933?logo=nodedotjs&logoColor=white)
![Runtime dependencies](https://img.shields.io/badge/runtime_dependencies-0-brightgreen)
![Lines of code](https://img.shields.io/badge/lines_of_code-146,447-blue)
![Tests](https://img.shields.io/badge/tests-1631-green)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
[![docs-check](https://github.com/someguy3021/devst-public/actions/workflows/docs-check.yml/badge.svg)](https://github.com/someguy3021/devst-public/actions/workflows/docs-check.yml)

![devst desktop companion — environment recon](assets/screenshots/hero.png)

| Now panel | Check list | Close-session gate | Freeze tree |
|---|---|---|---|
| !["Now" panel](assets/screenshots/now.png) | ![Check list, all clean](assets/screenshots/check.png) | ![Session close with gates](assets/screenshots/session.png) | ![Freeze registry tree](assets/screenshots/freeze.png) |

| Workflow — the Loop | Project terms | Settings | Verification inbox |
|---|---|---|---|
| ![The Loop — the pipeline as a ring](assets/screenshots/workflow.png) | ![Project glossary terms](assets/screenshots/glossary.png) | ![Global settings page](assets/screenshots/settings.png) | ![Verification inbox with bulk levels](assets/screenshots/verify.png) |

*Screenshots show the desktop companion (English interface, dark theme) working
against a real repository.*

## Why

When an AI coding agent does most of the diffing, in-repo documentation stops being
a courtesy and becomes infrastructure:

- **The spec problem.** The agent reads `AGENTS.md` and `docs/` before every task.
  Stale docs silently steer it wrong — and it will confidently follow.
- **The trail problem.** Agents happily commit work without recording it. Knowledge
  evaporates between sessions; the next session re-derives everything from scratch.
- **The trust problem.** "The code is the docs" fails when nobody — human or model —
  can tell which of three contradictory paragraphs is the current one.

devst answers with conventions enforced by tooling: docs that are scaffolded,
linted, freshness-checked, and wired into the AI harness itself.

## What's inside

| Area | Command | What it does |
|---|---|---|
| Convention linting | `devst check` | Enforces the documentation standard — headers, map, freshness, cross-references; exits non-zero for CI and pre-commit hooks |
| Docs map & "Now" panel | `devst map` · `devst status` | Regenerates the documentation map and a five-second state panel: phase, last session, open work |
| Task registry | `devst task …` · `devst board` | Tasks & questions with links, timers, TTL; **closing runs a gate** that reconciles what the task declared against what the commits show; tags (closed vocabulary + free-form) and six honest verification levels at close — deep / smoke / skim / delegated / blind / manual — recorded with date and actor, revisited by `devst audit` |
| Git-native state | `devst state …` · `checkpoint` | The state canon — the task registry, the freeze registry, verification marks, the journal — lives in a git ref (`refs/devst/state`): an append-only event journal, a per-session WAL, a checkpoint on every commit, last-writer-wins merge, `fsck` and `compact`; `state sync` carries it between clones, `migrate-state` imports an old SQLite registry. The registry now survives any checkout, and two clones converge |
| Feature specs | `devst feature …` | Machine-readable spec items per feature, each with a verbatim source quote and task links; the agent marks "done" with proof, a **human confirms** through the same verification inbox; `feature close` refuses with unresolved must-have items |
| Executable spec | `devst spec …` · `stitch` | The behavioral laws become executable: feature docs carry literate Quint specs (text + verifiable blocks), `spec run` simulates them and shows counterexamples, `spec verify` model-checks with Apalache, `spec trace` turns model traces into test drivers over the real code. An anti-weakening gate makes quiet law edits impossible — weakening needs a human-approved record; `stitch` maintains the spec ↔ code ↔ driver matrix |
| Semantic docs search | `devst docsearch` | Hybrid search over the project canon: SQLite FTS5 full-text + local embeddings (BGE-M3) merged with reciprocal rank fusion; markdown is chunked by headings, related-doc links boost the ranking. The embedding engine is a bundled offline sidecar — without it search is *honestly unavailable*, with a one-command model download; agents search via MCP `search_docs` |
| Project glossary | `devst glossary …` | A DDD dictionary as a project object: canonical terms + synonyms + the files and docs where a concept lives, in a JSON model; the human-readable glossary is generated; blast radius in both directions (term → file wave, file → concepts); sync gates + a staleness reminder; agent-proposed terms start as "hypothesis" until the author confirms; served via MCP and a desktop tab |
| Workflow as data | `devst workflow` · `devst trace` | The pipeline — hooks, checks, gates, reminders — becomes visible and configurable as data: a closed event dictionary, subscriptions in `workflow.model.json` (built-in preset + `extends` overlays), honesty modes (machine / advice / judgment), a trace of every firing; the desktop shows the Loop as a ring and edits subscriptions in a visual constructor |
| Agent access (MCP) | `devst mcp` | A local MCP server (stdio JSON-RPC, zero-deps) exposing 31 read-only tools — the "Now" panel, the registry, ADRs, reminders, code intelligence, semantic search over docs and code, the glossary — to agents of **any** harness; wired by `integrations install --mcp`, verified by `doctor`. Every answer carries a `_meta` envelope: freshness, completeness, truncation; long tools answer within a per-tool budget instead of hanging |
| Environment recon | `devst env` | Scans stack manifests (package.json, Cargo.toml, pyproject, Makefile, compose, CI), drafts the Environment table; CI fails when it goes stale |
| UI freeze registry | `devst freeze` | Records frozen UI areas (including a **default-deny** mode), validates staged diffs against the registry, guards edits via hooks |
| Visual baselines | `devst visual` | Layout snapshots + screen hashes; opt-in true pixel diff with a zero-dependency PNG decoder |
| Bug Hunt | `devst bugs emit` · `ingest` | Ships an obfuscated overlay artifact to external testers; ingests their reports into pinpoint `BUG-*` cards mapped to screens and files |
| Reminders | `devst remind` | One reminder pipeline over detector providers: undocumented commits, uncommitted work, stale tasks, stale glossary, canon-vs-binary drift |
| Harness integrations | `devst integrations install` · `doctor` | Installs skills, slash-commands and hooks into the AI harness from machine-independent canonical templates; `doctor` verifies the wiring. The skill itself is a build artifact — regenerated from a canonical model plus translated fragments, with the command registry as data and lint/fact-check teeth against drift |
| Release engineering | `devst deploy push` · `devst upgrade` | The deploy pack — the CLI binary, the desktop app, the optional embedding engines and models — is laid out by one command (`--check` reports without writing). `upgrade` runs the whole update scenario (semantics → compatibility → deploy → integrations → doctor → migrate → reindex) with a plan/dry-run; the changelog and "what started or stopped linting" are built in (`standard changelog/diff/status`) |
| Linked repos | `devst links check` · `pin` · `mirror` | Tracks related devst repositories: `id://` cross-links, sha256+HEAD pins, digests of the neighbor's session logs, byte-for-byte mirrors — surfaced in reminders and a desktop tab |
| Activity journal | `devst log add` · `log query` | An append-only SQLite journal (FTS5) of every state change — freeze set/unset, task create/close/tag/verify, pins, installs, analyze — plus manual events; queried from the CLI and via MCP `get_history`. The journal is history, never state: the registry stays editable, the journal does not |
| Code intelligence | `devst analyze` · `devst blast` | An import/call graph built by a parser cascade — its own scanner for every language, embedded parsers (TypeScript, the Lezer family, PHP, Lua, Elixir) where available — plus blast radius, git analytics (churn, hotspots, ownership), health findings and a 0–10 change risk; clean-room by design, served via MCP and a desktop "Code" panel |
| Code search & one pipeline | `devst index` · `code search` | One command brings all three indexes fresh — the code graph, the symbol vectors, the docs canon (`--quick` is the post-commit-hook format); the age of each index is visible on every dependent answer with the remedy command. `code search "…"` ranks code symbols by meaning from a natural-language query (graph ties: callers/callees); `semantic diff` shows how a change moved meaning, not just text; `search` fans out to docs + code + glossary + tasks |
| Code metrics | `devst stats` | Volumes by role (logic / tests / types / config / docs) and format, code-vs-comment-vs-blank counted by the same parser cascade as the graph (exact AST where a parser exists, honest `approx` labels elsewhere); monthly growth from git history, co-change coupling, complexity tops, duplicate clusters, code cohorts with a survival curve, snapshots in SQLite with a diff — plus MD/CSV reports. Vendor and generated code are excluded from "our code" but always shown on a separate line |
| Duplicate detector | `devst dup` · `encoder serve` | A vector memory of the codebase: function/method bodies embedded by a local model into `.devst/dup.db`, hybrid vector + full-text retrieval catches the same functionality under a different name — including across languages. Three checkpoints: an MCP tool to ask "does this already exist?", a staged-diff gate, and a ~0.5 s edit hook that reports only new duplicates (a baseline ratchet; allow-lists for justified pairs) |
| Test memory | `devst test triage/at/flaky` | Every test run is data: per-test outcomes in SQLite, a regression window (last green → first red) with suspects ranked by blast radius, `test at --commit` ("was this suite green here"), a flakiness top, and verdicts that only a human can set. `devst test wire` connects pytest/vitest/jest/go/cargo in one command |
| Proof-carrying canon | `devst docs verify` · `facts` | The project's invariants become statements with evidence: machine-checkable probes (no node imports in the core, zero deps, docs-stdout sync…), human ratification with a content hash (edit after the mark = loudly stale), axioms for author decrees. `docs prove` shows what a statement stands on; coverage 100% or the canon says so |
| Architecture model | `devst arch init/check` | A machine-readable architecture model — roles, a default-deny import matrix, node contracts; presets from official rulebooks (FSD, Clean Architecture); violations checked over the code graph; a generated canon doc; served via MCP and a desktop tab |
| Design layer | `devst design …` | Deltas of external design files (.figcraft; Figma opt-in): structural / semantic / rename / layout classes with a SemVer severity and a 0–10 magnitude, a review queue where **only a human** sets verdicts, a geometry→pixel comparison ladder, entity links and glossary suggestions for screens |
| Global settings | `devst settings` | One `settings.json` in a shared user-data folder: a typed key registry with scopes and presets, resolved flag/env → repo ↔ user ("global wins") → default; interface language, error log, MCP tool budgets — one home. A full settings page in the desktop app |
| Multilingual output | `lang` setting | CLI, MCP and hook output speaks English (default), Russian and Simplified Chinese; the interface language is a user setting, the canon language is a repo property |
| Desktop companion | `devst-ui` | Tauri v2 app: the "Now" panel, check list, freeze tree with drag-and-drop, the task board with tags and a **Sync** button (pushes the state canon to the remote from the window), the verification inbox with one-click bulk levels, the activity journal, a "Code" panel, the Workflow tab (the Loop + visual constructor), the Terms tab (glossary), the Arch tab (constructor + the architecture map with package and coverage views), the Design and Stitch tabs, a dev sandbox for design variants, the Settings page and a side reader panel (markdown, code, images) — the same pure core running in the webview; recent repositories open without a file dialog |

## Measured

All numbers below are the output of devst v0.18.0 running against its own
development repository (996 files, Windows, snapshot of 2026-12-29) — the tool
measuring itself, on the machine where it is built every day.

| What the tool reports about itself | The number |
|---|---|
| Automated tests, all green | **1,631** across 165 files — including real-Chromium E2E of every desktop screen |
| `devst stats` — code volumes | **146,447 lines** of our own code in 996 files, counted in **~1.0 s**; vendor and generated assets (288,067 lines) are excluded from the total but always shown on their own line |
| Test discipline | test-to-code ratio **0.44** — 24,265 lines of tests against 54,936 lines of logic |
| The growth story (`stats trend`) | four months of history in one ~1.5-second call: cumulative +31k → +433k lines, logic-vs-tests split, top authors, co-change coupling |
| Code cohorts (`stats cohorts`) | code born in Q3-2026: **78% of its lines are still alive**; Q4-2026: 97% — a survival curve of the codebase in one call |
| Line-exact history (`--precise`) | eighteen sampled commits, line-counted via `git cat-file --batch`, in **~6.8 s**: 3k → 433k lines, from the first commit to today |
| Self-caught quality (`stats quality`) | complexity tops by AST — and duplicate clusters that immediately exposed a real four-file copy-paste in devst's own source |
| The design record | **65 recorded ADRs**, 39 feature specs with machine-readable spec items verified through the human inbox, **0 runtime dependencies** |

The first measurement run also caught a real bug in the fresh feature (a SQLite
reserved word used as a column name); the fix shipped the same day. Build,
measure, record, verify — the tool runs this loop on itself.

## How a session flows

```
SessionStart hook ──▶ injects the "Now" panel + reminders + lint status
        │
        ▼
agent reads L0/L1 ──▶ AGENTS.md → docs map → doc headers → work
        │
        ▼
PostToolUse hook ──▶ lints every touched doc, guards frozen UI files
        │
        ▼
session close ──▶ log entry (budget-checked) → task gate (declared vs done)
        │            → devst undocumented → devst check must be green
        ▼
post-commit hook ─▶ checkpoints the state journal into refs/devst/state
        │             and quietly syncs it to the remote
        ▼
CI ──▶ docs conventions + environment freshness on every push
```

While the agent works, `devst mcp` serves the same facts as typed read-only MCP
tools — board, decisions, reminders, code context — so any harness gets the canon
without parsing human-oriented output.

The philosophy underneath is **detect, don't block**: the CLI lints, the skill
teaches, hooks enforce — warnings first, humans always decide. The full methodology
is described in [docs/methodology.md](docs/methodology.md).

### CLI in action

![devst check and devst status — real CLI output](assets/screenshots/terminal.png)

## Architecture in one glance

Pure core (strings & lists, no `node:*` imports) → thin shells (FS, git, SQLite,
processes) → the same core executed in the Tauri webview → a single self-contained
binary (Node SEA) that carries its integration templates as embedded assets and
ships as the desktop app's sidecar.

```
┌──────────────────────────────────────────────────────────┐
│ Desktop UI (Tauri v2) — Vue 3 + Quasar in the webview    │
├──────────────────────────────────────────────────────────┤
│ Delivery — skill, slash-commands, hooks, scaffolding     │
├──────────────────────────────────────────────────────────┤
│ Shells — cli · mcp · registry · integrate · bugs · visual│
├──────────────────────────────────────────────────────────┤
│ Pure core — check · registry · freeze · env · map · …    │
└──────────────────────────────────────────────────────────┘
```

Details and the module map: [docs/architecture/overview.md](docs/architecture/overview.md).

## Documentation

- [The dev-standard methodology](docs/methodology.md) — the conventions devst enforces
- [Architecture overview](docs/architecture/overview.md) — layers, storage, distribution, testing
- [Features](docs/features/) — twenty-two feature deep-dives: visual baselines, Bug Hunt, the desktop window, the task registry, reminders, the practice installer, linked repos, the MCP server, actors & roles, code intelligence, task tags & verification, the activity journal, UI-only verification, spec items as data, the reader panel, architecture roles & boundaries, the proof-carrying canon, test memory, code metrics, the executable spec, the duplicate detector, the one indexing pipeline. The remaining newer features — git-native state, semantic docs search, the Loop, the glossary, settings, multilingual output, the design layer, release engineering — are described above and in the [release notes](https://github.com/someguy3021/devst-public/releases); doc ports are ongoing
- [Decision records](docs/decisions/) — ADR summaries in English (this mirror carries ADR-001..051; the full record of 65 lives in the development repository — ports are ongoing)
- [Русская версия](docs/ru/README.md) — полное зеркало документации (английский — источник истины)

## What's next

Roughly in the order they'll land (from the roadmap and the task registry):

- **Cross-platform binaries** — macOS and Linux builds of both executables; the
  SEA + Tauri stack is cross-platform, so this is a CI-matrix and packaging job,
  not a rewrite.
- **Symbol-aware doc links** — the checker grows a symbol lint: a doc that
  references a symbol the code does not have flags itself (the graph core is
  being rewritten on ts-morph for this).
- **A doc-rot heatmap** — a "temperature" map of the repository: documentation
  churn × freshness × stale tasks, as a desktop view (the direction comes from a
  public research note).
- **More practice packs** — the kb installer ships more packs: a Fowler
  code-review-smells baseline, gold-repo boilerplates (the TDD-discipline pack
  already landed).
- **More harnesses** — installer targets beyond the current one (Claude Code,
  Cursor, Gemini CLI) when a real need appears.
- **devst ↔ vaultify** — mutual neighbor awareness with the sibling tool
  ([vaultify](https://github.com/someguy3021/vaultify-public) — shared agent
  memory, a task board, Obsidian vault search); today each detects the other,
  integration is planned.
- **A web face for the showcase** — GitHub Pages, an animated overview, a
  mobile-friendly landing.

## Engineering highlights

- **0 runtime dependencies** — Node stdlib only; strict `tsc` green.
- **1,631 automated tests**, including real-Chromium E2E of every desktop screen
  (Playwright against a vite build with a `MockKernel` adapter).
- **65 recorded ADRs** — every architectural decision documented, superseded ones
  preserved, never renumbered.
- **The rules themselves are executable** — the behavioral laws live as literate
  Quint specs inside the feature docs, simulated on every gate and model-checked
  with Apalache; weakening one requires a human-approved record.
- **Three interface languages** — English, Russian, Simplified Chinese — across
  the CLI, MCP answers, hooks, the skill and the desktop app.
- **One self-contained binary** (Node SEA, with embedded code parsers) + desktop
  sidecar: one implementation of the rules, not two.

## Download

Prebuilt Windows binaries are attached to
[GitHub Releases](https://github.com/someguy3021/devst-public/releases):

- `devst.exe` — the CLI (self-contained, no Node required)
- `devst-ui.exe` — the desktop companion (needs only WebView2, preinstalled on
  Windows 10/11)

Semantic docs search is optional: without the semantic pack everything works, and
search is *honestly unavailable* until you add the offline embedding engine and
fetch the model (`devst docsearch model download`).

Both binaries are unsigned — SmartScreen will show a warning on first run. The
source code is not published; see [Status & scope](#status--scope).

## Status & scope

devst started as a personal tooling project and this repository exists to show its
documentation, design record and engineering practice. To be explicit about what
that means:

- The **source code is not public**; binaries are provided as-is, without warranty.
- It is not seeking users or contributors: issues may go unanswered, breaking
  changes will be unannounced, support is not promised.
- It is **Windows-first** (SEA binary + Tauri); cross-platform builds are future work.

## License

Documentation and assets are licensed under
[CC BY 4.0](LICENSE) — attribution: *someguy3021 / devst*.
