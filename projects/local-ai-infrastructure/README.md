<img src="../../assets/projects/local-ai-infrastructure/cover.svg" alt="Local AI Infrastructure cover" width="100%">

# Local AI Infrastructure & MCP Integrations

<img src="../../assets/brand/status/in-use.svg" alt="Status: In use · personal setup" height="22">

**Category:** AI & Automation · **Platform:** macOS · Docker · MCP · **Period:** 2026 – present · **Status:** In use (personal setup) · **Source code:** private (personal configuration)

> My working environment for AI-assisted engineering: role-based coding agents with approval gates and an independent reviewer, local services in containers, and MCP connections to engineering and creative tools.

## Project Overview

Most projects in this portfolio were built inside this environment. It has three layers:

1. **Agent workflow:** one orchestrating session that delegates to planner, implementation (frontend and backend) and independent reviewer agents.
2. **Guardrails:** an approval-gate hook that blocks risky operations unless I approve them.
3. **Integrations:** MCP servers and local services in containers that connect agents to tools such as Xcode, Blender, Unreal Engine and a browser.

Custom MCP work, where I designed the server or the security boundary, has its own pages: [Personal Center](../personal-center/) (an MCP server hosted inside a native app, with no network listener) and [SolidWorks MCP Bridge](../solidworks-mcp-bridge/) (a default-deny policy proxy between an agent and CAD software).

## Problem & Motivation

AI coding agents are fast, but they will happily run destructive git commands, touch production data or review their own work. I wanted speed from agents, hard stops for anything irreversible, and a reviewer that is independent of the model that wrote the code. I also wanted local services and tool integrations that are not exposed to the network.

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart TB
  ME["Me: approvals and decisions"] --> ORCH[Orchestrator session]
  subgraph Agents
    ORCH --> PLAN[Planner agent]
    ORCH --> IMPL[Frontend / backend agents]
    ORCH --> REV[Independent reviewer<br/>Codex, read-only]
  end
  GUARD[Approval-gate hook] -. blocks or holds .-> ORCH
  GUARD -. blocks or holds .-> IMPL
  subgraph Local machine
    MCP[MCP servers<br/>Xcode, Blender, Unreal, browser]
    PC[Personal Center<br/>in-app MCP, no listener]
    N8N[n8n container<br/>event transport only]
  end
  ORCH --> MCP
  ORCH --> PC
  ORCH -- validated events --> N8N
```

## Key Features

- **Approval gates:** git writes, destructive operations, release, signing and deployment commands are blocked or held until I approve them. Commits and pushes need a one-time, time-limited grant.
- **Role separation with an independent reviewer:** only the orchestrator delegates and performs git writes. Reviews run through a different vendor's model (OpenAI Codex, read-only sandbox), so code is never approved by the model that wrote it.
- **Containerised local services:** n8n and a local Supabase stack for development and tests.
- **MCP integrations in daily use** for Xcode builds, Blender asset generation, Unreal Engine editing, research and browser checks.

## Technologies

Claude Code (agents, hooks, plugins, output styles) · OpenAI Codex CLI (reviewer) · MCP · Docker · n8n · Supabase CLI · JSON Schema · a Python guard hook.

## My Role & Contributions

**Built or authored by me**
- The role-based agent setup: agent definitions, an orchestrator output style, the delegation and approval rules and the reviewer-independence rule.
- The approval-gate guard hook: about 600 lines of Python that intercept agent tool calls and block or hold the operation classes I specified.
- [Agent Status Bar](../agent-status-bar/), a plugin that shows live agent status.
- The event contract between Personal Center and n8n: a schema-validated development-state event that n8n only transports.

**Setup of third-party tools**
- Docker, n8n, the Supabase local stack, and MCP servers for Perplexity, Chrome DevTools, Xcode, Blender and Unreal Engine's MCP plugin were installed and configured by me, not built by me.
- The Docker MCP Toolkit is installed but not yet configured; Hermes Agent (Nous Research) is installed for evaluation only.

I set the requirements, rules and acceptance checks. AI coding agents (Claude Code) wrote the guard hook and the configuration under my direction and review.

## Technical Highlights

- Reviewer independence is structural: the reviewer is a different model vendor with a read-only sandbox.
- Approvals are enforced by a hook, not by prompt instructions.
- The guard hook is not covered by automated tests; its behaviour is observed in daily use. The verified MCP security boundaries, with their tests, are documented on the [Personal Center](../personal-center/) and [SolidWorks MCP Bridge](../solidworks-mcp-bridge/) pages.

## Project Status & Links

**In use as a personal setup**, daily.
- **In progress:** moving older per-project orchestration setups to the shared global agent setup.
- **Planned:** automated tests for the guard hook and configuring the Docker MCP Toolkit.

The configuration is private. Related pages: [Agent Status Bar](../agent-status-bar/), [Personal Center](../personal-center/), [SolidWorks MCP Bridge](../solidworks-mcp-bridge/).
