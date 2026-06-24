---
name: qnotes-phase-1
description: Drive Phase 1 (file-based note storage / data model) of qNotes — ask open questions, implement, verify, mark done.
---

## User input

```text
$ARGUMENTS
```

Consider any user input above before proceeding — it may pre-answer one of the open
questions below; don't re-ask something already answered.

## What this skill does

Drives **Phase 1 — File-based note storage / data model**, defined in
`.claude/phases/01-data-model.md`. Read that file and `CLAUDE.md` in full before doing
anything else.

## Steps

1. Read `.claude/phases/01-data-model.md` and `CLAUDE.md` in full.
2. Check `.claude/phases/PHASES.md` — confirm Phase 0 is `done`. If not, stop and tell the
   user Phase 0 must complete first; do not proceed out of order.
3. If Phase 1 itself is already marked `done`, confirm with the user before redoing it.
4. Ask every item in the phase doc's "Open questions" section before writing any code.
   Do not assume answers, including ones referencing decisions from earlier phases —
   confirm rather than infer.
5. Implement only the "Implementation outline" scope — note CRUD, frontmatter parsing,
   wiki-link extraction, vault picker. Do not start editor UI work (that's Phase 2) beyond
   the minimal proof-of-concept explicitly allowed in the phase doc.
6. Run the "Verification checklist" literally, including the required unit tests — run
   them, don't just write them.
7. Fix any failing checklist item before proceeding.
8. Update `01-data-model.md` frontmatter to `status: done` and the Phase 1 row in
   `PHASES.md` to `done`.
9. Report what was built, the open-question decisions made (for the record), and confirm
   closure.

## Guardrails

- Never assume an answer to a listed open question.
- Never build editor UI beyond the explicitly-scoped minimal proof-of-concept.
- Never mark the phase done without actually running tests and the checklist.
