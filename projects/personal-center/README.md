<img src="../../assets/projects/personal-center/cover.svg" alt="Personal Center cover" width="100%">

# Personal Center

<img src="../../assets/brand/status/in-development.svg" alt="Status: In development" height="22">

**Category:** AI & Automation · **Platform:** macOS (SwiftUI) · **Period:** Oct 2026 – present · **Source code:** private

> A local-first macOS personal system for projects, notes, reminders and project memory. Every change goes through one audited command layer, and AI assistants connect through a local MCP server that opens no network port.

## Project Overview

Personal Center (Turkish: *Kişisel Merkez*) is a native macOS app that I am building as a single local source of truth for projects, notes and reminders, which currently live in separate tools such as Notion.

Its central design rule is **"AI-assisted, not AI-dependent"**. Every core feature works deterministically without AI. AI tools are optional clients: they read through narrow, intent-scoped tools and write only through the same validated command layer as the UI.

## Problem & Motivation

My notes, checkpoints and reminders are spread across several tools, and AI assistants could only see them through copy and paste. Giving an assistant write access to personal data is risky: a generic "update anything" tool, a local HTTP port or an untracked change can corrupt or expose it. I wanted assistants to resume a project or record a session summary, with every change attributable, reversible and auditable.

## Key Features

- Projects, notes, reminders with recurrence, waiting-for items, checkpoints, project memory and a Today hub.
- Change History with undo, trash, restore and permanent delete (permanent delete needs approval).
- Daily backups, encrypted export and restore, and a deterministic Morning Brief.
- A Notion export importer and a validated research inbox. No AI output is written to the store directly.
- A local MCP server with 13 tools: 8 intent-scoped read tools and 5 domain-specific write tools.

## Technologies

- **App:** Swift, SwiftUI, SwiftData, macOS Keychain
- **Core:** a local Swift package (`KMCore`) with domain, command, history, backup and import modules
- **MCP:** JSON-RPC over stdio on the client side, and Unix domain socket IPC between the helper and the app
- **Testing:** XCTest / Swift Testing, XCUITest, and shell- and Python-based verification scripts written with AI assistance

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  Client["MCP client<br/>(AI assistant)"] -- "stdio · JSON-RPC" --> Helper["km-mcp helper<br/>(no data, no network)"]
  subgraph App["macOS app process (store owner)"]
    GW["MCP gateway<br/>client registry · scopes · activity log"]
    UI["SwiftUI interface"]
    Cmd["Command layer<br/>single write path"]
    Store[("SwiftData store")]
    Hist[("Change History<br/>append-only audit")]
    Bak["Backups · export · restore"]
  end
  Helper -- "Unix domain socket<br/>per-client credential" --> GW
  KC[("macOS Keychain")] -.-> Helper
  UI --> Cmd
  GW --> Cmd
  Imp["Importers<br/>(Notion export, research inbox)"] --> Cmd
  Cmd --> Store
  Cmd --> Hist
  Store --> Bak
```

Per-client credentials give scoping, revocation and attribution between cooperating clients. They do not isolate the app from malware running as the same macOS user. No MCP transport listens on a network interface.

## My Role & Contributions

I wrote the requirements, product rules and architecture baseline: a single write path, the MCP trust boundary, and stop gates for real data, signing and schema changes. I chose the MCP direction (the app hosts MCP, with no daemon and no network listener) after an external technical validation and a proof of concept, and I verified each milestone.

**AI-assisted development.** Most Swift code, tests and verification scripts were written by AI coding agents under my plans and review, and an independent AI reviewer was part of each milestone. See [AI-assisted development](../../docs/ai-assisted-development.md).

## Technical Highlights

- **One write path.** UI actions, MCP calls, imports and background jobs all go through typed commands. Each write records the actor and provenance in an append-only Change History, which makes undo, trash and restore possible.
- **Local MCP without a network listener.** A small stdio helper holds no data. It talks to the running app over a Unix domain socket with a per-client credential stored in the Keychain, and the app's gateway checks the client and scope before running the same commands as the UI.
- **Narrow tools.** There is no generic insert, update or delete: writes are domain-specific (for example *add note*, *write session end*) and reads are intent-scoped (for example *resume snapshot*, a capped *search*).
- **Safe migrations.** Schema migrations V1 to V8 are each rehearsed on synthetic fixtures. A V4 to V5 rehearsal covered idempotency and rollback at four fault points and passed 35 of 35 steps (Nov 2026).
- **Tests:** about 1,100 automated test declarations cover the core, IPC protocol, MCP helper and UI.

**Known limitations**
- Personal Center is not in daily use yet. Real-data migration is deferred until the integrated product is finished, and development and testing use isolated builds with synthetic data.
- Production wiring of MCP to the real data store is off.
- The Morning Brief runs in the synthetic Debug build; its behaviour with a real scheduled trigger is not fully verified.
- Release-build behaviour and distribution signing are not verified, and the helper must be re-enrolled manually after each rebuild.

## Screenshots & Demonstrations

Screenshots from a Debug development build with a synthetic data store. The yellow banner in the app ("Test data only, real data not yet approved") is part of the build. The screens show work-in-progress UI, so details may change.

| | |
|---|---|
| <img src="../../assets/projects/personal-center/screens/01-today-hub.png" alt="Today hub with tasks, waiting-for items and projects needing attention, all sample data" width="100%"> | <img src="../../assets/projects/personal-center/screens/02-project-view.png" alt="Project view with checkpoint, recent activity and project memory, using a demo project" width="100%"> |
| Today hub | Project view with checkpoint and project memory |
| <img src="../../assets/projects/personal-center/screens/03-change-history.png" alt="Change History audit trail showing create and update entries for a demo project" width="100%"> | |
| Change History: the audit trail of every write | |

## Project Status & Links

- **Implemented:** the core, the local MCP layer, backups and migrations, covered by tests.
- **In progress:** the V1.1 release and the remaining scope of the integrated product.
- **Planned:** first daily use with real data, further research feeds, moving project memory out of Notion, and an iPhone companion with CloudKit sync (the data model is prepared; nothing is enabled).

The source code is private.
