# Analytics notebooks

Four modules within a single-game case study. Kaggle Notebooks is the primary Python execution environment. GitHub stores reviewed, versioned notebook code and reproducibility documentation.

- Develop in private Kaggle notebooks; do not publish raw or restricted datasets.
- Use CPU by default and GPU only when justified by the workload.
- Record runtime and package versions, input provenance and reproduction steps.
- Export sanitized .ipynb versions to the corresponding module directory; clear sensitive outputs and inspect metadata before committing.
- Keep credentials outside notebook code, outputs and Git history.

See [Project Initialization](../docs/project_initialization.md). A working Kaggle draft session was observed; privacy and saved version remain pending.

## Phase 00 — Setup

[00_environment_setup.ipynb](00_environment_setup.ipynb) checks Python, pandas and NumPy using synthetic test values. Import into a private Kaggle CPU notebook and run all cells. The runtime smoke test passed on 2026-12-04 (Python 3.13.18, pandas 2.3.3, NumPy 2.1.3). See [observed verification results](../docs/project_initialization.md#observed-kaggle-runtime-verification--2026-12-04). The executed notebook export and private saved version have not yet been verified.
