<img src="../../assets/projects/agent-status-bar/cover.svg" alt="Agent Status Bar cover" width="100%">

# Agent Status Bar

<img src="../../assets/brand/status/prototype.svg" alt="Status: Prototype" height="22">

**Category:** AI & Automation · **Platform:** Claude Code plugin (desktop app Code tab and terminal) · **Period:** Nov 2026 · **Status:** Prototype (v0.1.0) · **Source code:** public (MIT), [github.com/maliguness/agent-status-bar](https://github.com/maliguness/agent-status-bar)

> A small Claude Code mod that shows, in one compact bar above the prompt, what the orchestrating session and up to four subagents are doing: their task, role, model and status.

## Project Overview

When one Claude Code session delegates work to several subagents, it is hard to see at a glance who is running, on which model, and who is waiting for approval. Agent Status Bar draws a single horizontal bar above the prompt with five slots: the orchestrator plus up to four subagent runs. It only observes. It never starts agents and never calls a model.

## Problem & Motivation

I run a role-based multi-agent workflow with planner, implementation and independent reviewer agents (see [Local AI Infrastructure](../local-ai-infrastructure/)). The default interface shows subagent activity in the transcript but not as a live overview. I wanted a glanceable line that shows what is waiting on me, what is working, and which model each agent actually used.

## Key Features

- Five slots: the orchestrator and a cap of four subagent runs. Finished runs are ordered after working ones.
- A status per slot: Waiting, Working, Done, Error or Idle.
- The configured model and, when it differs, the model actually used, including detection of an external reviewer CLI's model flag.
- Reset on `/clear`, and a configurable role-label option.
- On reload, state is reconciled once against the host's agent list, so the bar does not show stale agents.

## Technologies

TypeScript / TSX · Claude Code plugin and hooks API · unit tests for the reducer and the renderer. The host's plugin API is the only dependency.

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  EV[Claude Code events<br/>spawn, turn, permission, tool use] --> LOGIC[logic.ts<br/>pure state reducer]
  DEF[Agent definition files<br/>role and model] --> LOGIC
  LIST[Host agent list<br/>reconcile on reload] --> LOGIC
  LOGIC --> UI[register.tsx<br/>bar renderer]
  UI --> BAR[Bar above the prompt<br/>5 slots]
```

The mod listens to lifecycle events (agent spawn, turn start and completion, permission requests, tool use). A pure reducer turns them into ordered slot state, and a separate render module draws the bar. Roles and models are resolved from the spawn result, the reported model usage and the agent definition files.

## My Role & Contributions

- Identified the need in my own multi-agent workflow and defined the behaviour, including the observe-only constraint and the slot and ordering rules.
- Used the mod daily and published it as open source.
- I set the requirements, architecture and acceptance criteria. AI coding agents (Claude Code) wrote most of the code under my direction and review.

## Technical Highlights

- Pure-function reducer separated from rendering, which keeps the state logic testable.
- A unit-test file of about 16 tests covers the reducer and the bar. About 1,100 lines of TypeScript/TSX including tests.
- No CI is configured yet.

## Screenshots & Demonstrations

The repository README contains a text mock-up of the bar. A screenshot from a synthetic multi-agent run is planned.

## Project Status & Links

**Prototype, v0.1.0.** Public, usable and in daily use; nothing further is scheduled.

Repository: [github.com/maliguness/agent-status-bar](https://github.com/maliguness/agent-status-bar)
