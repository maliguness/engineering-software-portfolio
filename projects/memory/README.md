<img src="../../assets/projects/memory/cover.svg" alt="Memory cover" width="100%">

# Memory

<img src="../../assets/brand/status/in-development.svg" alt="Status: In development" height="22">

**Category:** Native Applications · **Platform:** macOS (AppKit · SwiftUI) · **Period:** Dec 2026 – present · **Source code:** private

> A native macOS menu-bar app that explains what is using your memory and recommends what could be closed. It never closes anything on its own: every close needs my confirmation, and the target is re-checked first.

## Project Overview

Memory is a small menu-bar app for my own Mac. It shows memory pressure, RAM, compressed memory and swap, groups processes by app and project, and lists suggestions for what could be closed. Each suggestion comes with a plain-language reason and a class: **Safe candidate**, **Review**, or **Not suggested** (protected).

It has no network code, needs no root access, and treats Full Disk Access as optional. The interface is Turkish only, and it needs Apple Silicon and macOS 27.

## Problem & Motivation

I work with many long-running developer tools at once: AI coding sessions, MATLAB, containers, virtual machines, Xcode. Activity Monitor shows numbers but not whether a process is safe to close, and closing the wrong one loses work. I wanted a tool that **explains first, recommends conservatively, and acts only with consent**.

## Key Features

- Memory pressure, RAM, compressed memory, swap and a 30-minute trend.
- Processes grouped by app and project; Claude Code sessions with project, state, confidence level and child processes, with session memory counted once.
- Suggestions with reasons, a detail screen (who started the process, what happens if it is closed) and a confirmation step.
- Preferences: never suggest, snooze and custom names, stored locally.
- Settings: refresh interval, optional Full Disk Access status, launch at login.

## Technologies

- **Language & UI:** Swift; an AppKit status item and panel hosting SwiftUI views
- **System APIs:** libproc, Mach host statistics, sysctl, NSWorkspace, ServiceManagement
- **Dependencies:** none beyond Apple frameworks
- **Testing:** a custom verification harness compiled with `swiftc`, with isolated process-termination tests

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  subgraph Observe["Observe only"]
    Sample["Sampling<br/>libproc, Mach"]
    Ident["Identification<br/>app, session, project"]
    Detect["Detectors and signals"]
    Score["Scoring<br/>Safe, Review, Not suggested"]
    Protect["Protections"]
  end
  Prefs[("Local preferences")]
  Panel["Menu-bar panel"]
  subgraph Act["Acts only after consent"]
    Confirm["User confirmation"]
    Reread["Re-read target"]
    Gate["Audit-token gate"]
  end
  Target["One target process"]
  Sample --> Ident --> Detect --> Score --> Panel
  Protect --> Score
  Prefs --> Score
  Panel --> Confirm --> Reread
  Reread -- "changed: ask again" --> Panel
  Reread --> Gate --> Target
