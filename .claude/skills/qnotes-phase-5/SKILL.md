---
name: qnotes-phase-5
description: Drive Phase 5 (Settings + Keychain API key) of qNotes — ask open questions, implement, verify, mark done.
---

## User input

```text
$ARGUMENTS
```

Consider any user input above before proceeding — it may pre-answer one of the open
questions below; don't re-ask something already answered.

## What this skill does

Drives **Phase 5 — Settings + Keychain API key**, defined in
`.claude/phases/05-settings-keychain.md`. Read that file and `CLAUDE.md` in full before
doing anything else.

## Steps

1. Read `.claude/phases/05-settings-keychain.md` and `CLAUDE.md` in full.
2. Check `.claude/phases/PHASES.md` — confirm Phase 0 is `done` (this phase has no
   dependency on the editor phases). If not, stop and tell the user.
3. If Phase 5 is already marked `done`, confirm with the user before redoing it.
4. Ask every item in the "Open questions" section before writing any code — Keychain
   access-group scope, settings UI scope, key-validation behavior, no-key-set behavior.
   Do not assume.
5. Implement only the confirmed scope. Do not build out a full Settings app with
   speculative preferences beyond what's confirmed.
6. Run the "Verification checklist" literally — including manually checking Keychain
   Access.app to confirm the item is actually stored there, not just that the app
   "seems to work."
7. Fix any failing item before proceeding.
8. Update `05-settings-keychain.md` frontmatter to `status: done` and the Phase 5 row in
   `PHASES.md` to `done`.
9. Report what was built, the open-question decisions made, and confirm closure.

## Guardrails

- Never assume an answer to a listed open question.
- Never let an API key touch disk in plaintext, a log, or a crash report — verify this,
  don't just assume Keychain usage guarantees it.
- Never mark the phase done without running the checklist for real.
