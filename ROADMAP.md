# Project Roadmap

**Project:** End-to-End Mobile Game Analytics  
**Approach:** Single-game case study  
**Current phase:** Phase 00 — Project Initialization (in progress)  
**Baseline:** 2026-12-04

This roadmap defines the development sequence, deliverables and completion criteria for the full project. It is a living plan, not a claim that the work is complete. Phases may overlap or be revisited as data feasibility and business requirements become clearer.

## Development phases

| Phase | Focus | Deliverables / completion criteria | Status |
| --- | --- | --- | --- |
| 00 | Project Initialization | Repository, documentation, collaboration controls, Kaggle development environment and licensing decision | In progress |
| 01 | Business Understanding | Approved project charter, stakeholder questions, business objectives and KPI definitions | Draft started |
| 02 | Data Feasibility Assessment | Source register, access and usage terms, coverage, schema feasibility and a go/no-go decision for each module | Planned |
| 03 | Data Understanding | Schema exploration, event inventory, data dictionary, profiling and limitations | Planned |
| 04 | Data Engineering | Reproducible data access, ingestion or extraction, transformations and quality checks | Planned |
| 05 | Data Preparation | Validated analytical tables, cleaning rules, metric definitions and relevant features | Planned |
| 06 | Data Analytics & Modeling | Four module analyses or clearly labeled alternatives where data is unavailable | Planned |
| 07 | Evaluation | Metric and model validation, statistical uncertainty, limitations and reproducibility checks | Planned |
| 08 | Business Intelligence | Reviewed aggregate dashboards (Power BI preferred) and documented KPI calculations | Planned |
| 09 | Business Recommendations | Evidence-based actions, prioritization and success measurement plan | Planned |
| 10 | Final Documentation & Publication | Reproducible instructions, executive summary, portfolio review and publication-safe artifacts | Planned |

## Phase 06 — Analytics workstreams

All four modules belong to the same game case study, not four unrelated portfolio projects.

| Module | Business question | Planned outputs |
| --- | --- | --- |
| 01 — Player Behavior & Retention | Where do players disengage, and what patterns are associated with retention? | Cohorts, funnels, engagement metrics and improvement hypotheses |
| 02 — Monetization & LiveOps | What drives revenue and event performance, if measurable? | Revenue and conversion metrics, event analysis where supported |
| 03 — Product Experimentation | How can a proposed product change be evaluated? | Valid experiment analysis if assignment data exists; otherwise an explicitly labeled test design or simulation |
| 04 — Player Feedback Intelligence | What concerns emerge from authorized feedback? | Sentiment/topic analysis, issue prioritization and limitations |

## Decision gates

- **After Phase 00:** verify the Kaggle environment, repository settings and remaining initialization decisions.
- **After Phase 02:** confirm that each source is authorized and each module is feasible. Flood-It! remains a candidate, not a finalized data source. Missing data must lead to a documented scope revision or explicitly labeled alternative, not invented findings.
- **After Phase 05:** validate grain, completeness, joins, metric denominators and observation windows before analytical use.
- **After Phase 07:** review uncertainty, leakage risks where relevant, data quality and the distinction between association and causation.
- **Before Phase 10:** verify source attribution, usage rights, privacy, reproducibility and absence of restricted records or secrets.

## Progress management

Track individual work items in [PROJECT_TRACKER.md](PROJECT_TRACKER.md) and link GitHub Issues for detailed acceptance criteria. The tracker is the operational checklist; this roadmap retains phase-level planning and decision gates.

Update the phase status and link completed artifacts when evidence is available. Statuses are Planned, Draft started, In progress, Blocked, or Complete. Documentation drafts do not count as completed analysis. No delivery dates or business improvement targets are assumed at this stage.

For the current phase checklist and verification steps, see [Project Initialization](docs/project_initialization.md). See also [Project Charter](docs/project_charter.md) and [Data Governance](docs/data_governance.md).
