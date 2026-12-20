<img src="../../assets/projects/scanstudio/cover.svg" alt="ScanStudio cover" width="100%">

# ScanStudio

<img src="../../assets/brand/status/in-development.svg" alt="Status: In development" height="22">

**Category:** 3D Engineering & Reconstruction · **Platform:** macOS (SwiftUI app + command-line tool) · **Period:** Nov 2026 – present · **Source code:** private

> A native macOS app and CLI that turn a folder of photos into a textured USDZ model with Apple's Object Capture, built around a safe, cancellable and verifiable reconstruction pipeline.

## Project Overview

ScanStudio wraps Apple's photogrammetry API (`PhotogrammetrySession`) in a small, defensive pipeline. A user picks a folder of HEIC photos. The app inspects the input, runs the reconstruction with progress and cancellation, stages the output, publishes it atomically and validates the result before calling the run finished. A command-line tool shares the same core package, so scripted runs and the GUI behave the same way.

## Problem & Motivation

Photogrammetry runs are long, memory-heavy and easy to leave in a half-written state. A cancelled or crashed run can leave a partial model that looks valid. I wanted a desktop tool where a run is either complete and checked or clearly not, so I could use scans as inputs for other 3D work, such as reconstruction and engineering models.

## Key Features

- Input inspection of a photo folder before a run starts.
- Reconstruction through Apple Object Capture with an async event stream, progress and cancellation (with a cancel timeout).
- Staged output with atomic publish and rollback reporting; output validation and a per-run summary in timestamped run folders.
- SwiftUI interface with a photo grid, model preview, memory-pressure banner and security-scoped folder access (sandboxed app).
- A CLI front end sharing the same package.

## Technologies

Swift 6 · SwiftUI · Swift Package Manager · Apple RealityKit Object Capture (`PhotogrammetrySession`) · USDZ · XCTest / Swift Testing

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  subgraph Front["Front ends"]
    GUI["SwiftUI app<br/>session state machine"]
    CLI["scan-cli"]
  end
  subgraph ScanKit["ScanKit package"]
    IN["Input inspection"]
    OPT["Run options"]
    RUN["Reconstruction runner<br/>async events, cancel"]
    STG["Output staging<br/>atomic publish, rollback"]
    VAL["Output validation<br/>run summary"]
  end
  PH[("Photo folder")] --> IN
  GUI --> IN
  CLI --> IN
  IN --> OPT --> RUN --> STG --> VAL
  RUN --> OC["Apple Object Capture"]
  VAL --> OUT[("model.usdz + baked maps")]
```

## My Role & Contributions

I defined the product goal, the pipeline stages and the safety rules: no partial output is published, cancellation must be clean, and every run is validated. I set the milestone gates and reviewed the hardening reports before accepting each stage.

**AI-assisted development.** The product decisions, requirements, architecture choices, acceptance gates and verification were mine. Most of the code was written with AI coding agents (Claude Code) under my direction and review, and an independent AI reviewer examined the milestones.

## Technical Highlights

- The run is an explicit state machine: idle, inspecting, ready, running, cancelling, finished.
- Output goes to a staging folder first and is published with an atomic rename; a failed publish reports its rollback instead of hiding it.
- End-to-end reconstructions have been produced from a test photo set (USDZ plus baked texture, normal and ambient-occlusion maps).
- About 142 automated tests cover the core package, app logic and UI (Nov 2026).

Apple's Object Capture and RealityKit are system frameworks. Apple's sample code (HelloPhotogrammetry, Object Capture sample) is used as a reference only and is not part of my code.

## Screenshots & Demonstrations

<img src="../../assets/projects/scanstudio/screens/01-main-window-empty.png" alt="ScanStudio main window before any input is chosen: input, quality, formats and output settings" width="70%">

The main window of a Debug build before any input is chosen (the interface is currently in Turkish). Screenshots of a loaded photo set and the model preview are not shown because the source photos are personal.

## Project Status & Links

- **Implemented:** a working vertical slice with the GUI, the CLI and a hardened pipeline.
- **In progress:** a capture protocol for a reference object, including scale calibration. The protocol exists, but the capture and its scale check are not done.
- **Planned:** later quality gates, packaging and distribution.

The source code is private.
