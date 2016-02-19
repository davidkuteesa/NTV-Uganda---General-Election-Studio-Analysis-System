# NTV Uganda — General Election Studio Analysis System

> **Note:** Source code is private/proprietary. This repository serves as a project overview, architecture reference, and visual showcase of the broadcast analytics system deployed for NTV Uganda's **2016 General Election** studio coverage.

## Overview
A real-time broadcast analysis and data visualization system built for NTV Uganda's studio coverage of the **2016 Uganda General Election**, featuring live constituency-level tracking and head-to-head race breakdowns between major presidential contenders including **Yoweri Kaguta Museveni** and **Dr. Kizza Besigye**.

Engineered to ingest, validate, and display live polling-station tallies, regional swings, and historical comparisons with sub-second reliability for on-air anchors and production crews.

## Broadcast Team Supported
The studio dashboards and live data workflows supported NTV Uganda's flagship election-night presenting team:
* **Faridah Nakazibwe** — Anchor & Studio Presenter
* **Frank Walusimbi** — Anchor & Studio Presenter
* **Joel Ssenyonyi** — News Anchor & Election Presenter *(now Member of Parliament for Nakawa West and Leader of the Opposition in the Parliament of Uganda)*

## Studio Screenshots (2016 Coverage)

| ![NTV Uganda 2016 Election Studio — Live Tally Review](screenshots/ntv_rais_2016_1.png) | ![NTV Uganda 2016 Election Studio — On-Air Analysis Desk](screenshots/ntv_rais_2016_2.png) |
|---|---|
| **Live Tally Review:** Presenters monitoring incoming district returns and head-to-head presidential projections directly from the studio interface. | **On-Air Analysis Desk:** Real-time graphical breakdown prepared for live broadcast commentary during peak election-night updates. |

| ![NTV Uganda 2016 Election Studio — Anchor Coordination](screenshots/ntv_rais_2016_3.png) | ![NTV Uganda 2016 Election Studio — Interactive Touch Display](screenshots/ntv_rais_2016_4.png) |
|---|---|
| **Anchor Coordination:** Faridah Nakazibwe, Frank Walusimbi, and Joel Ssenyonyi cross-checking verified constituency figures before going to air. | **Interactive Studio Display:** Live drilling into regional vote shares between Yoweri Kaguta Museveni and Dr. Kizza Besigye during the broadcast. |

## Key Features
* **Live Data Ingestion & Aggregation:** Automated processing of incoming constituency and district results with validation checks to prevent duplicate or malformed entries.
* **Broadcast-Ready Dashboards:** High-contrast, studio-optimized views for on-air graphics, candidate comparisons, and regional heatmaps.
* **Role-Based Workflow:** Separate interfaces for data entry operators, verification editors, and broadcast directors.
* **Historical Comparisons:** Side-by-side cycle analysis (2006–2016) to give anchors instant context during live coverage.
* **Failover & Caching:** Local JSON snapshot fallback and short-TTL caching to ensure uninterrupted on-air performance under heavy traffic or spotty connectivity.

## Tech Stack
* **Backend:** PHP, MySQL (PDO)
* **Frontend:** JavaScript (AJAX), HTML5, CSS3, Highcharts
* **Data Layer:** REST APIs, real-time polling/JSON feeds

## Documentation
* [System Architecture](docs/architecture.md)
* [Database Schema (Sanitized)](docs/database-schema.md)
* [Deployment & Operations](docs/deployment.md)

## Role & Impact
Designed and built the core architecture, database schema, and real-time studio display interfaces to support rapid, accurate election-night reporting.
