---
phase: 6
title: Claude provider abstraction + first AI call
status: not started
---

# Phase 6 — Claude provider abstraction + first AI call

## Goal

A provider-agnostic model interface (protocol) with Claude as its first implementation,
proven end-to-end with one real, useful AI call against an open note — not a toy "hello
world" request, but also not the full mindmap/flashcard feature set (those are future
phases, out of scope here).

## Depends on

Phase 1 (notes to act on), Phase 5 (API key from Keychain).

## Locked decisions relevant to this phase

- Model/provider layer is abstracted from day one: a protocol with Claude as the first
  (only, for now) implementation — this is the one deliberate abstraction the project
  takes on ahead of need, per your explicit "expandable to more models" goal
- RAG is deferred: this phase passes full note text directly as context, no chunking/
  embeddings

## Open questions — ask before starting

1. What should the protocol's surface actually look like — e.g. just a single
   `generate(prompt, context) -> String`, or does it need streaming
   (`AsyncSequence<String>`) from day one even though there's no UI consuming a stream
   yet?
2. What is the *one real AI call* this phase proves out? Pick something concrete and
   small enough to scope correctly — e.g. "summarize the open note," "suggest tags for
   the open note," or something else. Don't default to mindmap/flashcards — those are
   explicitly deferred.
3. Anthropic Swift SDK: is there a specific SDK/package to use, or hand-rolled HTTP calls
   to the Messages API? (No official first-party Anthropic Swift SDK is guaranteed to
   exist/be current — confirm what's actually available before committing.)
4. Error handling for AI calls: rate limits, network failures, invalid API key — what
   should the user see for each case?
5. Should there be any usage/cost visibility to the user (e.g. token count shown), or is
   that out of scope for V1?
6. Where does the result of the AI call go — inserted into the note, shown in a separate
   panel, or something else? This affects whether any new UI surface is needed in this
   phase beyond Settings.

## Implementation outline (after questions are answered)

- Define the `ModelProvider` protocol per the confirmed surface
- Implement `ClaudeProvider` conforming to it, reading the key from Phase 5's Keychain
  wrapper
- Wire up the one confirmed real use case end-to-end
- Error handling per the confirmed UX

## Verification checklist

- [ ] The confirmed AI feature works end-to-end against a real note with a real API key
- [ ] Invalid/missing API key is handled per the confirmed UX, not a crash
- [ ] Network failure and rate-limit responses are handled gracefully
- [ ] The protocol genuinely has no Claude-specific leakage in its interface (a second
      hypothetical provider could conform without changing the protocol)

## Definition of done

Phase 6 is done when one real AI feature works end-to-end through the provider
abstraction, with the abstraction verified to not leak Claude-specific details.
