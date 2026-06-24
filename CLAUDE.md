# CLAUDE.md — qNotes

A native macOS notes app: lightweight (~10MB target), file-based, Claude-API-powered
now, designed to take local models later, and exposes itself to Claude via MCP.

This is a **rewrite**, not a port. `ARCHITECTURE_REFERENCE.md` describes what
[quant-study-app](../quant-study-app) does feature-by-feature; reuse the *logic*
(SM-2 math, math-placeholder algorithm, MCP tool surface) where practical, never the code
directly (different language/runtime).

## Locked decisions (do not re-litigate without asking)

| Area | Decision |
|---|---|
| App shell | Native Swift/SwiftUI (AppKit where SwiftUI is insufficient) |
| Backend | Single process — no separate server, no sidecar |
| Storage | External user-chosen folder (vault), same convention as `quant-notes`: plain `.md` files, YAML frontmatter, `[[slug]]` / `[[slug\|label]]` wiki-links |
| Vault selection | User picks a folder via `NSOpenPanel` on first launch (Obsidian-style), not a fixed path |
| Code reuse | Port/reuse logic where practical; no shared code with quant-study-app (different language) |
| Editor surface | `NSTextView` / TextKit 2 + a custom markdown layer (not SwiftUI `TextEditor`, not a WebView) |
| Math rendering | SwiftMath (native, no WebView/KaTeX) |
| API key | macOS Keychain, entered via a Settings screen (no `.env` files) |
| Model/provider layer | Abstracted from day one — a provider-agnostic protocol; Claude is the first (only, for now) implementation |
| MCP exposure | Embedded MCP server, stdio transport, bundled in the app; Claude Desktop/Code connects via an absolute binary path in its config |
| Distribution | Direct (notarized `.app`/`.dmg`), **not** Mac App Store — required for the stdio MCP server to work unsandboxed |
| RAG | Deferred. V1 AI features (mindmap, etc., once in scope) pass full-text context to Claude directly; chunking/embeddings only get built if/when content outgrows context windows |
| macOS target | macOS 14 (Sonoma)+ |
| Swift package manager | Swift Package Manager only (no CocoaPods/Carthage) |
| Bundle ID | `com.kav.qnotes` |
| Display name | qNotes |
| Logo | TBD — placeholder only, do not finalize |

## V1 scope

**In scope:** notes editor (TextKit 2, markdown, wiki-links) + math rendering (SwiftMath).

**Explicitly deferred to later phases/sessions:** mindmap generation, flashcards/SRS,
tasks, calendar, sessions/streaks, exams, RAG. Do not start building these without an
explicit go-ahead — they are not part of the current phase roadmap (Phases 0–7).

## Phase-based workflow

All work happens through `.claude/phases/PHASES.md` (index) and the per-phase docs in
`.claude/phases/`. Each phase has a matching skill (`/qnotes-phase-N`) that:

1. Surfaces that phase's open questions and gets them answered before writing code —
   **never assume an answer to a question listed in a phase doc.**
2. Implements the phase's scope only — no scope creep into later phases.
3. Runs that phase's verification checklist.
4. Marks the phase done in `PHASES.md` only after verification passes.

Don't skip ahead to a later phase's work while "incidentally" implementing an earlier one.

## Ground rules carried over from quant-study-app conventions

- KISS/DRY/YAGNI, small cohesive files, no premature abstraction beyond the one
  explicitly requested (the model-provider protocol)
- No hardcoded secrets — Keychain only
- Commit messages: `<type>: <description>`, no `Co-Authored-By` lines
- Don't use `--dangerously-skip-permissions` or skip hooks
- Ask before any destructive git operation

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->
