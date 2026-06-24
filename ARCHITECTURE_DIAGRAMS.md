# qNotes — Predicted Architecture & Data Flow

This describes how qNotes is **expected** to work based on the locked decisions in
`CLAUDE.md` and the phase plan in `.claude/phases/`. Nothing here is implemented yet —
this is the architecture that Phases 0–7 build toward, for understanding before any code
is written. Each phase doc still has its own unanswered open questions that will refine
these diagrams once answered.

There is **no traditional database**. The "DB" is the user's chosen vault folder on disk
— plain `.md` files are the source of truth, the same model as `quant-notes`. Keychain
holds exactly one secret (the API key). That's the entire persistence layer for V1.

---

## 1. System architecture (what exists after Phase 7)

```mermaid
flowchart TB
    subgraph App["qNotes.app (single process)"]
        UI["SwiftUI shell\n(windows, settings)"]
        Editor["TextKit 2 editor\n(Phase 2-4)"]
        Data["Vault data layer\n(Phase 1)"]
        Provider["ModelProvider protocol\n(Phase 6)"]
        Claude["ClaudeProvider\n(Phase 6)"]
        Keychain["Keychain wrapper\n(Phase 5)"]
        MCP["MCP server\n(stdio, Phase 7)"]
    end

    UI --> Editor
    Editor --> Data
    UI --> Provider
    Provider --> Claude
    Claude --> Keychain
    MCP --> Data

    Vault[("Vault folder\n*.md + frontmatter\n(on disk)")]
    Data <--> Vault

    AnthropicAPI[("Anthropic API\n(external)")]
    Claude <-->|"HTTPS"| AnthropicAPI

    MacKeychain[("macOS Keychain")]
    Keychain <--> MacKeychain

    ClaudeDesktop["Claude Desktop / Claude Code\n(external MCP client)"]
    ClaudeDesktop <-->|"stdio JSON-RPC"| MCP
```

**Reading this**: everything lives in one process (no sidecar server, per the locked
"single process" decision). The only two things crossing the process boundary are the
Anthropic API call (Phase 6) and the MCP stdio connection from an external Claude client
(Phase 7). Everything else — the vault, the editor, Keychain — is local.

---

## 2. The "database": vault folder structure

```mermaid
flowchart LR
    subgraph Vault["User-chosen vault folder (NSOpenPanel, Phase 1)"]
        N1["note-one.md"]
        N2["note-two.md"]
        N3["folder/\n  nested-note.md"]
    end

    N1 -.->|"[[note-two]]"| N2
    N2 -.->|"[[folder/nested-note|Label]]"| N3
```

Each `.md` file is structured like this (identical convention to `quant-notes`):

```mermaid
flowchart TB
    File["note-one.md"]
    File --> FM["YAML frontmatter\n---\ntags: [...]\n---"]
    File --> Body["Markdown body\nheadings, lists, callouts,\ntables, [[wiki-links]], \\( math \\)"]
```

There is no separate index/cache database for V1 — the vault is re-scanned from disk
(per whatever Phase 1 decides: full directory walk vs. lazy lookup, an open question in
that phase doc). If a later phase needs faster search across a large vault, that would be
the point to introduce a local index — explicitly **not** in scope for Phases 0–7.

---

## 3. Data flow: opening and saving a note (Phases 1–2)

```mermaid
sequenceDiagram
    actor User
    participant UI as SwiftUI shell
    participant Editor as TextKit editor
    participant Data as Vault data layer
    participant FS as Filesystem

    User->>UI: Launch app
    UI->>Data: Load remembered vault path
    Data->>FS: List *.md files
    FS-->>Data: File list
    Data-->>UI: Notes list

    User->>UI: Open a note
    UI->>Data: read(slug)
    Data->>FS: Read file bytes
    FS-->>Data: Raw markdown
    Data->>Data: Parse frontmatter + body
    Data-->>Editor: Note (frontmatter, body)
    Editor-->>User: Rendered/editable note

    User->>Editor: Type / edit
    Editor->>Data: save(note) [debounced or on blur — Phase 2 open question]
    Data->>Data: Serialize frontmatter + body
    Data->>FS: Write file
```

---

## 4. Data flow: AI feature call (Phase 6)

This is the one concrete AI feature Phase 6 will implement — exact feature TBD per that
phase's open questions (e.g. "summarize this note"). Generic shape:

```mermaid
sequenceDiagram
    actor User
    participant UI as SwiftUI shell
    participant Provider as ModelProvider protocol
    participant Claude as ClaudeProvider
    participant KC as Keychain
    participant API as Anthropic API
    participant Data as Vault data layer

    User->>UI: Trigger AI action on open note
    UI->>Data: Get full note text (no RAG/chunking — full-text context)
    Data-->>UI: Note body
    UI->>Provider: generate(prompt, context: note body)
    Provider->>Claude: (Claude is the concrete implementation)
    Claude->>KC: Get API key
    KC-->>Claude: Key (from Keychain, never plaintext on disk)
    Claude->>API: Messages request
    API-->>Claude: Response
    Claude-->>Provider: Result
    Provider-->>UI: Result
    UI-->>User: Display result (inserted into note or shown in panel — Phase 6 open question)
```