```

The app is a pipeline in which each stage can only make a suggestion safer, never more aggressive. Sampling is slower when the panel is closed and faster under memory pressure. Eight detectors (Claude Code, Codex, MATLAB, Parallels, Docker, Xcode, Chrome and generic runtimes) report whether a process is working, waiting or unknown, and signals such as power assertions, listening ports and input idle time refine that.

## My Role & Contributions

I defined Memory as a personal, consent-based tool and wrote its safety rules: no automatic closing, a deliberately narrow safe tier, and protections that can only add vetoes. I decided the scope (optional Full Disk Access as the only new permission, closing the whole Claude app disabled, session termination left out of V1.1) and accepted each step, including the measurements.

**AI-assisted development.** The product decisions, safety rules, acceptance gates and verification were mine. The Swift code, tests and handoff notes were written by AI coding agents under my direction, and an independent AI reviewer (OpenAI Codex, read-only) reviewed each step. See [AI-assisted development](../../docs/ai-assisted-development.md).

## Technical Highlights

- **Consent and re-read.** A close needs a confirmation. When I answer, the target is read again: if anything changed that I was not warned about, nothing is closed and the app asks again. All closes pass through one code path.
- **Audit-token signal gate.** Apps are asked to quit normally. For a helper or standalone process, the signal goes to a process identified by its kernel audit token, so a recycled PID cannot be hit. This uses an undocumented system entry point resolved at runtime; if it is unavailable, the close is refused. For this reason the app is a personal beta and is not meant for the App Store.
- **Conservative scoring.** A foreground terminal job vetoes the safe tier. The app itself, system components, AI-assistant process chains and apps I mark "never suggest" are protected.
- **Privacy by design.** Command arguments, environment variables and keys are not stored, and Claude Code session titles are held in memory only.
- **Verification (Dec 2026):** 605 model verification checks passed (identification, detectors, scoring, sessions, preferences, panel model).
- **Measured footprint (Debug build, panel closed, 31-minute run):** 0.207 % average CPU and 16.6 MB average memory. With the panel opened and closed three times, the peak was 49.3 MB. An earlier version, 1.0.2, used 14.68 MB on average and 15.26 MB at peak in a Release build.

**Known limitations**
- Release-build performance of V1.1 has not been measured yet.
- Closing a single Claude Desktop session is deliberately left out of V1.1.

## Screenshots & Demonstrations

These images are not live captures. They are rendered from the app's own views with synthetic data (made-up processes, a 16 GB Mac at 72 percent, a synthetic 30-minute history), in the Turkish interface and light appearance. A live capture would show real processes and session titles.

| | | |
|---|---|---|
| <img src="../../assets/projects/memory/screens/01-oneriler.png" alt="Memory menu bar panel with the High memory pressure card (72 percent of 16 GB, compressed memory, swap, 30-minute graph), and suggestions: Safari and a web dev server under review first, and two small safe candidates python3 and Preview with Close buttons. Synthetic data rendered from the app views, not a live capture." width="100%"> | <img src="../../assets/projects/memory/screens/02-claude-oturumlari.png" alt="Applications list with a Claude Code group expanded into sessions and child processes with their hierarchy, memory per item, a running or waiting state, project chips, and a lock on the session that cannot be closed. Synthetic data rendered from the app views, not a live capture." width="100%"> | <img src="../../assets/projects/memory/screens/03-ayrinti-inceleme.png" alt="Detail screen for Safari: who started it, what happens if closed (unsaved work may be lost), identification confirmed, closing class Review, memory in use, options to name it, never suggest or snooze, and a Close button. Synthetic data rendered from the app views, not a live capture." width="100%"> |
| Suggestions | Claude Code sessions | Detail, Review class |
| <img src="../../assets/projects/memory/screens/04-ayrinti-korunuyor.png" alt="Detail screen for TextEdit explaining why it cannot be closed: a job started by Codex is running in it, so closing is disabled, with the Protected class. Synthetic data rendered from the app views, not a live capture." width="100%"> | <img src="../../assets/projects/memory/screens/05-onay.png" alt="Confirmation dialog over the panel asking whether to close Safari, saying unsaved work may be lost and showing current memory and PID, with Cancel and Close. Nothing is sent: the harness has no quit action. Synthetic data rendered from the app views, not a live capture." width="100%"> | <img src="../../assets/projects/memory/screens/06-ayarlar.png" alt="Settings screen: refresh interval, protected apps, suggestion preference resets, optional Full Disk Access status (off), launch at login, and quit. Default state rendered from the app views, not a live capture." width="100%"> |
| Detail, Protected class | Confirmation (synthetic) | Settings |

## Project Status & Links

- **Implemented:** version 1.1.0 as a personal beta on my own Mac.
- **In progress:** final acceptance of 1.1 (a 72-hour observation run, trials on the real menu bar and Release-build performance).
- **Planned:** persistent custom names for local binaries, once they can be identified reliably.

Memory is not published or distributed. The source repository is private.
