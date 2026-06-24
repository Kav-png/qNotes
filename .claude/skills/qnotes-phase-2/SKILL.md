---
name: qnotes-phase-2
description: Drive Phase 2 (TextKit markdown editor core) of qNotes — ask open questions, implement, verify, mark done.
---

## User input

```text
$ARGUMENTS
```

Consider any user input above before proceeding — it may pre-answer one of the open
questions below; don't re-ask something already answered.

## What this skill does

Drives **Phase 2 — TextKit markdown editor core**, defined in
`.claude/phases/02-editor-core.md`. Read that file and `CLAUDE.md` in full before doing
anything else.

## Steps

1. Read `.claude/phases/02-editor-core.md` and `CLAUDE.md` in full.
2. Check `.claude/phases/PHASES.md` — confirm Phase 1 is `done`. If not, stop and tell the
   user; do not proceed out of order.
3. If Phase 2 is already marked `done`, confirm with the user before redoing it.
4. Ask every item in the "Open questions" section before writing any code — highlighting
   approach, live-preview vs raw-syntax display, autosave behavior, etc. Do not assume.
5. Implement only the "Implementation outline" scope: the `NSTextView`/TextKit wrapper,
   basic syntax highlighting, load/save wired to Phase 1. No slash menu, callouts, tables,
   or math — those are Phases 3–4, explicitly out of scope here.
6. Run the "Verification checklist" literally, including the manual stress test for data
   loss on rapid open/edit/close.
7. Fix any failing item before proceeding.
8. Update `02-editor-core.md` frontmatter to `status: done` and the Phase 2 row in
   `PHASES.md` to `done`.
9. Report what was built, the open-question decisions made, and confirm closure.

## Guardrails

- Never assume an answer to a listed open question.
- Do not implement Phase 3/4 features "since you're already in the editor" — flag them
  as next steps instead.
- Never mark the phase done without running the checklist for real.
