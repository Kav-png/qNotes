---
phase: 5
title: Settings + Keychain API key
status: not started
---

# Phase 5 — Settings + Keychain API key

## Goal

A Settings window/screen where the user pastes their Anthropic API key, which is stored
in the macOS Keychain (never on disk in plaintext, never in a config file), plus whatever
minimal preferences are needed to support Phase 6.

## Depends on

Phase 0 (project scaffold). Not dependent on the editor phases.

## Locked decisions relevant to this phase

- API key entered via a Settings screen, stored in macOS Keychain — no `.env` files

## Open questions — ask before starting

1. Keychain item scope: a generic Keychain item scoped to this app only (standard), or
   does it need to be shareable with anything else (e.g. a future companion CLI)? Affects
   whether to use an access group.
2. Settings UI scope for this phase: just the API key field, or should other settings
   (vault path display/change, theme, editor preferences) be built now even though
   nothing uses them yet? (Leaning toward "just what Phase 6 needs" per YAGNI, but confirm.)
3. Should the app validate the API key on entry (e.g. a test call to Anthropic) and show
   success/failure feedback, or just store it and let Phase 6's actual usage surface
   errors?
4. What should happen if no API key is set and the user tries to use an AI feature
   (Phase 6) — block the feature with a prompt to open Settings, or something else?
5. Is there a need to support multiple API keys/profiles (e.g. work vs personal), or is
   a single key sufficient for V1?

## Implementation outline (after questions are answered)

- Settings window/scene with the API key field
- Keychain read/write wrapper (Keychain Services or a minimal SPM wrapper — confirm which)
- Validation/feedback per the confirmed UX
- No-key-set handling per the confirmed UX

## Verification checklist

- [ ] Entering a key stores it in Keychain (verify via Keychain Access.app, not just app
      behavior)
- [ ] Restarting the app retrieves the previously stored key without re-prompting
- [ ] Removing/clearing the key in Settings actually deletes the Keychain item
- [ ] No API key ever appears in logs, crash reports, or any file on disk
- [ ] Behavior with no key set matches the confirmed UX (Phase 6 features blocked
      gracefully, not crashing)

## Definition of done

Phase 5 is done when the API key round-trips correctly through Keychain storage with no
plaintext persistence anywhere, ready for Phase 6 to consume.
