# qNotes Phase Index

Status legend: `not started` / `in progress` / `done`

Run a phase with its matching skill: `/qnotes-phase-N`. Each phase's doc lists open
questions that must be answered before any code is written for that phase — never assume
an answer.

| # | Phase | Doc | Skill | Status |
|---|---|---|---|---|
| 0 | Xcode project scaffold | [00-project-scaffold.md](00-project-scaffold.md) | `/qnotes-phase-0` | not started |
| 1 | File-based note storage / data model | [01-data-model.md](01-data-model.md) | `/qnotes-phase-1` | not started |
| 2 | TextKit markdown editor core | [02-editor-core.md](02-editor-core.md) | `/qnotes-phase-2` | not started |
| 3 | Editor enhancements (slash menu, callouts, tables, wiki-links) | [03-editor-enhancements.md](03-editor-enhancements.md) | `/qnotes-phase-3` | not started |
| 4 | SwiftMath rendering | [04-math-rendering.md](04-math-rendering.md) | `/qnotes-phase-4` | not started |
| 5 | Settings + Keychain API key | [05-settings-keychain.md](05-settings-keychain.md) | `/qnotes-phase-5` | not started |
| 6 | Claude provider abstraction + first AI call | [06-claude-provider.md](06-claude-provider.md) | `/qnotes-phase-6` | not started |
| 7 | MCP stdio server | [07-mcp-server.md](07-mcp-server.md) | `/qnotes-phase-7` | not started |

## Deferred (not yet phased — revisit after Phase 7)

Mindmap generation, flashcards/SRS, tasks, calendar, sessions/streaks, exams, RAG
(chunking + embeddings). See `ARCHITECTURE_REFERENCE.md` for what these do in
quant-study-app. Do not scope these phases until 0–7 are verified complete.

## Updating this file

When a phase's verification checklist passes, update its row's Status to `done` and its
frontmatter `status:` in the phase doc itself. Do not mark a phase done with an
unanswered open question or a failed checklist item.
