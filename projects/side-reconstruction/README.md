<img src="../../assets/projects/side-reconstruction/cover.svg" alt="Side Reconstruction cover" width="100%">

# Side Reconstruction

<img src="../../assets/brand/status/research-prototype.svg" alt="Status: Research prototype" height="22">

**Category:** 3D Engineering & Reconstruction · **Platform:** Blender (scripted) → USDZ → RealityKit app for macOS · **Period:** Oct 2026 – present · **Status:** Research prototype

> A hypothetical 3D reconstruction of the Roman theatre and agora complex at Side, Türkiye, in which every generated mesh is traced to a published source and labeled with how certain it is.

## Project Overview

Side is an ancient city on the southern coast of Türkiye with a large Roman theatre. This project rebuilds parts of the theatre complex in 3D: the seating (cavea), the arcaded façade and vaults, the entrances and circulation routes, and a street "lab" area. The models can be explored in **SideWalk**, a small RealityKit viewer app for macOS.

The focus is **traceability**. Each piece of geometry records its source and whether its dimensions are *verified*, *inferred*, *assumed* or *unknown*. Where sources disagree or are missing, the project says so instead of inventing detail. It is a research prototype and a hypothetical reconstruction, not an archaeological publication.

## Problem & Motivation

Digital reconstructions of historic buildings often look convincing while mixing measured facts with guesses, and viewers cannot tell which is which. I wanted a pipeline where measurements from the literature become structured data, geometry is generated from that data by scripts (so it can be regenerated and checked), and every part carries its evidence class into the final 3D asset.

## Key Features

- **Source tables:** measurements from published plans, sections and photographs become CSV rows, each with a source reference and an evidence class.
- **Scripted geometry:** headless Blender scripts read the tables, build the meshes and store each mesh's evidence class as a property.
- **SideWalk viewer:** one RealityKit scene per work package, per-region culling, automatic screenshots and a performance recorder.
- **Validation:** source-CSV checks, a collision test runner and fuzz tests for the source registry.

## Technologies

- **3D:** Blender (headless and through the Blender MCP server), USD/USDZ
- **Viewer:** Swift, RealityKit, XcodeGen
- **Data:** CSV source tables, JSON schemas
- **Scripting:** Python generator and validation scripts

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  Lit["Published sources<br/>(plans, sections, photos)"] --> CSV[("Source tables<br/>CSV + evidence class")]
  CSV --> Gen["Blender generator scripts<br/>(headless)"]
  Gen --> USDZ[("USDZ assets<br/>+ stats + evidence metadata")]
  USDZ --> App["SideWalk viewer<br/>RealityKit scenes"]
  App --> Shots["Automatic shots<br/>+ performance recorder"]
  Gen --> Checks["Validation<br/>CSV checks · collisions · fuzz"]
  Shots --> Reports["Work-package reports<br/>open issues"]
  Checks --> Reports
```

## My Role & Contributions

- Set the research direction: which parts of the complex to reconstruct, which sources to trust and how to treat conflicts.
- Defined the evidence-class model and the rule that every mesh must be traceable.
- Planned the work packages and reviewed the renders.
- **AI-assisted development:** I set the requirements, architecture and acceptance criteria. AI coding agents, including agent-driven Blender, implemented much of the generator scripts, the Swift viewer and the reports. See [AI-assisted development](../../docs/ai-assisted-development.md).

## Technical Highlights

- Work packages cover the cavea, gallery and arcade, façade elements, entrances and circulation, and a street lab.
- About 295 USDZ assets and 70 Swift sources (counted Nov 2026), plus placement JSON schemas with test vectors.
- About 155 work-package reports, including reports for attempts that failed.

## Screenshots & Demonstrations

Source plans, plates and photographs from the published literature are not reproduced here.

## Project Status & Links

**Research prototype.** The pipeline and viewer work, and many components are built. Source code is private.

**Known limitations**
- An integrated, fully placed reconstruction does not exist yet; placement waits for a scaled site plan.
- Open conflicts remain: an access-feasibility check for one seating level failed, the sources disagree on a key reference height, and some step dimensions and stair positions are assumed. They are labeled as such.
- Several packages are graded "partial".

<sub>This is a hypothetical reconstruction for research and portfolio purposes.</sub>
