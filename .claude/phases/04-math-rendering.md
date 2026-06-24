---
phase: 4
title: SwiftMath rendering
status: not started
---

# Phase 4 — SwiftMath rendering

## Goal

LaTeX math spans (`\(...\)` inline, `\[...\]` display) in a note render as native math
typesetting using SwiftMath, inline within the TextKit editor — no WebView, no KaTeX.

## Depends on

Phase 2 (editor core), Phase 3 (enhancements, so math doesn't fight the slash
menu/callout parsing).

## Locked decisions relevant to this phase

- SwiftMath (native, no WebView) for rendering
- Math delimiter convention carries over from quant-study-app: `\( ... \)` inline,
  `\[ ... \]` display — never `$` (currency/subscript collisions)

## Open questions — ask before starting

1. Rendering location: should rendered math appear as an inline `NSTextAttachment`
   (image-like, embedded in the text flow) — the realistic approach for TextKit — or is
   there a different integration model in mind?
2. Live editing of a math span: when the cursor is inside or adjacent to a `\(...\)`
   span, should it show the raw LaTeX source for editing and only re-render on cursor-exit
   (Typora-style), or always show rendered output with a separate "edit mode" toggle?
3. Error handling: if SwiftMath fails to parse a LaTeX expression (malformed input), what
   should the user see — the raw unrendered text, an inline error indicator, or something
   else?
4. Should display-mode math (`\[...\]`) be rendered larger/centered/on its own line
   distinctly from inline math, matching the visual distinction in quant-study-app?
5. SwiftMath dependency: confirm which specific package/fork to add via SPM (there are a
   few SwiftMath-derived libraries) — don't pick one silently, confirm the exact package
   and version/commit to pin.
6. LaTeX symbol autocomplete (quant-study-app's `LatexSuggest.tsx`, triggered on `\`) —
   is this in scope for Phase 4, or deferred to a later polish pass?

## Implementation outline (after questions are answered)

- Add the confirmed SwiftMath package dependency via SPM
- Detect `\(...\)` / `\[...\]` spans in the note body (reuse the detection logic concept
  from quant-study-app's placeholder-extraction approach, reimplemented natively)
- Render detected spans via SwiftMath, embedded per the confirmed integration model
- Wire live-edit / re-render behavior per the confirmed UX

## Verification checklist

- [ ] A note containing both inline and display math renders correctly inline in the
      editor
- [ ] Editing a math span and saving round-trips the raw LaTeX correctly (no mangling)
- [ ] Malformed LaTeX is handled per the confirmed error behavior, not a crash
- [ ] Performance is acceptable on a note with many math spans (no visible lag while
      typing elsewhere in the note)

## Definition of done

Phase 4 is done when LaTeX math renders correctly and natively in the editor, with editing
and error-handling behavior matching what was confirmed above.
