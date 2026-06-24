# Architecture Reference — quant-study-app

Feature-level map of the existing `quant-study-app` (FastAPI + Next.js), captured as a
behavioral reference for qNotes. **This is not a spec to clone** — qNotes is a native
Swift rewrite (see [CLAUDE.md](CLAUDE.md) for locked decisions). Use this doc to understand
*what a feature does*, then design the Swift-native equivalent independently.

NotebookLM-backed chat/tutor features are intentionally NOT detailed here — they are out
of scope for qNotes and depend on a Playwright-driven web client that has no native analog.

## Notes

- Markdown files with optional YAML frontmatter (`tags`, metadata) under a track/slug path
  structure (e.g. `{track}/{slug}.md`, or `research/{slug}/notes.md` for folder-style notes)
- Wiki-style `[[slug]]` / `[[slug|label]]` links resolved against the same folder tree
- CRUD is plain file read/write; no database

## Mindmap

- POST triggers generation for a given track/chapter
- Backend retrieves chapter context (chunked notes + PDF text via RAG) and calls Claude
  with a strict JSON schema: `{name, children: [...]}`
- Result cached as `.json` next to the source note; GET just returns the cached tree
- Frontend renders it as a collapsible recursive tree (shallow depths expanded by default)

## Flashcards

- Cards live as markdown blocks: `## Card N` with `**Q:**`, `**A:**`, optional `**S:**`
  (SRS state: due date, interval, ease) and `**E:**` (cached AI explanation)
- Review uses the SM-2 spaced-repetition algorithm (quality rating 0–3 → interval growth)
- "Explain" and "generate from notes" are AI-assisted (today: NotebookLM; for qNotes: Claude)
- Frontend has a SRS badge (new/due/learned), a focus/flip review mode, and a "generate from
  selected notes" panel

## Exams

- RAG-retrieves chapter context, calls Claude with a JSON schema for `{text, marks,
  suggested_minutes}` questions plus a parallel mark-scheme array
- Stored per-attempt as `{track}/{slug}/{exam_id}.json` with status/score metadata
- Out of scope for qNotes V1 (deferred phase)

## Sessions / Progress / Streaks

- `sessions.json`: flat append-only array of `{duration, track, module, date}`
- Streak is **weekly**: an ISO week counts if it has ≥3 distinct study days; current/longest
  streak walks consecutive qualifying weeks
- `progress.json` per track: opaque dict, PATCH-merged (chapter completion, PS status, etc.)
- Out of scope for qNotes V1 (deferred phase)

## Tasks + Calendar

- Tasks: flat JSON array, priority 1–4, labels, optional `linked_event_id`
- Calendar events: SQLite, RRULE (RFC 5545) recurrence, two-way sync with linked tasks
  (a `skip_calendar_sync` flag prevents update loops), Apple Calendar export via `apple_uid`
- Out of scope for qNotes V1 (deferred phase) — likely native EventKit integration later
  rather than a ported sync model

## RAG / local AI groundwork (backend/lib/, currently new/untracked)

- `context.py` — resolves a chapter's source material (PDF + notes) from the notes folder
- `embeddings.py` — local embeddings via MLX (Metal-accelerated), L2-normalized vectors
- `llm.py` — single chokepoint for all Claude calls, supports JSON-schema-forced output
  via the tool-use trick
- `rag.py` — paragraph-aware chunking (1500 char max, 200 char overlap), embeds + caches
  per chapter (`.npz`, content-hash keyed), brute-force cosine similarity retrieval
- qNotes V1 explicitly skips this (full-text context instead) — revisit if/when content
  outgrows the context window (see Phase roadmap beyond Phase 7)

## MCP server

- stdio transport (`mcp` Python SDK), 40+ tools across calendar/tasks/notes/progress/
  sessions/registry/flashcards/NotebookLM
- LaTeX delimiters in tool payloads use single-backslash `\( \)` `\[ \]`, with double-escape
  repair on decode
- qNotes Phase 7 ports the *tool surface concept* (notes CRUD, flashcards, etc. as MCP tools)
  in Swift, not this code

## Note editor (frontend)

- Tiptap (rich text) + CodeMirror 6, with custom extensions: SlashMenu, LaTeX symbol
  autocomplete, floating format toolbar, heading jumper, custom callout blocks
  (`:::callout[variant]`), custom toggle blocks (`:::toggle Title`), wiki-link extension,
  table toolbar
- Math: KaTeX via a placeholder-substitution pipeline — extract `\[...\]`/`\(...\)` spans
  into placeholders before running the markdown parser, then splice rendered KaTeX HTML
  back in afterward (avoids the parser mangling LaTeX content)
- All of this is being **rewritten natively** in Swift (TextKit 2 + SwiftMath), not ported
  as code — see Phase 2–4 docs

## Frontend shape (for feature-completeness reference only)

24+ pages, single `api.ts` chokepoint for all backend calls, React Context for theme/timer
state (no external state library), Recharts for analytics, react-calendar for calendar UI,
d3-force for a knowledge graph view. None of this is reused — it's the feature checklist
qNotes is working through, natively, one phase at a time.
