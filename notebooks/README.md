# Analytics notebooks

Four modules within a single-game case study. Kaggle Notebooks is the primary Python execution environment. GitHub stores reviewed, versioned notebook code and reproducibility documentation.

- Develop in private Kaggle notebooks; do not publish raw or restricted datasets.
- Use CPU by default and GPU only when justified by the workload.
- Record runtime and package versions, input provenance and reproduction steps.
- Export sanitized .ipynb versions to the corresponding module directory; clear sensitive outputs and inspect metadata before committing.
- Keep credentials outside notebook code, outputs and Git history.

See [Project Initialization](../docs/project_initialization.md). The Kaggle workspace has not yet been configured or verified.

## Phase 00 — Setup

[00_environment_setup.ipynb](00_environment_setup.ipynb) checks Python, pandas and NumPy using synthetic test values. Import into a private Kaggle CPU notebook and run all cells. Actual runtime verification is pending.
