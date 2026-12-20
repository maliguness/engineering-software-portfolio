<img src="../../assets/projects/deger/cover.svg" alt="Değer cover" width="100%">

# Değer

<img src="../../assets/brand/status/in-development.svg" alt="Status: In development" height="22">

**Category:** Mobile Applications · **Platform:** iOS (Expo / React Native) · Web (Next.js) · **Period:** Sep 2026 – present · **Source code:** private

> Shows people in Türkiye whether their savings really gained purchasing power. It separates nominal growth from inflation-adjusted (real) return, using official data sources and one canonical calculation engine.

## Project Overview

*Değer* means "value" in Turkish. In a high-inflation economy, a balance that grows in Turkish lira can still lose purchasing power. Değer answers one question: **"My money's number went up. Did my purchasing power?"**

The user picks an asset and a period. The app shows these values side by side, each labeled: nominal return, cumulative inflation, real return and purchasing-power change. It also offers a multi-asset comparison, a portfolio view with a Protection Score, and a personal-inflation estimate built from category price indices. Değer is an information tool, not investment advice.

## Problem & Motivation

People see nominal numbers but rarely the inflation-adjusted picture. The calculation is subtle: official inflation is monthly, prices are daily, and weekends, holidays and missing observations matter. A wrong number in a finance app is worse than none, so the app must be exact and clear about what it does not know.

## Key Features

- Single-asset analysis for TRY cash, USD/TRY and EUR/TRY with nominal, inflation, real and purchasing-power results.
- Multi-asset historical comparison and a portfolio with a Protection Score.
- A personal-inflation view with category price changes.
- An "Understand" guide with explainers and a glossary, and a data-sources screen.
- Accounts: e-mail sign-up with a verification code, password reset, Sign in with Apple, in-app account deletion and data export.
- Accessibility work: large text sizes and accessibility labels are tested.

## Technologies

- **Language:** TypeScript across all packages
- **Apps:** Expo / React Native with Expo Router (iOS); Next.js and React (web, maintained)
- **Backend:** a server API package; Supabase for authentication and persistence
- **Testing:** Vitest (engine, adapters, persistence, API, web, contracts), Jest (mobile), ESLint, type-checking, a secret scan
- **CI/CD:** GitHub Actions with pinned action versions and read-only permissions
- **Data:** CBRT exchange rates; official CPI series and category price indices via the CBRT EVDS service, with attribution shown in the app

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart TB
  subgraph Sources["External sources"]
    FX["CBRT exchange rates"]
    CPI["CPI and category price indices"]
  end
  Adapters["Data adapters<br/>(one per provider)"]
  Norm[("Normalized observations<br/>provider-independent model")]
  Engine["Calculation engine<br/>single source of all formulas"]
  Contracts["API contracts"]
  API["Server API"]
  Web["Web app<br/>(Next.js, maintained)"]
  Mobile["Mobile app<br/>(Expo, main focus)"]
  Account["Accounts<br/>(sign-up, Apple sign-in,<br/>deletion, export)"]
  Persist[("Persistence<br/>(Supabase)")]
  FX --> Adapters
  CPI --> Adapters
  Adapters --> Norm
  Norm --> Engine
  Engine --> API
  Contracts --> API
  API --> Web
  API --> Mobile
  API --> Account
  Account --> Persist
  API --> Persist
```

Dependencies only point downward: the engine knows nothing about providers or UI, and the apps display results without calculating. The code is a monorepo of seven packages (engine, adapters, persistence, contracts, server API, web, mobile).

## My Role & Contributions

I defined the core question, the honest-labeling rules and the asset support matrix. I wrote the calculation specification (nominal vs. real vs. purchasing power, month alignment, edge cases) and the architecture rules, planned the milestones, checked the app manually in the simulator, and accepted each phase. I also decided to focus on mobile.

**AI-assisted development.** The product decisions, requirements, specifications, acceptance gates and verification were mine. The TypeScript code and tests were written by AI coding agents (Claude Code) under my specifications, and an independent AI reviewer (OpenAI Codex, read-only) checked the finance-critical and security-critical changes. See [AI-assisted development](../../docs/ai-assisted-development.md).

## Technical Highlights

- **One canonical engine.** All financial formulas live in one package. The API, web and mobile apps import it and never re-implement a formula; a test enforces "no client-side calculation" in the mobile app.
- **Provider isolation.** Each data source has an adapter that converts the provider's format into one normalized model, so a provider change touches only its adapter.
- **Month-aligned real return.** Nominal return uses the exact selected range. Inflation and real return use the month-aligned equivalent, and the UI says so.
- **Honest asset matrix.** An asset becomes selectable only after its historical source is verified, and a derived number is never shown as measured.
- **Test results (10–11 Dec 2026):** engine 261, adapters 172, persistence 205, server API 649, web 527 and mobile 2,095 tests passed. Account deletion, data export, e-mail flows and Sign in with Apple were also checked on a staging environment with synthetic accounts.

**Known limitations**
- Only TRY cash, USD/TRY and EUR/TRY are supported; further assets such as gram gold wait for a verified historical source.
- iOS is the only validated mobile target. An Android release is not planned.

## Screenshots & Demonstrations

Screenshots of the iOS app before sign-in. Turkish-language interface; Debug build in the iPhone 17 simulator with synthetic data. The signed-in result screens (home, compare, portfolio score, personal inflation) are not shown here.

| | | |
|---|---|---|
| <img src="../../assets/projects/deger/screens/01-karsilama.png" alt="Welcome screen of the signed-out app: the Değer wordmark above a dial arc, the line asking whether your money's purchasing power is being preserved, and the Try Değer, Sign up free and Log in actions" width="100%"> | <img src="../../assets/projects/deger/screens/02-dene.png" alt="Try Değer form without sign-up: TL cash, USD/TRY and EUR/TRY selected, start and end date fields still empty, and a starting amount of 10,000 TL entered as an example input (nothing is calculated or saved)" width="100%"> | <img src="../../assets/projects/deger/screens/03-anlamak.png" alt="Understanding Değer index: short explainers on purchasing-power change, nominal versus real result, protection score, personal inflation estimate and comparison, followed by the start of a financial glossary" width="100%"> |
| Welcome | Try form | Understanding Değer |
| <img src="../../assets/projects/deger/screens/04-koruma-skoru.png" alt="Explainer for the Purchasing Power Protection Score: a 0 to 100 summary of how much purchasing power the recorded assets kept, with the statement that it is not a return and does not rank or predict" width="100%"> | <img src="../../assets/projects/deger/screens/05-kisisel-enflasyon.png" alt="Explainer for the personal inflation estimate: a weighted price-change estimate from your own weights and official category indices, stated clearly not to be official CPI" width="100%"> | <img src="../../assets/projects/deger/screens/06-veri-kaynaklari.png" alt="Data sources page: CPI from TÜİK via TCMB EVDS, personal inflation from category indices, FX from TCMB daily rates, and the statement that no number is invented when data is missing" width="100%"> |
| Protection score explainer | Personal inflation explainer | Data sources |

## Project Status & Links

In development; a closed beta is planned. Core analysis, comparison, portfolio and account features are implemented and accepted on staging. Not published in an app store. The source code is private.

<sub>Değer provides information, not investment advice.</sub>
