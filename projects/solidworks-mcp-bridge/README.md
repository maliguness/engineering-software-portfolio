<img src="../../assets/projects/solidworks-mcp-bridge/cover.svg" alt="SolidWorks MCP Bridge cover" width="100%">

# SolidWorks MCP Bridge

<img src="../../assets/brand/status/research-prototype.svg" alt="Status: Research prototype" height="22">

**Category:** AI & Engineering Automation · **Platform:** macOS host ↔ Windows 11 ARM VM · **Period:** Nov 2026 – present · **Status:** Research prototype · **Source code:** private

> A safety layer that lets an AI coding agent on a Mac work with a CAD application inside a Windows virtual machine. A default-deny policy proxy checks every tool call, argument, file path and document before it can reach the CAD system.

## Project Overview

SOLIDWORKS runs only on Windows, and my machine is an Apple-silicon Mac with a Windows 11 ARM virtual machine. This project connects Claude Code on the Mac to an open-source SOLIDWORKS MCP server inside the VM and puts my own supervisor and policy proxy in between.

The research question: can an AI agent do parametric CAD work on real engineering tasks without being able to touch anything else, such as user documents, other open files, arbitrary paths or macros?

## Problem & Motivation

A CAD MCP server typically exposes many powerful tools: open or save any file, run macros, change any open document. An agent given all of them could overwrite unsaved work, write outside a test folder through `..`, UNC paths or links, or run arbitrary code. Prompt instructions are not a safety boundary, so I enforce one in the byte stream between agent and server, whatever the model decides.

## Key Features

- **Default-deny policy proxy:** only allowlisted tools and argument keys pass; unknown tools, unknown keys and malformed JSON are rejected before they reach the server.
- **Document ownership:** the agent edits only documents it created in the current session. Documents that were already open are read-only.
- **PathGuard and LoadGuard:** writes go only to new files in a dedicated test folder, and `..`, UNC paths and links are rejected. Load-time reference checks run in the server overlay.
- **State locks:** after an uncertain or suspicious outcome (an uncertain save, suspect geometry, a suspect trim or low memory), later calls are refused until the situation is resolved.
- **Process safety:** a single-instance lease and a Windows Job Object, so stray processes die with the launcher.
- **Audit log** of every policy decision. A rejected call is never forwarded.
- **Tool coverage:** an 81-tool frozen baseline spanning document lifecycle, sketching, part features, assemblies and mates, measurement, materials and properties, part-level static simulation, drawings and export. A 94-tool candidate build is in development.

## Technologies

- **My components:** C# / .NET 10 (launcher, policy proxy, path guard, self-test); a Python supervisor and test harnesses; PowerShell build scripts.
- **Environment:** MCP (JSON-RPC over stdio), Windows COM through the upstream server, Parallels Desktop, Windows 11 ARM64, SOLIDWORKS under x64 emulation.
- **Third-party:** [`soheil-mp/solidworks-mcp`](https://github.com/soheil-mp/solidworks-mcp) (MIT) is the MCP server that talks to the CAD application over COM. I build it from a pinned upstream commit with my own server overlay, so the server in use is a modified build.

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  subgraph Mac["macOS host"]
    Agent["Claude Code<br/>(AI agent)"]
    Sup["Supervisor<br/>(Python)"]
  end
  subgraph VM["Windows 11 ARM VM"]
    subgraph Launcher["Launcher (C#), own component"]
      Lease["Lease lock<br/>Job Object"]
      Policy["Policy: default-deny allowlist<br/>document ownership, PathGuard"]
      Locks["State locks<br/>save, geometry, trim, resources"]
      Audit[("Audit log")]
    end
    Server["Upstream MCP server<br/>(third-party, MIT) + overlay"]
    CAD["CAD application<br/>(COM)"]
  end
  Agent -- "MCP, stdio" --> Sup
  Sup -- "VM command channel" --> Lease
  Lease --> Policy
  Policy --> Locks
  Policy -. "every decision" .-> Audit
  Locks -- "allowed calls only" --> Server
  Server --> CAD
```

## My Role & Contributions

- Feasibility study, security model (enforcement in the byte stream, default deny, ownership, path rules, audit) and the phase gates.
- Decisions at every freeze and candidate: what to accept, which risk to accept and what stays closed.
- I set the requirements, architecture and acceptance criteria. AI coding agents (Claude Code) wrote the supervisor, launcher, policy proxy and tests under my direction, and an independent AI reviewer (OpenAI Codex, read-only) reviewed the security-relevant changes. More in [AI-assisted development](../../docs/ai-assisted-development.md).

## Technical Highlights

The baseline was frozen on 2026-11-26. The checks below do not need the CAD application; the self-test runs against a mock server.

| Check | Result |
|---|---|
| Launcher self-test (policy, path rules, locks, malformed input) | 1878 pass / 0 fail / 4 skipped (Nov 2026) |
| Offline test suite (policy, runner and harness code) | 1236 pass; 11 known historical failures, each classified with a reason (Nov 2026) |
| Frozen-file integrity check | 286 files OK, two known legacy entries tracked separately (Dec 2026) |

## Real Usage Example: Verified CAD Automation

The bridge was used inside my private agent workspace for two real mechanical tasks: a university design assignment and a team machine-design project. They are use cases of the bridge, not separate projects.

- **Approach:** a part is created through the bridge, saved and reopened, and its volume (and mass, where recorded) is compared with values calculated independently by hand or script. A fresh-context reviewer agent checks it, and I accept or reject each part.
- **Who did what:** requirement, design and acceptance decisions were mine. In the team project the mechanical side was mine; software and electronics input came from other team members and is not claimed here. Agents prepared calculations and drove the modelling through the bridge. The final FEA studies of the assignment ran in the CAD GUI, not through the bridge.

The surrounding agent workflow is described on the [AI Engineering Studio](../ai-engineering-studio/) page. No application screenshots are shown: the windows of the VM contain local file names.

## Project Status & Links

**Research prototype.** The 81-tool baseline is frozen. A 94-tool candidate build is in development and is not part of the baseline described above. The source is private, and no public release of the bridge is planned for now.

**Known limitations:**
- Assembly simulation is experimental and not in use: an intermittent solver failure has an unknown root cause.
- PDF and DXF export cannot be cancelled. The per-job approval rule for exports is an instruction to the agent, not enforced by the launcher.
- The launcher is the only trust boundary: anything talking to the upstream server directly bypasses every rule. A short race window between the final file-absence check and the save is known.
- Fillet and trim problems are detected after the call, not prevented.
- Designed for single-user, backed-up personal use, not for distribution.

<sub>SOLIDWORKS is a trademark of Dassault Systèmes. This project is independent and not affiliated with it.</sub>
