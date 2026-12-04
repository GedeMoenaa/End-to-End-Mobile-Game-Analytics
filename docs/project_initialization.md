# Phase 00 — Project Initialization

**Status:** In progress  
**Baseline:** 2026-12-04  
**Repository:** [End-to-End-Mobile-Game-Analytics](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics)  
**Default branch:** `main`

## Purpose

Establish a reproducible, secure and well-documented development foundation before business analysis and dataset implementation. This phase is part of the [Project Roadmap](../ROADMAP.md), not a substitute for it.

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
| Local development environment | Pending | Clone locally and verify Git/VS Code |
| Python environment | Pending | Create virtual environment and verify interpreter |
| Technology configuration | Pending | Validate required tools and authentication; choose dependencies after feasibility assessment |
| Final code licensing decision | Pending | No general open-source license selected; maintain existing permission procedure |

Seven of twelve initialization checklist items have initial evidence of completion. Drafts and written policies are not proof of completed data analysis, legal clearance or enforced access controls.

## Local setup instructions (Windows / PowerShell)

These commands are proposed for the maintainer's local machine, not commands already executed there.

```powershell
git --version
python --version
git clone https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics.git
cd End-to-End-Mobile-Game-Analytics
git status
code .
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
python -m pip --version
```

If the repository has already been cloned, open the existing folder and use `git pull --ff-only` instead of cloning again. If PowerShell blocks activation, use the virtual environment's Python executable directly or select it in VS Code; do not weaken system security settings unnecessarily. Add a dependency manifest only when actual dependencies are known and validated.

## Technology decisions

| Component | Proposed tool | Verification |
| --- | --- | --- |
| Version control | Git / GitHub | Local Git and clean working tree |
| IDE | VS Code | Repository folder and interpreter open correctly |
| Analytics | Python / SQL | Working interpreter and test query after approved access |
| Warehouse | Google BigQuery | Authorized project/dataset access and query cost controls |
| BI | Power BI or Looker Studio | Choose after data availability and reporting requirements |
| Additional relational storage | PostgreSQL, if needed | Not required until a separate storage need is established |

No cloud billing, credentials, database access or local installations have been configured by this document.

## Collaboration and repository safety

Follow [CONTRIBUTING.md](../CONTRIBUTING.md). Request written maintainer approval by email before substantive contributions. Use feature branches and pull requests. Do not commit raw datasets, personal information, credentials or restricted extracts.

The maintainer should configure branch protection or a ruleset for main, require appropriate review, and block force pushes/deletion where available. CODEOWNERS alone does not enforce approval. Ensure the settings are workable for a single-maintainer project; independent approval requirements can block the maintainer's own pull requests if no other authorized reviewer exists.

## Phase exit criteria

- Verify local clone, Git status, VS Code and Python environment.
- Confirm the necessary tool configuration without exposing credentials.
- Configure and verify branch rules appropriate to the actual collaborator workflow.
- Record the maintainer's licensing decision separately from third-party data rights.
- Keep roadmap and charter consistent with the single-game scope.

## Initialization history

- [Initial README commit](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/commit/733cae55c49c3036e1e771bc9fd6fed78f4bbea7)
- [Repository scaffolding and collaboration governance](https://github.com/GedeMoenaa/End-to-End-Mobile-Game-Analytics/commit/8a72a1542d54e3f86d6e724c445b1a7)

Update this document when local setup and repository controls have been verified. See the [full roadmap](../ROADMAP.md) for subsequent phases.
