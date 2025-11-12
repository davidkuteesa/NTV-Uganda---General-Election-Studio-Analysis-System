# NTV Uganda — General Election Studio Analysis System

> **Note:** Source code is private/proprietary. This repository serves as a project overview, architecture reference, and visual showcase.

## Overview
A real-time broadcast analysis and data visualization system built for studio coverage of the Uganda General Election. Designed to ingest, validate, and display live polling-station tallies, regional breakdowns, and historical comparisons with sub-second reliability for on-air anchors and production crews.

## Key Features
* **Live Data Ingestion & Aggregation:** Automated processing of incoming constituency and district results with validation checks to prevent duplicate or malformed entries.
* **Broadcast-Ready Dashboards:** High-contrast, studio-optimized views for on-air graphics, candidate comparisons, and regional heatmaps.
* **Role-Based Workflow:** Separate interfaces for data entry operators, verification editors, and broadcast directors.
* **Failover & Caching:** Local caching and graceful fallback states to ensure uninterrupted on-air performance under heavy traffic or spotty connectivity.

## Tech Stack
* **Backend:** PHP, MySQL (PDO)
* **Frontend:** JavaScript (AJAX), HTML5, CSS3, Highcharts
* **Data Layer:** REST APIs, real-time polling/JSON feeds

## Documentation
* [System Architecture](docs/architecture.md)
* [Database Schema (Sanitized)](docs/database-schema.md)
* [Deployment & Operations](docs/deployment.md)
