<img src="../../assets/projects/unreal-playground/cover.svg" alt="Unreal Playground cover" width="100%">

# Unreal Playground

<img src="../../assets/brand/status/early-prototype.svg" alt="Status: Early prototype" height="22">

**Category:** Game Development · Tech Art · **Platform:** Unreal Engine 5.8 (Blueprints) · Blender · **Period:** Oct 2026 · **Status:** Early prototype

> A learning sandbox for driving Unreal Engine and Blender through AI agents over MCP. Its most developed part is a scripted Blender pipeline for a stylized tree asset; the Unreal arena is an early Blueprint prototype.

## Project Overview

This project explores AI agents that work directly inside creative tools through the Model Context Protocol. On the Blender side, generator scripts build and texture a stylized oak tree in versions that can be compared side by side. On the Unreal side, a small arena level with a hero character, targets, a game mode and a HUD was set up in Blueprints.

## Problem & Motivation

I wanted to understand whether AI agents can do useful technical-art and level-setup work when connected to real editors, and where they still need human direction. A small, low-stakes project was the right place to test this before using the approach on larger work.

## Key Features

- **Blender pipeline:** scripted geometry and procedural-texture generators for a stylized oak, several versions, and about 50 comparison renders.
- **Unreal arena:** Blueprint classes for the hero, targets, arena controller, game mode and HUD, built on Unreal's Third Person template.
- About 25 stylized materials and a few hit, kill and shot sound effects.

## Technologies

Unreal Engine 5.8 (Blueprints, Enhanced Input, Lumen, Virtual Shadow Maps) · Unreal Engine MCP plugin · Blender with Blender MCP · Python generator scripts

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  subgraph Blender
    GEN[Generator scripts<br/>geometry + textures] --> BLEND[Oak versions]
    BLEND --> REN[Comparison renders]
  end
  subgraph Unreal Engine 5.8
    GM[Arena game mode] --> AC[Arena controller]
    AC --> HERO[Hero character]
    AC --> TGT[Targets]
    AC --> HUD[HUD widget]
  end
  AGENT[AI agent via MCP] --> GEN
  AGENT --> GM
  BLEND -. exported assets .-> HERO
```

## My Role & Contributions

- Chose the experiment and its scope.
- Directed the agents' work in Blender and Unreal.
- Judged the visual versions and decided which direction to keep.
- **AI-assisted development:** I set the requirements, architecture and acceptance criteria. AI coding agents, working through Blender MCP and Unreal Engine MCP, produced most of the assets, scripts and Blueprints. See [AI-assisted development](../../docs/ai-assisted-development.md).

**Third-party credits**
- Unreal Engine 5.8 and Epic's Third Person template content, including the Mannequin characters and animations, used under the Unreal Engine EULA. This content is Epic's and is not redistributed.
- Epic's Unreal Engine MCP and toolset plugins.
- The "Claude Code Game Studios" template v1.2.0 by Donchitos (MIT) for the agent workflow structure.
- Blender (GPL).

## Technical Highlights

- Versioned, scripted asset pipeline: the oak can be regenerated and compared render by render.
- Agents drive both editors through MCP, so the same workflow covers asset creation in Blender and level setup in Unreal.

## Project Status & Links

**Early prototype.** The Blender asset pipeline is the most mature part. Source code is private.

- **Implemented:** the Blender oak pipeline, the Unreal arena building blocks, materials and sound effects.
- **Planned:** verified arena gameplay.

**Known limitations:** the arena loop has not been verified end to end, and there are no automated tests.
