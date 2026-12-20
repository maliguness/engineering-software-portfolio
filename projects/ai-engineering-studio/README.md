<img src="../../assets/projects/ai-engineering-studio/cover.svg" alt="AI Engineering Studio cover" width="100%">

# AI Engineering Studio

<img src="../../assets/brand/status/release-prep.svg" alt="Status: In development · release prep" height="22">

**Category:** AI & Engineering Automation · **Platform:** Claude Code plugins (verified on macOS) · **Period:** Dec 2026 – present · **Status:** In development · release prep · **Source code:** [public, Apache-2.0](https://github.com/maliguness/ai-engineering-studio) (tag v0.1.0)

> An open-source set of five Claude Code plugins that puts a gated, evidence-first workflow around AI-assisted engineering work: requirements, calculation, design, simulation planning, verification and independent review.

## Project Overview

AI Engineering Studio turns an AI coding assistant into a structured engineering workflow. An orchestrator moves work through six gates and delegates to specialist agents for mechanical, electronics and control-systems tasks. A verification plugin keeps track of what has actually been checked.

The published package has five plugins, 14 agents and 15 skills, plus project templates and installers for macOS and Windows. It is text and configuration only: no CAD, circuit-simulation or MATLAB/Simulink software, and no MCP server.

It is the published, generalised layer of a separate private agent workspace that I use on real engineering projects. This page keeps the two apart.

## Problem & Motivation

AI assistants produce engineering artefacts quickly, and just as quickly produce plausible but unsupported ones: an invented value, a "passed" check that never ran, a tool call that succeeded but returned a wrong result. I wanted working rules that make an AI-assisted session honest about what it knows, in a form other people can install without my private setup.

## Key Features

- **Gated workflow, G1 to G6:** requirements, design approval, implementation, verification, independent review, user acceptance. Gates run in order and can be reopened, never skipped.
- **Evidence discipline written into the agents:** missing inputs become open questions or labelled assumptions, never invented values. Calculation, model readings and simulation results are kept as separate evidence, and a successful tool call is not treated as proof. Anything unchecked is labelled UNVERIFIED.
- **Honest review reporting:** independent review runs through the Codex CLI when it is installed and the user consents. Otherwise the report says that no review was performed, never "pass".
- **Five plugins in one marketplace:** orchestrator, mechanical engineering, electronics, control systems and verification.
- **Restricted orchestrator:** it has no shell and no MCP tools, and can start only the agents on its allowlist.
- **Installer, uninstaller and doctor scripts** for macOS and Windows, plus optional MCP configuration templates.

## Technologies

Claude Code plugin system · Markdown agents, skills and templates · Mermaid · zsh/bash and PowerShell scripts. Third-party material is limited to reference notes and example netlists adapted from sim-plugin-ltspice (Apache-2.0). LTspice, MATLAB, Simulink, the Codex CLI and any CAD server are not included.

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart TD
  You["You<br/>(orchestrator as main agent)"] --> Orch["engineering-orchestrator<br/>gates, routing, status file"]
  Orch --> Mech["mechanical-engineering"]
  Orch --> Elec["electronics-engineering"]
  Orch --> Ctrl["control-systems"]
  Orch --> Ver["engineering-verification<br/>evidence ledger, review report"]
  subgraph Ext["Outside the repository: user-licensed, user-registered"]
    CadS["CAD server<br/>(template placeholder)"]
    LtS["LTspice server"]
    MlS["MATLAB / Simulink server"]
    Cdx["Codex CLI<br/>(optional review)"]
  end
  Mech -.-> CadS
  Elec -.-> LtS
  Ctrl -.-> MlS
  Ver -.-> Cdx
  subgraph Priv["Not published"]
    Ws["Private agent workspace<br/>(CAD bridge, project records)"]
  end
  Ws -. "role definitions rewritten, CAD rules left out" .-> Orch
```

- Agent tool lists scope each agent for convenience; they are not a security boundary, and the plugins set no permissions.
- **Published package vs. private workspace:** 12 of the 14 published agents are English rewrites of the matching role definitions in the private workspace, with the CAD-specific tool rules removed. The orchestrator, the review coordinator and the process skills are new texts. The private workspace uses the same G1 to G6 process and adds CAD rules and a connection to a CAD application, which are not published and are not a dependency of the package.

## My Role & Contributions

- Defined the problem and the gate process, and decided the release scope: what is published, what stays private, and how each capability is described.
- Set the requirements, architecture and acceptance criteria. AI coding agents (Claude Code) wrote the plugin text, scripts and documents under my direction, and an independent AI reviewer (OpenAI Codex, read-only) reviewed the meaningful changes. More in [AI-assisted development](../../docs/ai-assisted-development.md).

## Technical Highlights

- Runtime tests on macOS (Claude Code 2.1.334): all 14 agents and 15 skills are discovered, cross-plugin delegation works, allowlist refusals hold, and the review-reporting rule held in four runs. They used stand-in servers and synthetic projects and verify the workflow, not an engineering result.

## Usage Example: Multidisciplinary Engineering Workflow

A generic mechanical task passes through the gates like this:

1. **Requirements (G1):** the orchestrator asks for missing inputs and records assumptions.
2. **Hand calculations:** the mechanical agent prepares them, and they become the reference for later checks.
3. **Design plan (G2):** a design plan is presented and approved before modelling starts.
4. **FEA plan:** a finite-element plan is written together with analytic cross-checks.
5. **Implementation and verification (G3, G4):** the model is built and compared with the calculations.
6. **Independent review and acceptance (G5, G6):** a separate reviewer checks the evidence before I accept.

The same gates apply to circuit and control designs. How the CAD steps were carried out in the private workspace, and who did what, is described on the [SolidWorks MCP Bridge](../solidworks-mcp-bridge/) page. Those real examples come from the private workspace; use of the published package on real engineering projects has not been verified yet.

## Project Status & Links

**In development, release prep.** The repository is public and tagged v0.1.0.

- **Implemented:** the five plugins, installers, templates, review reporting and the verification record described above.
- **In progress:** release preparation.
- **Planned:** tests on native Windows and other Claude Code versions, and real execution tests of the circuit-simulation and MATLAB/Simulink routes. No public release of the CAD bridge is planned for now.

**Known limitations:** verified on macOS with one Claude Code version only; Windows is untested; CAD, LTspice and MATLAB/Simulink execution is not verified by the package.

Repository: [github.com/maliguness/ai-engineering-studio](https://github.com/maliguness/ai-engineering-studio)

<sub>LTspice, MATLAB, Simulink and SOLIDWORKS are trademarks of their respective owners. This project is independent and not affiliated with any of them.</sub>
