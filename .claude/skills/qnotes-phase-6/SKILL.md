---
name: qnotes-phase-6
description: Drive Phase 6 (Claude provider abstraction + first AI call) of qNotes — ask open questions, implement, verify, mark done.
---

## User input

```text
$ARGUMENTS
```

Consider any user input above before proceeding — it may pre-answer one of the open
questions below; don't re-ask something already answered.

## What this skill does

Drives **Phase 6 — Claude provider abstraction + first AI call**, defined in
`.claude/phases/06-claude-provider.md`. Read that file and `CLAUDE.md` in full before
doing anything else.

## Steps

1. Read `.claude/phases/06-claude-provider.md` and `CLAUDE.md` in full.
2. Check `.claude/phases/PHASES.md` — confirm Phases 1 and 5 are `done`. If not, stop and
   tell the user; do not proceed out of order.
3. If Phase 6 is already marked `done`, confirm with the user before redoing it.
4. Ask every item in the "Open questions" section before writing any code — especially
   the exact protocol surface (streaming or not), the one concrete AI feature to build,
   and which Anthropic SDK/HTTP approach to use. Do not default to mindmap/flashcards —
   those are explicitly deferred; the chosen feature must be confirmed with the user.
5. Implement only the confirmed scope: the `ModelProvider` protocol, the `ClaudeProvider`
   implementation, and the one confirmed end-to-end feature.
6. Run the "Verification checklist" literally — make a real API call with a real key, and
   sanity-check that the protocol has no Claude-specific leakage.
7. Fix any failing item before proceeding.
8. Update `06-claude-provider.md` frontmatter to `status: done` and the Phase 6 row in
   `PHASES.md` to `done`.
9. Report what was built, the open-question decisions made, and confirm closure.

## Guardrails

- Never assume an answer to a listed open question, especially which one AI feature to
  build — get explicit confirmation, don't default to something not yet in scope.
- Never let the protocol design leak Claude-specific concepts (e.g. Claude-specific
  message formats) into its public interface.
- Never mark the phase done without running the checklist for real.
