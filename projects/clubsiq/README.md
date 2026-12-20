<img src="../../assets/projects/clubsiq/cover.svg" alt="ClubsIQ cover" width="100%">

# ClubsIQ

<img src="../../assets/brand/status/release-prep.svg" alt="Status: In development · release prep" height="22">

**Category:** Mobile Applications · **Platform:** iOS (SwiftUI) · **Period:** Oct 2026 – present · **Source code:** private

> A native iOS app that calculates, stores, compares and plans player builds for the Clubs mode of a football video game. All calculations run through one deterministic, tested engine; the underlying cost data comes from community research and is not verified in-game.

## Project Overview

ClubsIQ is an independent companion app for the Clubs mode of EA SPORTS FC™ 27. It has three parts, all built on the same Swift calculation engine:

- **Calculator:** choose an archetype and a level from 1 to 70, spend Archetype Points (AP), and add Mastery and AMP bonuses without changing the AP spent.
- **Library:** save builds, share them as versioned codes or a card image, and compare two builds side by side.
- **Advisor:** describe a goal in English or Turkish and get a deterministic plan that runs on the device.

Version 1.0 is free, has no ads, needs no account and keeps all data on the device. The interface is available in English and Turkish.

## Problem & Motivation

Players spend a limited budget of points across many attributes, archetypes and PlayStyles. In-game menus make planning and comparing hard. I wanted repeatable calculations, builds that can be saved, shared and compared offline, and no guessed values where the data is not known.

## Key Features

- Calculator for 10 of 11 field archetypes, levels 1–70 (up to 1,869 AP), with a budget gauge, Skill Moves and Weak Foot.
- PlayStyles, PlayStyle+, specializations and the AcceleRATE type, with a Mastery profile and manual AMPs.
- Library with save, edit, delete, versioned share codes with import checks, comparison and a share card.
- Advisor: free-text goals, a confirmation step, results and a handoff to the Calculator.
- English and Turkish localization, light and dark appearance, Dynamic Type and VoiceOver support.

## Technologies

- **Language & UI:** Swift, SwiftUI; **persistence:** SwiftData
- **Engine:** a local Swift package with four modules (Engine, BuildCode, Advisor, Intent)
- **Testing:** Swift Testing, XCTest / XCUITest, golden and determinism tests
- **Project tooling:** XcodeGen, String Catalog (EN/TR)

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  subgraph App["iOS app (SwiftUI)"]
    Calc["Calculator & Mastery profile"]
    Lib["Build Library<br/>SwiftData"]
    Adv["Advisor flow"]
  end
  subgraph Pkg["Calculation engine (Swift package)"]
    Intent["Intent<br/>text to structured goal<br/>(cannot produce numbers)"]
    Advisor["Advisor<br/>deterministic planning"]
    Engine["Engine<br/>versioned rulesets & costs"]
    Code["BuildCode<br/>share codes & comparison"]
  end
  Data[("Ruleset data")]
  Calc --> Engine
  Lib --> Code
  Code --> Engine
  Adv --> Intent
  Adv --> Advisor
  Advisor --> Engine
  Engine --> Data
```

The UI only displays values the engine produced. The Intent module does not depend on the Engine, so text parsing cannot invent costs.

## My Role & Contributions

I defined the product scope, the data policy and the release decisions, and I made the store declarations myself. On the technical side I designed the architecture: an engine separate from the app, versioned rulesets and build schemas, the share-code format and the advisor boundaries. I also accepted each milestone.

**AI-assisted development.** The product decisions, requirements, architecture choices, acceptance criteria and verification were mine. Most of the Swift code, tests and store metadata were written by AI coding agents (Claude Code) under my plans and review, and an independent AI reviewer (OpenAI Codex, read-only) reviewed the milestones. See [AI-assisted development](../../docs/ai-assisted-development.md).

## Technical Highlights

- **One engine, many screens.** All cost rules live in one package; the Calculator, Library and Advisor never calculate on their own.
- **Deterministic advisor.** Text becomes a structured intent, and every cost then comes from the engine. Steps the engine cannot price are reported separately instead of being estimated.
- **Local-first library.** Builds are stored with SwiftData and shared as versioned codes, with older builds migrated by schema.
- **Test results (Nov 2026, before the final 1.0 features):** 512 of 512 engine tests passed, including a 100-run determinism check, and 333 of 333 app unit tests passed.

**Known limitations**
- Cost data comes from community research and is not verified in-game.
- The Target archetype and goalkeepers are not available yet.

## Screenshots & Demonstrations

Screenshots of the current UI from a Debug build in the iOS Simulator, with synthetic builds and a synthetic Mastery profile. The last row shows the Turkish interface; its saved builds have Turkish names because the demo data does.

| | | |
|---|---|---|
| <img src="../../assets/projects/clubsiq/screens/01-calculator-level70.png" alt="ClubsIQ Calculator with a Magician build at level 70: 1,819 of 1,869 Archetype Points left, spent, budget and level readouts, Skill Moves and Weak Foot steppers" width="100%"> | <img src="../../assets/projects/clubsiq/screens/02-attribute-detail.png" alt="Shooting attributes of a level 70 build with start values, AP cost per change, and Finishing shown as 83 because of a Mastery bonus of +4" width="100%"> | <img src="../../assets/projects/clubsiq/screens/03-playstyles-accelerate.png" alt="AcceleRATE shown as Controlled, with a PlayStyles card: 2 of 30 PlayStyles open, signature PlayStyle+ entries, per-category counts and a note that bonuses are not counted" width="100%"> |
| Calculator, level 70 | Attribute detail with a Mastery bonus | AcceleRATE and PlayStyles |
| <img src="../../assets/projects/clubsiq/screens/04-mastery-profile.png" alt="Mastery profile screen listing archetypes with None, 10, 30 and 55 level pickers; Finisher at 55 shows Composure +2 and Finishing +4, with a note that bonuses add to shown values only" width="100%"> | <img src="../../assets/projects/clubsiq/screens/05-advisor-composer.png" alt="Advisor composer with the text fast dribbling winger, example chips, a note that matching runs on the device, and a list of play styles to start from" width="100%"> | <img src="../../assets/projects/clubsiq/screens/06-advisor-results.png" alt="Advisor result: best match Spark, 961 of 962 AP, 10 archetypes can answer, play style Winger, an alternative with attribute changes such as Agility 75 to 88 and an Open in Calculator button" width="100%"> |
| Mastery profile | Advisor input | Advisor results |
| <img src="../../assets/projects/clubsiq/screens/07-library-tr.png" alt="Turkish Build Library with five saved builds, each showing archetype, level, AcceleRATE state, open PlayStyle count and AP left" width="100%"> | <img src="../../assets/projects/clubsiq/screens/08-compare-tr.png" alt="Turkish comparison sheet of two level 40 builds with per-attribute values and B minus A differences, shown as a sheet over the dimmed app" width="100%"> | <img src="../../assets/projects/clubsiq/screens/09-advisor-results-tr.png" alt="Turkish Advisor result: best match Finisher, 962 of 962 AP, 9 archetypes can answer, attribute increases with AP costs" width="100%"> |
| Library (Turkish UI) | Compare (Turkish UI) | Advisor results (Turkish UI) |

## Project Status & Links

Submitted to App Store review on 2026-12-20; waiting for review, not yet available. The source code is private.

<sub>ClubsIQ is an unofficial, independent project. It is not affiliated with, endorsed by or connected to Electronic Arts or its licensors, and it contains no game logos or imagery. EA SPORTS FC is a trademark of Electronic Arts Inc.</sub>
