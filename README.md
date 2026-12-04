# End-to-End Mobile Game Analytics

**Player Retention · Monetization · Product Experimentation · Player Intelligence**

**Status:** In development — Phase 00: Project Initialization. Business understanding is drafted; formal data feasibility assessment is planned.

## Overview

An independent portfolio project that simulates the responsibilities of a junior game product and data analyst in a free-to-play mobile gaming business. The goal is to translate player activity, product performance and feedback into actionable, evidence-based recommendations.

The project is designed as a **single-game case study**. Flood-It! is the proposed case study; its suitability for all modules will be evaluated before analysis. This is not an official Google or game publisher project.

## Business objectives

- Understand player engagement, progression, retention and churn.
- Evaluate monetization and live operations where supported by the data.
- Assess product changes through valid experiments or clearly labeled experimental proposals.
- Identify player concerns using authorized feedback sources and natural language processing.
- Communicate findings, limitations and recommended actions to product, revenue and live operations stakeholders.

## Project modules

| Module | Focus | Intended output |
| --- | --- | --- |
| 01 — Player Behavior & Retention | Cohorts, funnels, engagement, progression | Retention analysis and product recommendations |
| 02 — Monetization & LiveOps | Revenue, payer conversion, event performance | Business performance analysis |
| 03 — Product Experimentation | Hypotheses, experiment design, statistical inference | Experiment evaluation or proposed test plan |
| 04 — Player Feedback Intelligence | Sentiment, themes and issue prioritization | Feedback insights and product improvement proposals |

Module feasibility is conditional on data availability. Missing transaction, event, experiment or review data will be documented, not fabricated. Any simulation will be labeled as such.

## Proposed data source

[Google Analytics gaming app sample dataset (Flood-It!)](https://developers.google.com/analytics/bigquery/gaming-demo-dataset) — a publicly accessible, obfuscated sample dataset hosted in Google BigQuery.

Additional data may be considered only when its use is authorized and it relates to the same game. Sources with different observation periods or populations will not be joined at the player level without a valid, authorized linkage.

See [data sources](docs/data_sources.md) and [data governance](docs/data_governance.md).

## Proposed technology stack

| Layer | Technology | Status |
| --- | --- | --- |
| Candidate data warehouse | Google BigQuery / SQL | Data feasibility and access pending |
| Python development and analysis | Kaggle Notebooks | Selected primary execution environment; setup pending |
| Business intelligence | Microsoft Power BI Desktop | Preferred candidate; final confirmation and setup pending |
| Documentation and version control | GitHub | Repository initialized |
| Additional relational storage | PostgreSQL | Optional, only if justified |

Proposed workflow: BigQuery SQL → authorized analytical extracts → Kaggle Python notebooks → validated aggregate outputs → Power BI dashboard (if confirmed). Version SQL, sanitized notebook code, documentation and publication-safe artifacts in GitHub. Local Python, VS Code and a virtual environment are optional, not prerequisites. Keep Kaggle notebooks private during development and review their inputs, outputs and metadata before publication.

## Repository structure

| Path | Purpose |
| --- | --- |
| `docs/` | Project charter, source assessment, governance, methods and decisions |
| `data/` | Local-only data workspace; no raw data is published |
| `sql/` | Exploration, transformation and analytical queries |
| `pipelines/` | Reproducible data ingestion and transformation |
| `notebooks/` | Four analytical modules |
| `src/` | Reusable Python modules |
| `dashboards/` | Publication-safe BI artifacts |
| `reports/` | Findings and business recommendations |
| `tests/` | Data quality and code validation |

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the full eleven-phase development plan, deliverables and decision gates.

Current phase: [Phase 00 — Project Initialization](docs/project_initialization.md). The initial repository and governance documentation are in place; Kaggle workspace and runtime verification, branch protection, technology verification and the final licensing decision are pending.

## Project management

Use [PROJECT_TRACKER.md](PROJECT_TRACKER.md) to track actionable tasks, status, priorities and completion evidence, and [GitHub Issues](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/issues) for detailed task discussion. Management is repository-native; no separate GitHub Projects board is required.

## Collaboration and permissions

Interested in contributing? Please read [CONTRIBUTING.md](CONTRIBUTING.md) and contact the maintainer at [gedemoena29@gmail.com](mailto:gedemoena29@gmail.com) before undertaking changes intended for this project or requesting collaborator access. Contributions are subject to maintainer approval and review.

Public visibility does not grant unrestricted permission to reuse, modify, redistribute or commercialize the project beyond rights already granted by applicable law and GitHub's terms. No open-source license has been selected. See [CONTRIBUTING.md — Permission and onboarding](CONTRIBUTING.md#permission-and-onboarding) for the request procedure. Third-party data remains subject to its own terms.

## Data ethics

No raw player records, personal information, credentials or restricted data will be committed. Results will be presented in aggregate where possible; source attribution and analytical limitations will be documented.

## Maintainer

[GedeMoenaa](https://github.com/GedeMoenaa) · [Email](mailto:gedemoena29@gmail.com)
