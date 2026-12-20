<img src="../../assets/projects/engineering-universe/cover.svg" alt="Engineering Universe cover" width="100%">

# Engineering Universe

<img src="../../assets/brand/status/research-prototype.svg" alt="Status: Research prototype" height="22">

**Category:** 3D Engineering & Reconstruction · **Platform:** Parametric CAD pipeline → iOS (planned app) · **Period:** Oct 2026 – present · **Status:** Research prototype · **Source code:** private

> A planned iPhone encyclopedia and 3D lab for mechanical systems. The current work is a research prototype: a deterministic pipeline that turns one parametric machine (a planetary gear set) into verified, app-ready 3D assets.

## Project Overview

The long-term idea is an interactive engineering reference for iPhone, where each machine is a parametric model you can explore and animate. Before building any app UI, I focused on the part that is hardest to change later: how machines are specified, generated, checked and delivered. Milestone M0 builds one machine end to end and shows that the pipeline is repeatable.

## Problem & Motivation

Educational 3D content is often hand-made, hard to update and impossible to verify. If machines are generated from specifications, they can be checked automatically (geometry, assembly, kinematics) and rebuilt identically. I wanted to find out whether that is practical before investing in an app.

## Key Features

- A parametric planetary gear set generated from a spec file (build123d / OpenCascade).
- A staged pipeline: geometry build, headless Blender assembly, USDZ/GLB normalisation, manifest with checksums, then verification against a contract including kinematic checks.
- A deliverable package with GLB, USDZ, manifest, SHA-256 sums and a determinism record.
- A "Machine Package Standard": a JSON schema with fixtures that defines what a machine package must contain, including source attribution.
- A small Swift package (`KinematicsKit`) with golden tests, and two iOS renderer spikes (RealityKit and Filament) for a renderer comparison.

## Technologies

Python generation scripts (build123d / OpenCascade, trimesh, headless Blender) · Node.js glTF tools (glTF-Transform, glTF Validator) · USDZ / glTF · Swift · RealityKit and Filament (spikes) · JSON Schema · pytest. The open-source tools are third-party; Filament (Apache-2.0) is used only in a renderer spike.

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  SPEC[Machine spec<br/>+ parametric CAD script] --> BUILD[Build geometry]
  BUILD --> BL[Blender headless<br/>assemble]
  BL --> NORM[Normalize<br/>USDZ / GLB]
  NORM --> MAN[Manifest<br/>+ checksums]
  MAN --> VER[Verify + contract<br/>+ kinematics checks]
  VER --> PKG[(Deliverable package<br/>GLB, USDZ, manifest)]
  MPS[Machine Package<br/>Standard schema] -.validates.-> PKG
  PKG --> KK[KinematicsKit<br/>Swift]
  KK --> SP[iOS renderer spikes<br/>RealityKit / Filament]
```

## My Role & Contributions

- Defined the product vision, the "spec first, verify everything" approach, the package standard and the milestone gates.
- Reviewed the pipeline evidence and decided what counts as done.
- I set the requirements, architecture and acceptance criteria. AI coding agents (Claude Code) wrote most of the code under my direction and review, and an independent AI reviewer (Codex) reviewed the milestone.

## Technical Highlights

- Pipeline test suite: 89 passed / 0 failed. Package-standard suite: 75 passed (Oct 2026).
- Determinism: 20 of 20 rebuilds produced identical hashes on one machine.

## Screenshots & Demonstrations

No screenshots yet; the app has no UI. Planned: renders of the generated gear set and a pipeline-stage diagram, using procedural content only.

## Project Status & Links

**Research prototype.** One machine has been taken through a verified, repeatable pipeline.

- **Implemented:** the pipeline, the package standard and the first machine.
- **In progress:** the final milestone acceptance is still open, and the iOS renderer is yet to be chosen; the on-device comparison has not been completed.
- **Planned:** the iOS app, further machines (about two dozen are planned; one exists), cross-machine determinism and a production texturing path.

**Known limitations:** cross-machine determinism is untested, and no renderer has been chosen yet.
