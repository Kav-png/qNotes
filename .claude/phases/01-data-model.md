---
phase: 1
title: File-based note storage / data model
status: not started
---

# Phase 1 — File-based note storage / data model

## Goal

A Swift data layer that can open a user-chosen vault folder, list/read/write/delete
`.md` notes with YAML frontmatter, and resolve `[[wiki-links]]` between them — with no UI
yet beyond the minimum needed to pick a folder and prove it works.

## Depends on

Phase 0 (project scaffold).

## Locked decisions relevant to this phase

- Vault = a user-chosen folder via `NSOpenPanel` on first launch (Obsidian-style), not a
  fixed path
- File format identical to quant-notes: `.md` files, YAML frontmatter block, `[[slug]]` /
  `[[slug|label]]` wiki-links
- No database — direct filesystem read/write, matching the file-based model in
  `ARCHITECTURE_REFERENCE.md`

## Open questions — ask before starting

1. Sandboxing was ruled out for distribution reasons (direct distribution, not App Store),
   but should the app still use **security-scoped bookmarks** for the chosen vault folder
   so it survives app restarts without re-prompting via `NSOpenPanel` every launch? Or is
   a simple stored absolute path (re-validated on launch) acceptable for V1?
2. Should the vault be a single folder only, or should qNotes support multiple vaults
   with a switcher (even if only one is usable in V1 UI)?
3. Note identity: is the **filename** the slug (e.g. `my-note.md` → slug `my-note`), or
   does frontmatter carry an explicit `slug:` field independent of filename? quant-notes
   uses path-based slugs — confirm this carries over exactly or should differ.
4. Should qNotes support subfolders/nesting within the vault (like quant-notes' track/
   chapter structure), or is V1 a flat list of notes with no folder hierarchy?
5. Frontmatter scope for V1: just `tags`, or should other fields (created/modified
   timestamps, custom metadata) be modeled now even though nothing uses them yet?
6. File watching: should the app detect external changes to the vault (e.g. someone
   edits a note in another app, or a git pull updates files) and reload, or is that out
   of scope until a later phase?
7. What should happen on wiki-link resolution to a slug that doesn't exist yet — silently
   render as a broken link, or offer to create the note on click?

## Implementation outline (after questions are answered)

- Vault folder picker + persistence of the chosen path
- `Note` model: path/slug, frontmatter (parsed YAML), raw markdown body
- CRUD: list notes in vault, read note by slug, write/save note, delete note
- Wiki-link parser: extract `[[slug]]` / `[[slug|label]]` occurrences from a note body
- Minimal proof-of-concept UI (a plain list of note titles is enough — full editor is
  Phase 2)

## Verification checklist

- [ ] Picking a folder containing real quant-notes-style `.md` files lists them correctly
- [ ] Creating, editing, and deleting a note round-trips correctly to disk
- [ ] Frontmatter parses and serializes back without data loss or reordering corruption
- [ ] Wiki-links are correctly extracted from a note containing several `[[slug]]` and
      `[[slug|label]]` references
- [ ] Reopening the app remembers the previously chosen vault (per the bookmark/path
      decision above)
- [ ] Unit tests cover frontmatter parsing, wiki-link extraction, and CRUD round-trip

## Definition of done

Phase 1 is done when notes can be created, read, updated, and deleted against a real
folder on disk, with correct frontmatter and wiki-link parsing, verified by tests — before
any editor UI exists.
