# Round 5 — Release Review

Scope: installed package, naming, branding, route smoke, runtime caveats, release state.

Checks:

- Marketplace and plugin install as `aletheia-research@aletheia-research`.
- Release version is `2.2.0`.
- 14/14 skills validate from the installed cache.
- No relative links are broken.
- The icon, composer mark and orchestration image render correctly.
- The old `research-full-suite`, standalone ARS, standalone Nature and project-level ARIS skill entries were removed after their methods were bundled into Aletheia.
- A real `codex exec` smoke test returned
  `{"ok":true,"plugin":"Aletheia Research","next_skill":"research-scoping"}`.
- LaTeX, PDF, Zotero, Consensus, GitHub, NVIDIA and experiment tooling are enabled.
- The reproducible-artifact supplement is installed and integrated as an R1 gate:
  uv, DVC 3.67.1, MLflow 3.18.0, Snakemake 9.27.1 and nbconvert 7.17.2.
- Runtime prerequisites and degradation paths are disclosed in README.

Residual limitations:

- Zotero local API must be started and enabled by the user.
- LaTeX compiler readiness remains unverified because the doctor smoke test exceeded the observation window.
- Consensus requires account authentication on first use.
- PaperSpine full Web/Runner remains source-level because its external download did not complete.

Result: PASS for local release with disclosed external-runtime limitations.
