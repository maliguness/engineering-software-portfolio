<img src="../../assets/projects/swingline/cover.svg" alt="Swingline cover" width="100%">

# Swingline

<img src="../../assets/brand/status/prototype.svg" alt="Status: Prototype" height="22">

**Category:** Game Development · **Platform:** Godot 4 (desktop) · **Period:** Oct 2026 · **Status:** Prototype

> A first-person grappling-hook speedrun prototype: fire a hook, swing, release to glide, and clear five checkpoints against the clock.

## Project Overview

Swingline is a greybox game prototype built as a small vertical slice in Godot. It tests a single mechanic, rope swinging with momentum carried into a glide, on a short course with checkpoints, a timer and a finish screen.

## Problem & Motivation

Swing mechanics are easy to describe and hard to tune: small changes to rope length, gravity or release speed change the whole feel. I wanted a minimal course where the mechanic could be implemented, tuned through data and checked against written acceptance criteria. I also wanted to see how far an AI-assisted game studio workflow can take a small game, from brief to stories to QA evidence.

## Key Features

- First-person movement and jump.
- Grappling hook with raycast fire, rope, swing physics, release and glide.
- Test course with platforms over a void, hookable slabs, a kill zone that respawns the player at the last checkpoint, and a finish zone.
- Five ordered checkpoints, a run timer, a HUD and a finish screen.
- All tuning values live in one Godot Resource, so the feel can be adjusted without code changes.

## Technologies

Godot 4.7 · GDScript (about 725 lines in 13 scripts) · Jolt physics · Forward+ renderer

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  CFG[Player config<br/>tuning Resource] --> PL[Player<br/>movement, jump]
  CFG --> HK[Hook<br/>fire, rope, swing, glide]
  PL --> HK
  CC[Course controller] --> CP[Checkpoint tracker]
  CC --> RT[Run timer]
  CP --> HUD[HUD]
  RT --> HUD
  CC --> FIN[Finish screen]
  KZ[Kill zone] --> CP
```

## My Role & Contributions

- Wrote the game brief and decided the core mechanic and the scope cuts.
- Set the acceptance criteria for the seven stories (movement, hook, swing physics, release and glide, test course, checkpoints, timer and finish) and reviewed the QA evidence.
- Directed the tuning.
- **AI-assisted development:** I set the requirements, architecture and acceptance criteria. AI coding agents implemented much of the game code and planning documents. See [AI-assisted development](../../docs/ai-assisted-development.md).

**Third-party credits**
- The project started from the "Claude Code Game Studios" template v1.2.0 by Donchitos (MIT license), which provides the agent and workflow structure. The template's files are the template author's work.
- Godot Engine (MIT). No asset-store art or plugins; the visuals are primitive greybox shapes.

## Technical Highlights

- Seven stories with written acceptance criteria and recorded QA evidence (screenshots and written checks) for the swing, release and glide, and test-course stories.
- In the recorded course evidence, a scripted bot completed the full course.

## Project Status & Links

**Prototype:** a playable greybox vertical slice. Source code is private.

- **Implemented:** movement, hook, swing and glide, course, checkpoints, timer, HUD and finish screen.
- **In progress:** a developer playtest to tune the feel.
- **Not in scope:** menus, multiple levels, audio, saving and gamepad support.

**Known limitations:** there are no automated game tests, and art and audio are placeholders or absent.
