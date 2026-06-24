---
name: qnotes-phase-0
description: Drive Phase 0 (Xcode project scaffold) of qNotes — ask open questions, scaffold the project, verify, mark done.
---

## User input

```text
$ARGUMENTS
```

Consider any user input above before proceeding (e.g. it may pre-answer one of the open
questions below — don't re-ask something the user just told you).

## What this skill does

Drives **Phase 0 — Xcode project scaffold** of qNotes, defined in
`.claude/phases/00-project-scaffold.md`. Read that file in full before doing anything else.

## Steps

1. Read `.claude/phases/00-project-scaffold.md` and `CLAUDE.md` (locked decisions) in full.
2. Check `.claude/phases/PHASES.md` — if Phase 0 is already marked `done`, tell the user
   and ask whether they want to re-run/redo it rather than silently proceeding.
3. Go through every item in the "Open questions — ask before starting" section of the
   phase doc. Ask them via AskUserQuestion (or plain questions if AskUserQuestion isn't
   available) **before writing any code**. Do not infer or assume an answer to any of
   them, including ones that seem "obvious."
4. Once all open questions are answered, implement the "Implementation outline" section
   exactly as scoped — no more, no less. Do not start any work that belongs to Phase 1 or
   later (data model, editor, AI, MCP).
5. Run through the "Verification checklist" in the phase doc literally — actually build
   and run the app, don't just assert it would work.
6. If any checklist item fails, fix it before proceeding — do not mark the phase done with
   a known-failing item.
7. Once every checklist item passes, update:
   - `.claude/phases/00-project-scaffold.md` frontmatter `status: done`
   - The Phase 0 row in `.claude/phases/PHASES.md` to `done`
8. Report back to the user what was built, what was decided in the open questions (so it's
   on record), and confirm Phase 0 is closed out.

## Guardrails

- Never assume an answer to a listed open question, even if the user seems busy or the
  answer feels obvious from context.
- Never silently expand scope into later phases "while you're at it."
- Never mark the phase done without actually running the verification checklist.
