---
phase: 3
title: Editor enhancements (slash menu, callouts, tables, wiki-links)
status: not started
---

# Phase 3 — Editor enhancements

## Goal

Bring the Phase 2 editor up to feature parity (native-Swift equivalent, not code-identical)
with quant-study-app's editor enhancements: a slash command menu, callout blocks, tables,
and clickable/navigable wiki-links. Math (LaTeX) rendering is explicitly Phase 4, not here.

## Depends on

Phase 2 (editor core), Phase 1 (wiki-link parsing already exists at the data layer).

## Locked decisions relevant to this phase

- File format note: callouts and toggles in quant-study-app use `:::callout[variant]` /
  `:::toggle Title` fenced-block syntax — confirm below whether qNotes keeps this exact
  syntax (it affects cross-compatibility with existing quant-notes content)

## Open questions — ask before starting

1. Slash menu scope: which commands does V1 actually need? (e.g. headings, bullet/numbered
   list, code block, table, callout, toggle — list out the exact set rather than assuming
   full parity with quant-study-app's menu.)
2. Callout syntax: keep `:::callout[variant]...:::` exactly, or use a different
   native-friendly syntax? Same question for toggles (`:::toggle Title...:::`).
3. Callout variants: which variants are needed (info/warning/danger/success/note/key —
   the full quant-study-app set) or a smaller set for V1?
4. Tables: full spreadsheet-like editing (add/remove row/column via toolbar, like
   quant-study-app's TableToolbar), or minimal markdown-table editing (raw pipe syntax,
   no toolbar) for V1?
5. Wiki-links: should clicking a `[[slug]]` link navigate to that note within the same
   window, open a new window, or show a hover preview? And per Phase 1's open question
   about broken links — confirm the create-on-click behavior here if not already decided.
6. Should the slash menu be triggered only by typing `/` at the start of a line (block-level
   commands), or also mid-line, and does it need fuzzy search/filtering as you type?

## Implementation outline (after questions are answered)

- Slash command menu UI + insertion logic for the confirmed command set
- Callout block parsing/rendering using the confirmed syntax
- Table editing per the confirmed scope
- Wiki-link click-to-navigate wired to the Phase 1 link resolution

## Verification checklist

- [ ] Each confirmed slash command inserts the correct block/syntax
- [ ] Callout blocks render distinctly per variant and round-trip correctly through
      save/reload (no corruption of the `:::` syntax)
- [ ] Tables can be created, edited, and saved without corrupting the markdown
- [ ] Clicking a wiki-link navigates correctly; a link to a non-existent slug behaves per
      the confirmed broken-link behavior
- [ ] All enhancements degrade gracefully on a note containing none of them (no crashes
      on plain markdown)

## Definition of done

Phase 3 is done when the confirmed slash menu, callout, table, and wiki-link-navigation
feature set all work and round-trip correctly through file save/reload.
