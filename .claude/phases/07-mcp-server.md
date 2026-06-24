---
phase: 7
title: MCP stdio server
status: not started
---

# Phase 7 — MCP stdio server

## Goal

qNotes exposes an embedded MCP server (stdio transport) that Claude Desktop/Code can
connect to via an absolute binary path, offering a small set of tools over the user's
vault (notes CRUD at minimum) — proving the "expose MCP directly to Claude" goal, not
porting all 40+ tools from quant-study-app's MCP server.

## Depends on

Phase 1 (notes data layer), Phase 0 (distribution is unsandboxed direct distribution,
which is what makes this phase possible at all).

## Locked decisions relevant to this phase

- stdio transport, bundled in the app, launched by an external MCP client (Claude
  Desktop/Code) via an absolute path in its config — not an HTTP/SSE server
- Direct distribution (notarized .app/.dmg), not App Store — required for this to work
  unsandboxed

## Open questions — ask before starting

1. Is there an official/community MCP Swift SDK to build on, or does the stdio
   JSON-RPC protocol need to be hand-implemented? Confirm what's actually available
   before committing to either path.
2. Binary shape: should the MCP server be a *separate* executable target inside the
   .app bundle (e.g. `qNotes.app/Contents/MacOS/qnotes-mcp`) that Claude launches
   independently of the GUI app, or should the GUI app itself accept a CLI flag (e.g.
   `qNotes --mcp-server`) to run in server mode? This affects how the user configures
   their MCP client and whether the GUI needs to be running simultaneously.
3. Tool surface for V1: which specific tools should exist now? (e.g. list notes, get
   note by slug, create/update note, search notes by text/tag) — list the exact set
   rather than assuming full parity with quant-study-app's 40+ tools across calendar/
   tasks/flashcards/etc., none of which exist in qNotes yet.
4. Concurrency/safety: if the MCP server and the GUI app both have the vault open
   simultaneously (per the binary-shape decision above), how should concurrent
   read/write to the same note file be handled — file locking, last-write-wins, or
   something else?
5. Should math delimiters in tool payloads follow the same single-backslash `\( \)`
   `\[ \]` convention as quant-study-app's MCP server, with the same double-escape
   repair logic, or is a simpler convention acceptable since qNotes controls both ends?
6. Does the user need in-app UI to generate/display the exact config snippet for their
   Claude Desktop config file, or is documenting the path manually sufficient for V1?

## Implementation outline (after questions are answered)

- Build/wire the MCP server per the confirmed binary shape and SDK choice
- Implement the confirmed tool set against the Phase 1 data layer
- Concurrency handling per the confirmed approach
- Document (or build UI for) the Claude Desktop config snippet per the confirmed answer

## Verification checklist

- [ ] Claude Desktop (or Claude Code) successfully connects to the qNotes MCP server via
      its config entry
- [ ] Each confirmed tool works correctly when invoked from Claude (not just unit-tested
      in isolation)
- [ ] Concurrent access between the GUI and the MCP server (if applicable) does not
      corrupt note files
- [ ] The server starts/stops cleanly with no orphaned processes left behind

## Definition of done

Phase 7 is done when Claude can connect to qNotes via MCP and successfully exercise every
tool in the confirmed V1 tool set against a real vault.

---

**Beyond Phase 7**: mindmap, flashcards/SRS, tasks, calendar, sessions/streaks, exams,
and RAG (per `ARCHITECTURE_REFERENCE.md`) remain deferred. Do not begin scoping those
phases until Phase 0–7 are complete and verified — revisit phase planning with a fresh
round of questions at that point rather than assuming the breakdown now.
