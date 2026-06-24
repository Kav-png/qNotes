---
name: qnotes-phase-4
description: Drive Phase 4 (SwiftMath rendering) of qNotes — ask open questions, implement, verify, mark done.
---

## User input

```text
$ARGUMENTS
```

Consider any user input above before proceeding — it may pre-answer one of the open
questions below; don't re-ask something already answered.

## What this skill does

Drives **Phase 4 — SwiftMath rendering**, defined in
`.claude/phases/04-math-rendering.md`. Read that file and `CLAUDE.md` in full before doing
anything else.

## Steps

1. Read `.claude/phases/04-math-rendering.md` and `CLAUDE.md` in full.
2. Check `.claude/phases/PHASES.md` — confirm Phases 2–3 are `done`. If not, stop and tell
   the user; do not proceed out of order.
3. If Phase 4 is already marked `done`, confirm with the user before redoing it.
4. Ask every item in the "Open questions" section before writing any code — especially
   the exact SwiftMath package/fork to pin, the inline-render integration model, and
   live-edit-vs-rendered UX. Do not silently pick a SwiftMath fork without confirming.
5. Implement only the confirmed scope: detecting `\(...\)`/`\[...\]` spans and rendering
   them via SwiftMath per the confirmed integration model.
6. Run the "Verification checklist" literally, including round-trip-through-save and the
   malformed-LaTeX error-handling case.
7. Fix any failing item before proceeding.
8. Update `04-math-rendering.md` frontmatter to `status: done` and the Phase 4 row in
   `PHASES.md` to `done`.
9. Report what was built, the open-question decisions made, and confirm closure.

## Guardrails

- Never assume an answer to a listed open question, especially the SwiftMath package
  choice — pin a specific package/version, don't leave it ambiguous.
- Never silently switch to `$` delimiters — `\( \)` / `\[ \]` only, per CLAUDE.md.
- Never mark the phase done without running the checklist for real.
