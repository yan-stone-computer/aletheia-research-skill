# Round 3 — Scientific Integrity

Scope: claim traceability, experiment falsifiability, citation verification, cross-review provenance.

Checks:

- Claims must carry `VERIFIED`, `PARTIAL`, `UNVERIFIED`, `CONTRADICTED`, or `USER_ASSERTED`.
- Model memory cannot serve as evidence.
- Citation identity and citation context are verified separately.
- Consensus and web results are treated as secondary discovery evidence.
- Experiments require baselines, falsifiable predictions, logs, seeds, and uncertainty.
- Figures cannot use generated imagery to fabricate data.
- Cross-review refuses invented reviewers, scores, acceptance probabilities, and PASS.

Finding fixed:

- Cross-review language now distinguishes context-isolated review from shared-context and same-family checks. Same-family runs are marked `provisional` and cannot be reported as independent validation.
- The experiment operations gate received the same qualification.

Result: PASS after provenance wording was tightened.