The `ModelProvider` protocol is the seam where a future local-model implementation slots
in later without touching `UI` or anything above it — that's the entire point of building
the abstraction now per the locked decision, even with only one implementation today.

```mermaid
classDiagram
    class ModelProvider {
        <<protocol>>
        +generate(prompt, context) Result
    }
    class ClaudeProvider {
        -apiKey: from Keychain
        +generate(prompt, context) Result
    }
    class FutureLocalProvider {
        <<not built yet>>
        +generate(prompt, context) Result
    }
    ModelProvider <|.. ClaudeProvider
    ModelProvider <|.. FutureLocalProvider : future phase
```

---

## 5. Data flow: MCP server exposing the vault to Claude (Phase 7)

```mermaid
sequenceDiagram
    actor ClaudeApp as Claude Desktop / Claude Code
    participant MCP as qNotes MCP server (stdio)
    participant Data as Vault data layer
    participant FS as Filesystem

    Note over ClaudeApp,MCP: Claude's config points to qNotes' MCP binary by absolute path
    ClaudeApp->>MCP: Launch process, JSON-RPC over stdio
    ClaudeApp->>MCP: tools/list
    MCP-->>ClaudeApp: [list_notes, get_note, save_note, ...] (exact set: open question)

    ClaudeApp->>MCP: tools/call get_note(slug)
    MCP->>Data: read(slug)
    Data->>FS: Read file
    FS-->>Data: Raw markdown
    Data-->>MCP: Note
    MCP-->>ClaudeApp: Note content (JSON)
```

Whether the GUI app and the MCP server are the *same* running process or two separate
binaries sharing the vault is still an open question in `07-mcp-server.md` — both
branches are drawn below.

```mermaid
flowchart LR
    subgraph OptionA["Option A: separate MCP binary"]
        GUI_A["qNotes.app (GUI)"] -->|"reads/writes"| VaultA[("Vault")]
        MCP_A["qnotes-mcp (separate binary)"] -->|"reads/writes"| VaultA
        ClaudeA["Claude Desktop"] -->|"launches + stdio"| MCP_A
    end

    subgraph OptionB["Option B: GUI app doubles as MCP server"]
        GUI_B["qNotes.app\n(--mcp-server flag)"] -->|"reads/writes"| VaultB[("Vault")]
        ClaudeB["Claude Desktop"] -->|"launches + stdio"| GUI_B
    end
```

If Option A is chosen, concurrent writes from both processes to the same file are a real
risk — that's exactly why it's called out as an open question in the Phase 7 doc rather
than assumed.

---

## 6. Architecture growth across phases

```mermaid
flowchart TB
    P0["Phase 0\nEmpty app shell"] --> P1["Phase 1\n+ Vault data layer\n(the 'DB')"]
    P1 --> P2["Phase 2\n+ TextKit editor core"]
    P2 --> P3["Phase 3\n+ Slash menu, callouts,\ntables, wiki-link nav"]
    P3 --> P4["Phase 4\n+ SwiftMath rendering"]
    P1 --> P5["Phase 5\n+ Keychain + Settings\n(independent of editor)"]
    P5 --> P6["Phase 6\n+ ModelProvider protocol\n+ ClaudeProvider\n+ Anthropic API as a source"]
    P1 --> P7["Phase 7\n+ MCP stdio server\nClaude becomes a consumer\nof the vault, not just a caller"]
    P6 -.->|"both feed"| P7

    style P0 fill:#27272a,color:#fff
    style P1 fill:#1e3a5f,color:#fff
    style P5 fill:#1e3a5f,color:#fff
    style P6 fill:#3f2d63,color:#fff
    style P7 fill:#3f2d63,color:#fff
```

Two independent tracks converge: the **editor track** (0→1→2→3→4) and the
**AI/integration track** (1→5→6, 1→7). Phase 5 doesn't depend on the editor at all — it
could in principle be built in parallel with Phase 2/3/4 if you ever wanted to
parallelize phases (not recommended given the "no skipping ahead" guardrail in the phase
skills, but worth knowing the actual dependency graph rather than assuming it's strictly
linear).

---

## 7. Where spec-kit fits

Per your decision, the phase docs above remain the source of truth for *scope and open
questions*. For each phase, spec-kit's `/speckit-specify` → `/speckit-plan` →
`/speckit-tasks` can be run to turn that phase's confirmed answers into a detailed
technical spec, implementation plan, and task breakdown before `/speckit-implement`
writes code. `.specify/memory/constitution.md` is still an unfilled template — running
`/speckit-constitution` (its own interview, not something I'll fill in for you) should
happen before the first `/speckit-specify`, since plans are checked against it.
