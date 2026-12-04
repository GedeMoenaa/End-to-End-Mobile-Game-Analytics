# Project Tracker

**Project:** End-to-End Mobile Game Analytics  
**Current phase:** P00 — Project Initialization  
**Last verified:** 2026-12-04  
**Management approach:** Repository-native task tracking using this file, [ROADMAP.md](ROADMAP.md), and [GitHub Issues](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/issues). No separate GitHub Projects board is required.

## Working agreement

This tracker records execution status. The roadmap describes the overall development plan; the initialization guide describes setup instructions. GitHub Issues provide detailed discussion and acceptance criteria for active tasks. Each task is part of one single-game case study. Use one issue per actionable task when detailed tracking is needed, and link completion evidence here. Do not mark work complete solely because an issue is closed.

**Statuses:** Backlog (future work), Todo (ready or near-term), In Progress (actively started), Review (awaiting validation), Done (verified deliverable). Record blockers explicitly. Priority reflects the proposed work sequence, not a deadline.

## Current work and next steps

| ID | Task | Priority | Status | Evidence / next action |
| --- | --- | --- | --- | --- |
| P00-01 | Initialize repository and governance documentation | High | Done | [Issue #1](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/issues/1); initial drafts and repository structure exist |
| P00-02 | Configure branch protection and collaboration controls | High | Todo | [Issue #2](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/issues/2) is closed, but main is reported unprotected; verify/configure before treating as complete |
| P00-03 | Set up private Kaggle workspace and verify Python runtime | High | In Progress | [Issue #3](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/issues/3); [setup notebook](notebooks/00_environment_setup.ipynb) prepared; runtime smoke test passed on 2026-12-04 ([observed results](docs/project_initialization.md#observed-kaggle-runtime-verification--2026-12-04)); privacy, saved version and sanitized export pending |
| P00-04 | Verify technology configuration | High | Todo | Confirm required tools and Power BI availability; keep credentials outside Git; data access belongs to P02 |
| P00-05 | Record final code licensing decision | High | Todo | Document maintainer decision separately from third-party data rights |
| P01-01 | Finalize business understanding and KPI definitions | High | Review | [Draft charter](docs/project_charter.md) and [business understanding](docs/business_understanding.md); refine questions, metrics, denominators and stakeholder goals |
| P02-01 | Assess dataset feasibility and authorized use | High | Todo | Verify Flood-It! access, source terms, coverage and each module's data requirements; record go/no-go decisions |

## Development backlog

| ID | Task | Priority | Status | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P03-01 | Profile game telemetry and create data dictionary | High | Backlog | Document schema, event inventory, grain, coverage, missingness, duplicates and limitations |
| P04-01 | Build reproducible extraction and quality pipeline | Medium | Backlog | Approved SQL, minimal extracts, provenance, cost controls and data checks |
| P05-01 | Prepare validated analytical datasets | High | Backlog | Validated grain, joins, time windows, transformations and KPI inputs |
| P06-01 | Analyze player behavior and retention | High | Backlog | Cohorts, funnels, engagement metrics, hypotheses and recommendations |
| P06-02 | Analyze monetization and live operations | Medium | Backlog | Reconciled revenue and conversion KPIs; event analysis only if supported |
| P06-03 | Evaluate product experimentation | Medium | Backlog | Valid experimental analysis or clearly labeled proposed test/simulation |
| P06-04 | Analyze player feedback intelligence | Medium | Backlog | Authorized same-game feedback, validated NLP methods, issue prioritization |
| P07-01 | Evaluate analytical results and reproducibility | High | Backlog | Validate metrics, uncertainty, assumptions, causality limits and leakage where relevant |
| P08-01 | Build integrated BI dashboard | Medium | Backlog | Power BI preferred; reviewed aggregate outputs and reconciled KPI totals |
| P09-01 | Develop business recommendations | Medium | Backlog | Prioritized actions, evidence, limitations and success measurement plan |
| P10-01 | Finalize documentation and publish portfolio | Medium | Backlog | Reproduction steps, executive summary, rights/privacy checks and safe artifacts |

## Completion workflow

1. Select the next task after checking dependencies and decision gates in the roadmap.
2. Create or reference its GitHub Issue if additional task discussion is needed.
3. Work in Kaggle, BigQuery or Power BI as appropriate; commit reviewed code and documentation to GitHub.
4. Validate acceptance criteria and link evidence. Review sensitive outputs before publication.
5. Close the issue when appropriate, mark the task Done in this tracker, and update phase status in the roadmap.

Do not publish restricted raw records, credentials or embedded sensitive dashboard data. Follow [Data Governance](docs/data_governance.md) and [Contributing](CONTRIBUTING.md).

No target dates, collaborator assignments or effort estimates have been committed; add them only when agreed. The tracker is a Markdown document updated by commits, not an automatically synchronized Kanban board.
