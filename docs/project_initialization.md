# Phase 00 — Project Initialization

**Status:** In progress  
**Baseline:** 2026-12-04  
**Repository:** [End-to-End-Mobile-Game-Analytics](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics)  
**Default branch:** `main`

## Purpose

Establish a reproducible, secure and well-documented development foundation before business analysis and dataset implementation. This phase is part of the [Project Roadmap](../ROADMAP.md), not a substitute for it.

See [Project Tracker](../PROJECT_TRACKER.md) for actionable tasks and issue references. Repository-native management does not require a separate GitHub Projects board.

## Initialization checklist

| Item | Status | Evidence or next action |
| --- | --- | --- |
| GitHub repository | Complete | Public repository initialized on main |
| README | Complete | [README.md](../README.md) |
| Repository structure | Complete | docs, data, sql, pipelines, notebooks, src, dashboards, reports and tests |
| Git ignore rules | Complete | [Gitignore](../.gitignore); manual review remains necessary |
| Collaboration guidelines | Complete (documentation) | [Contributing](../CONTRIBUTING.md), [Code Owners](../.github/CODEOWNERS), issue/PR templates and security policy |
| Data governance documentation | Complete (initial draft) | [Data Governance](data_governance.md); source permissions still need assessment |
| Initial project charter | Complete (initial draft) | [Project Charter](project_charter.md); refine in Phase 01 |
| Branch protection | Pending | main was reported unprotected at baseline; maintainer must configure and verify |
| Kaggle workspace | In progress | [Setup notebook](../notebooks/00_environment_setup.ipynb) prepared in GitHub; Kaggle draft execution observed; confirm private visibility and save a notebook version |
| Python runtime | Complete (smoke test) | Maintainer-provided screenshot shows Python 3.13.18, pandas 2.3.3, NumPy 2.1.3 and passing assertions |
| Technology configuration | Pending | Validate required tools and authentication; choose dependencies after feasibility assessment |
| Final code licensing decision | Pending | No general open-source license selected; maintain existing permission procedure |

Eight of twelve initialization checklist items have initial evidence of completion. Drafts and written policies are not proof of completed data analysis, legal clearance or enforced access controls.

## Kaggle-first development setup

The maintainer selected Kaggle Notebooks as the primary Python execution environment. Microsoft Power BI is the preferred candidate for BI. Local Python, VS Code and a virtual environment are optional.

1. Download [00_environment_setup.ipynb](../notebooks/00_environment_setup.ipynb) from GitHub. Sign in to [Kaggle](https://www.kaggle.com/code), import the notebook or copy its cells into a new notebook named `00_environment_setup`, and keep visibility private.
2. Select a CPU runtime for the initial check; enable GPU only if a later workload requires it.
3. Run the following Python smoke test and record the results (no data or credentials required).

```python
import sys
import pandas as pd
import numpy as np

print("Python:", sys.version)
print("pandas:", pd.__version__)
print("NumPy:", np.__version__)
print("Environment check:", pd.DataFrame({"value": [1, 2, 3]})["value"].sum() == 6)
```

4. Store a sanitized notebook version in GitHub after checking outputs, metadata and any embedded secrets. GitHub is the version-controlled source of project documentation and code; Kaggle is the execution workspace.
5. Confirm authorized BigQuery access and applicable data terms during feasibility assessment. The initial preferred workflow is SQL in BigQuery and import of approved, minimal analytical extracts into private Kaggle notebooks. Direct connections are optional and require separate authentication and quota verification. Never place credentials in notebook cells, outputs or datasets; use a supported secret mechanism if necessary.
6. Record package versions and add a dependency manifest once dependencies are established.

Do not upload raw player data to public Kaggle datasets. Keep notebooks and associated data private until publication rights, privacy and outputs have been reviewed.

## Observed Kaggle runtime verification — 2026-12-04

Evidence: maintainer-provided screenshot of a running Kaggle draft session showing successful execution of both environment-check cells. The screenshot was reviewed; the notebook was not independently executed by the assistant. No dataset was attached.

| Check | Observed result |
| --- | --- |
| Python version | 3.13.18 |
| pandas version | 2.3.3 |
| NumPy version | 2.1.3 |
| DataFrame row count | 3 — passed |
| pandas sum | 6 — passed |
| NumPy mean | 2.0 — passed |
| Final output | Environment verification successful. |

The basic runtime smoke test passed. These are observed versions, not pinned project dependencies. The screenshot shows a saved draft and zero saved versions; notebook visibility, accelerator configuration, and the exported executed notebook have not been verified. Save a private notebook version and review any export before publishing. No BigQuery connection, data access, Power BI configuration, or production-data validation is established by this test.

## Technology decisions

| Component | Proposed tool | Verification |
| --- | --- | --- |
| Version control | GitHub | Reviewed notebook, SQL and documentation commits |
| Development workspace | Kaggle Notebooks | Private workspace and successful runtime smoke test |
| Analytics | Python / SQL | Working packages and test query after approved access |
| Warehouse | Google BigQuery | Authorized project/dataset access and query cost controls |
| BI | Microsoft Power BI Desktop (preferred, provisional) | Confirm availability; test import of a non-sensitive aggregate table |
| Additional relational storage | PostgreSQL, if needed | Not required until a separate storage need is established |

Power BI workflow: export reviewed aggregate tables from the analytical layer, import into Power BI Desktop, define relationships and DAX measures as needed, and validate totals against SQL/Python. Publish only reviewed, permitted aggregate artifacts; keep PBIX files containing embedded data private. Direct BigQuery integration is optional and subject to later feasibility checks.

A notebook scaffold is available in GitHub, and a successful Kaggle draft runtime check was observed. Private visibility and versioning remain pending. Cloud billing, credentials, database access and Power BI installation have not been verified.

## Collaboration and repository safety

Follow [CONTRIBUTING.md](../CONTRIBUTING.md). Request written maintainer approval by email before substantive contributions. Use feature branches and pull requests. Do not commit raw datasets, personal information, credentials or restricted extracts.

The maintainer should configure branch protection or a ruleset for main, require appropriate review, and block force pushes/deletion where available. CODEOWNERS alone does not enforce approval. Ensure the settings are workable for a single-maintainer project; independent approval requirements can block the maintainer's own pull requests if no other authorized reviewer exists.

## Phase exit criteria

- Verify a private Kaggle workspace, Python runtime and sanitized notebook versioning in GitHub.
- Confirm the necessary tool configuration without exposing credentials.
- Configure and verify branch rules appropriate to the actual collaborator workflow.
- Record the maintainer's licensing decision separately from third-party data rights.
- Keep roadmap and charter consistent with the single-game scope.

## Initialization history

- [Initial README commit](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/commit/733cae55c49c3036e1e771bc9fd6fed78f4bbea7)
- [Repository scaffolding and collaboration governance](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/commit/8a72a1542d54e3f86d6e724c445b1a7)

Update this document when Kaggle setup and repository controls have been verified. See the [full roadmap](../ROADMAP.md) for subsequent phases.
