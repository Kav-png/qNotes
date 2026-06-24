---
name: qnotes-phase-3
description: Drive Phase 3 (editor enhancements — slash menu, callouts, tables, wiki-links) of qNotes — ask open questions, implement, verify, mark done.
---

## User input

```text
$ARGUMENTS
```

Consider any user input above before proceeding — it may pre-answer one of the open
questions below; don't re-ask something already answered.

## What this skill does

Drives **Phase 3 — Editor enhancements**, defined in
`.claude/phases/03-editor-enhancements.md`. Read that file and `CLAUDE.md` in full before
doing anything else.

## Steps

1. Read `.claude/phases/03-editor-enhancements.md` and `CLAUDE.md` in full.
2. Check `.claude/phases/PHASES.md` — confirm Phases 1–2 are `done`. If not, stop and tell
   the user; do not proceed out of order.
3. If Phase 3 is already marked `done`, confirm with the user before redoing it.
4. Ask every item in the "Open questions" section before writing any code — exact slash
   command set, callout/toggle syntax, table editing scope, wiki-link click behavior. Do
   not assume parity with quant-study-app's feature set; confirm the V1 subset explicitly.
5. Implement only the confirmed scope. Math/LaTeX rendering is explicitly Phase 4 — do not
   touch it here even if a callout or table contains math.
6. Run the "Verification checklist" literally, including round-trip-through-save tests for
   callouts and tables (corruption is the main risk here).
7. Fix any failing item before proceeding.
8. Update `03-editor-enhancements.md` frontmatter to `status: done` and the Phase 3 row in
   `PHASES.md` to `done`.
9. Report what was built, the open-question decisions made, and confirm closure.

## Guardrails

- Never assume an answer to a listed open question, especially exact syntax choices —
  these are file-format decisions that are expensive to change later.
- Do not start math rendering work.
- Never mark the phase done without running the checklist for real.
