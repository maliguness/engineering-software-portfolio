<img src="../../assets/projects/excel-data-automation/cover.svg" alt="Excel Data Automation cover" width="100%">

# Excel Data Automation

<img src="../../assets/brand/status/completed-samples.svg" alt="Status: Completed samples" height="22">

**Category:** Data & Excel Automation · **Platform:** Microsoft Excel · **Period:** Nov 2026 · **Status:** Completed samples

> Two client-style Excel deliverables built on fully synthetic data: a sales-data cleaning workbook with a complete audit trail, and a formula-driven inventory dashboard. Each is checked against an independent reference calculation.

## Project Overview

These are portfolio samples for freelance data work. All names, products, suppliers and addresses are invented, and no client data is used.

- **E-commerce Sales Data Cleaning & Dashboard:** a messy order export (150 rows) is cleaned, validated and turned into a dashboard. Nothing is deleted silently.
- **Inventory Intelligence Dashboard:** a multi-warehouse stock workbook (500 stock positions, 160 products, 4 warehouses) with KPIs, charts, a reorder list and live reconciliation checks.

## Problem & Motivation

Spreadsheet clean-ups often "fix" data by guessing, and dashboards often cannot be traced back to their rows. These samples show a stricter way of working: never invent data, flag what cannot be resolved, and make every dashboard number reconcile with the underlying table.

## Key Features

- **Sales cleaning workbook:** Raw (150 rows) → Clean with a full audit trail → Final (108 reportable orders) → Dashboard with 3 charts and reconciliation checks. Each record keeps its source row, the actions taken and an include/exclude reason. Exact duplicates, conflicting duplicate order IDs, unresolved records and cancelled orders are handled explicitly, and ambiguous dates are left blank and flagged.
- **Inventory workbook:** a dashboard with 6 KPI cards, 5 native charts, a top-10 reorder list and a warehouse snapshot, backed by fact and dimension tables, editable settings, a built-in guide and about 10,000 formulas.
- **Native Excel only:** formulas and charts, with no macros, pivot caches or external links.

## Technologies

Microsoft Excel (formulas, `INDEX/MATCH`, native charts, data validation, conditional formatting) · Python generation and verification scripts (openpyxl, pandas) · a small Swift helper for preview images

## System Architecture

*Conceptual architecture diagram.*

```mermaid
flowchart LR
  GEN[Generate synthetic<br/>raw data] --> CLEAN[Clean + validate<br/>rules, audit trail]
  CLEAN --> BUILD[Build workbook<br/>formulas, charts]
  BUILD --> XL[Microsoft Excel<br/>recalculate + save]
  XL --> VER["Verify: Excel values<br/>vs reference values"]
  REF[Independent reference<br/>calculation] --> VER
  VER --> OUT[(Deliverable .xlsx<br/>+ preview images)]
```

## My Role & Contributions

- Defined the deliverables, the cleaning rules (including "never invent data" and how ambiguity is handled), the KPI definitions and the acceptance checks.
- Reviewed the workbooks in Excel.
- **AI-assisted development:** I set the requirements, architecture and acceptance criteria. AI coding agents wrote the scripts that generate and verify the workbooks, and an independent AI reviewer reviewed meaningful changes. See [AI-assisted development](../../docs/ai-assisted-development.md).

**Third-party components:** openpyxl, pandas and Pillow (open-source libraries); Microsoft Excel.

## Technical Highlights

| Workbook | Verification (Nov 2026) |
|---|---|
| Sales cleaning | 57/57 checks passed; Excel recalculated 590 formula cells with 0 differences from stored values |
| Inventory | 84/84 checks passed against pandas reference values; 26 live PASS/FAIL reconciliation checks run inside the workbook |

## Project Status & Links

**Completed samples.** Both workbooks are finished. They are samples on synthetic data, not client work. Source code is private; the workbooks can be shared on request.
