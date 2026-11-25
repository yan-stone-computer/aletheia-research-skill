# Round 2 — Tool Integration

Scope: LaTeX, PDF, DOCX, spreadsheets, presentations, Zotero, Consensus, Exa, GitHub, NVIDIA.

Checks:

- All 10 core research tool plugins are installed and enabled.
- LaTeX, PDF and document output are routed by task rather than bundled as duplicate code.
- Zotero is read-first; writes require record and destination confirmation.
- Consensus and Exa are evidence-discovery sources, not substitutes for paper-level verification.
- GitHub and NVIDIA are routed only to experiment and reproducibility tasks.
- Visualize was reviewed and excluded because interactive dashboards are not core to experiments, evidence, or manuscript production.
- Life-science, NGS, clinical and social-science workflows are absent from the default routing.
- Plugin icon and orchestration image paths resolve.

Runtime findings:

- Zotero local API is currently not running; documented as `UNAVAILABLE`.
- LaTeX doctor did not return within the allotted observation window; compiler readiness is documented as unverified.
- Consensus is enabled but account authentication remains a user-side prerequisite.

Fix: README and dependency notes now distinguish installed connectors from verified runtime readiness.

Later gap audit added an installed reproducibility layer:

- `uv` is already available locally.
- DVC 3.67.1, MLflow 3.18.0, Snakemake 9.27.1 and nbconvert 7.17.2 are installed and version-checked.
- Quarto remains optional because DOCX/PDF/HTML/report generation already has adequate coverage.
- GitHub star counts and selection criteria are recorded in `references/reproducibility-stack.md`.
- R1 now requires code, environment, data, run, output and reconstruction evidence.

Result: PASS with explicit runtime degradation and a reproducibility supplement.
