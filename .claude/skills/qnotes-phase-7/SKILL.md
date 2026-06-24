---
name: qnotes-phase-7
description: Drive Phase 7 (MCP stdio server) of qNotes — ask open questions, implement, verify, mark done.
---

## User input

```text
$ARGUMENTS
```

Consider any user input above before proceeding — it may pre-answer one of the open
questions below; don't re-ask something already answered.

## What this skill does

Drives **Phase 7 — MCP stdio server**, defined in `.claude/phases/07-mcp-server.md`. Read
that file and `CLAUDE.md` in full before doing anything else.

## Steps

1. Read `.claude/phases/07-mcp-server.md` and `CLAUDE.md` in full.
2. Check `.claude/phases/PHASES.md` — confirm Phases 0 and 1 are `done`. If not, stop and
   tell the user; do not proceed out of order.
3. If Phase 7 is already marked `done`, confirm with the user before redoing it.
4. Ask every item in the "Open questions" section before writing any code — especially
   the MCP SDK/protocol implementation approach, the binary shape (separate executable vs
   CLI flag on the GUI app), the exact V1 tool set, and concurrency handling. Do not
   assume parity with quant-study-app's 40+ tools — the V1 tool set must be confirmed
   explicitly and will likely be much smaller.
5. Implement only the confirmed scope.
6. Run the "Verification checklist" literally — actually connect Claude Desktop or Claude
   Code to the running server and exercise each tool, don't just unit-test in isolation.
7. Fix any failing item before proceeding.
8. Update `07-mcp-server.md` frontmatter to `status: done` and the Phase 7 row in
   `PHASES.md` to `done`.
9. Report what was built, the open-question decisions made, and confirm closure. Remind
   the user that mindmap/flashcards/tasks/calendar/sessions/exams/RAG remain deferred and
   need a fresh round of phase planning (with fresh questions) before starting.

## Guardrails

- Never assume an answer to a listed open question, especially the tool set — confirm the
  exact list, don't port the full quant-study-app tool surface by default.
- Never mark the phase done without an actual live connection test from a real MCP client.
