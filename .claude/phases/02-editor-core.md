---
phase: 2
title: TextKit markdown editor core
status: not started
---

# Phase 2 — TextKit markdown editor core

## Goal

A working `NSTextView`/TextKit 2-based editor that can open a note from Phase 1, display
and edit its raw markdown with basic syntax highlighting (headings, bold/italic, code,
links), and save changes back to disk. No slash menu, callouts, tables, or math yet —
those are Phases 3–4.

## Depends on

Phase 1 (data model/storage).

## Locked decisions relevant to this phase

- Editing surface is `NSTextView`/TextKit 2 + a custom markdown layer — not SwiftUI
  `TextEditor`, not a WebView

## Open questions — ask before starting

1. Syntax highlighting approach: live re-highlighting via `NSTextStorage` delegate
   callbacks on every keystroke, or a debounced re-parse? (Affects performance on large
   notes.)
2. Should the editor show raw markdown syntax characters at all times (e.g. `**bold**`
   visible with the asterisks), or hide/style them when not actively editing that span
   (Typora/Obsidian "live preview" style)? This is a significant scope difference.
3. Undo/redo: rely on `NSTextView`'s built-in undo manager as-is, or does anything need
   custom grouping (e.g. so a slash-menu insertion in Phase 3 undoes as one action)?
4. Autosave behavior: save on every keystroke (debounced), save on focus-loss/window
   close only, or an explicit save action? quant-study-app's behavior here wasn't
   captured at the architecture-map level — confirm rather than assume.
5. Should the editor be a single always-visible pane, or should it support split/multiple
   notes open simultaneously in this phase, or is that explicitly later?
6. Font/typography: any specific preferences (font family, size, line height) or use
   sensible system defaults for now and revisit in a polish phase?

## Implementation outline (after questions are answered)

- `NSTextView` wrapped for SwiftUI (`NSViewRepresentable`) bound to a `Note`'s body text
- Basic markdown syntax highlighting (headings, emphasis, inline code, links)
- Load/save wired to the Phase 1 data layer
- Autosave per the answered behavior above

## Verification checklist

- [ ] Opening a note loads its raw markdown body correctly into the editor
- [ ] Typing and basic formatting (headings, bold, italic, code, links) renders/highlights
      as designed
- [ ] Edits persist to disk per the confirmed autosave behavior
- [ ] Undo/redo works for basic typing and formatting actions
- [ ] No data loss on rapid open/edit/close cycles (manual stress test)

## Definition of done

Phase 2 is done when a note can be opened, edited with basic markdown highlighting, and
reliably saved back to disk — with no advanced editor features yet.
