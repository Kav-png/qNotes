---
phase: 0
title: Xcode project scaffold
status: not started
---

# Phase 0 — Xcode project scaffold

## Goal

A buildable, runnable, empty native macOS app named qNotes, with project structure in
place for everything later phases need (SPM dependencies, app icon placeholder, basic
window), and nothing else.

## Depends on

Nothing — this is the first phase.

## Locked decisions relevant to this phase

- macOS 14 (Sonoma)+, Swift Package Manager only
- Bundle ID `com.kav.qnotes`, display name "qNotes"
- Native Swift/SwiftUI app shell (AppKit allowed where needed)
- Logo is a placeholder only (final "qN" mark not ready) — do not attempt to design a
  real icon in this phase

## Open questions — ask before starting

These were not covered in the original Q&A and must be confirmed before scaffolding:

1. Project structure: single Xcode project with SwiftPM local packages for modules
   (e.g. `QNotesCore`, `QNotesEditor` as local SPM packages inside the repo), or a flatter
   single-target app with folders only? (Affects how cleanly later phases separate
   concerns, e.g. isolating the editor or the MCP server as testable units.)
2. Should this repo use Xcode's default `.xcodeproj`, or `xcodegen`/`tuist`-style
   project generation from a manifest (avoids merge-conflict-prone `.xcodeproj` files in
   git)?
3. Is there an existing Apple Developer account/Team ID to set as the code signing team,
   or should signing be left unconfigured (Development-only, ad-hoc) until distribution
   is actually being prepared?
4. App window: single-window document-style app (one vault, one main window, like a
   typical Mac note app), or multi-window from the start?
5. Should CI (e.g. GitHub Actions running `xcodebuild`) be set up now, or deferred until
   there's actual code worth testing in CI?

## Implementation outline (after questions are answered)

- Scaffold the Xcode project / SPM package structure per the answers above
- Set bundle ID, display name, deployment target (macOS 14)
- Add a placeholder app icon asset (clearly marked TBD)
- Confirm the app launches to an empty window
- Add `.gitignore` appropriate for Xcode (e.g. `.build/`, `DerivedData/`, `xcuserdata/`)
- Commit the scaffold

## Verification checklist

- [ ] `xcodebuild -scheme qNotes build` (or equivalent) succeeds with zero warnings on a
      clean checkout
- [ ] App launches and shows an empty window with the correct title "qNotes"
- [ ] Bundle ID and version are correct in Info.plist / project settings
- [ ] Repo's `.gitignore` keeps build artifacts out of git
- [ ] No code from later phases (editor, storage, AI, MCP) has leaked into this phase

## Definition of done

Phase 0 is done when the app builds and runs from a clean clone with no scope beyond an
empty, correctly-identified window, and `PHASES.md` is updated to mark this phase
complete.
