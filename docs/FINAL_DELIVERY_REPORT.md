# DataSentry — Final Prototype Delivery Report

**Assessment date:** 30 November 2026  
**Repository:** [emtharva1047/DataSentry](https://github.com/emtharva1047/DataSentry)  
**Assessed main commit:** [e39c1a6298df59dc8d887389abba9bc3d1d094e8](https://github.com/emtharva1047/DataSentry/commit/e39c1a6298df59dc8d887389abba9bc3d1d094e8)

## Delivery decision

The 30-day objective is met as a **runnable, tested research prototype**. The backend and frontend have a verified upload-to-baseline browser journey; a clean-runner API demo and dependency installation are reproducible in CI; and the detector/downstream-model experiments are recorded with provenance and explicit validity limits.

This is not a claim that every proposed feature or research question is complete. Interactive schema-contract authoring remains deferred, and research questions 2 (hybrid-versus-individual ablation) and 4 (controlled dataset-size/runtime scaling) remain open scope cuts. The application is **not production-ready** and must remain in a trusted, access-controlled environment.

## Repository and delivery snapshot

- Final pre-report main HEAD: e39c1a6298df59dc8d887389abba9bc3d1d094e8.
- Default branch: main; repository access and write permissions verified.
- Source tree: 114 entries; no open issues or pull requests at the final pre-report audit.
- Latest main-branch backend, frontend, and Chromium E2E workflows all completed successfully on the assessed commit.
- Dependency installation is version-pinned with backend/requirements.lock and frontend/package-lock.json. The Python lock does not include distribution hashes.

## Implemented application

DataSentry uses Next.js App Router, React, TypeScript, and Tailwind CSS for the frontend; Python 3.12, FastAPI, SQLAlchemy, and SQLite for the backend; and Pandas, NumPy, SciPy, and scikit-learn for data processing and modeling.

The verified application capabilities include:

1. CSV ingestion with extension/header checks, UTF-8 and Windows-1252 decoding, configurable byte/row/column limits, generated storage names, SHA-256 fingerprints, and metadata persistence.
2. Dataset list/detail APIs that do not expose internal storage paths.
3. Read-only profiling for dimensions, inferred column types, missingness, unique counts, numeric summaries, categorical frequencies, histograms, and Pearson correlations.
4. Inferred quality findings for missing values, exact duplicates, numeric type drift, surrounding whitespace, and non-dominant case-only variants.
5. Explainable DQS with completeness (30%), validity (30%), uniqueness (20%), and consistency (20%); inapplicable components are excluded and active weights are renormalized.
6. Explicit caller-supplied schema/domain validation through the API, including required values, types, numeric bounds, allowed values, and unexpected columns. Interactive schema-authoring UI is deferred.
7. Read-only IQR, modified robust-Z, and seeded Isolation Forest anomaly review. Anomalies remain review flags and are excluded from DQS.
8. Advisory cleaning recommendations, read-only previews, explicit apply, immutable derived versions, lineage, and before/after quality/numeric comparisons.
9. ML-readiness diagnostics and seeded logistic-regression/Ridge baselines with preprocessing fitted on training rows only.
10. A deterministic API-level end-to-end demo and a separate Playwright Chromium upload-to-baseline browser workflow.

Uploaded originals are preserved; cleaning writes new version files. The application does not execute uploaded files.

## Final main-branch validation evidence

All listed main-branch runs target commit e39c1a6298df59dc8d887389abba9bc3d1d094e8.

| Validation | Verified result | GitHub Actions evidence |
|---|---|---|
| Backend dependency install | Locked Python environment installed; pip check reported no broken requirements | [Backend CI](https://github.com/emtharva1047/DataSentry/actions/runs/46215347493) |
| Backend tests | 166 passed in 9.74 seconds | [Backend CI log](https://github.com/emtharva1047/DataSentry/actions/runs/46215347493) |
| Backend compilation | python -m compileall -q app tests passed | [Backend CI](https://github.com/emtharva1047/DataSentry/actions/runs/46215347493) |
| Isolated API demo | python -m scripts.run_end_to_end_demo completed with status passed | [Backend CI](https://github.com/emtharva1047/DataSentry/actions/runs/46215347493) |
| Frontend install and static checks | npm ci, npm run lint, and npm run typecheck passed | [Frontend CI](https://github.com/emtharva1047/DataSentry/actions/runs/46215347538) |
| Production frontend build | npm run build passed | [Frontend CI](https://github.com/emtharva1047/DataSentry/actions/runs/46215347538) |
| Browser integration | Playwright Chromium upload-to-baseline workflow: 1 passed in 7.6 seconds | [Full-stack E2E](https://github.com/emtharva1047/DataSentry/actions/runs/46215347517) |
| Pages workflow | Build/deployment workflow completed successfully; this is not evidence of a hosted FastAPI deployment | [Pages workflow](https://github.com/emtharva1047/DataSentry/actions/runs/46215347060) |

The clean-runner checks were executed on GitHub-hosted runners using the committed lockfiles. No separate production hosting deployment was performed or is claimed.

## Research design and evidence

### References and protocol

Two public references were used:

- UCI Wine Recognition: 178 rows and 13 original numeric predictors; a derived alcohol_band feature was added only for categorical-rule evaluation.
- UCI Bike Sharing hourly: 17,379 rows; eight calendar/weather predictors were mapped to documented semantic categories and five continuous predictors were retained for the regression frame.

The seeded corruption families were missingness, exact duplicate rows, categorical inconsistency, invalid numeric values, and numerical anomalies. Main benchmark rates were 1%, 5%, and 10%, with seeds 42, 123, and 2026. Downstream corruption was restricted to training data; the future test partition was kept untouched and fingerprinted. Preprocessing was fitted on training data only.

The evidence inventory in RESEARCH_SYNTHESIS.md describes separate experiment slices; counts must not be summed because some workflows reran earlier conditions as controls and quality-v2 categorical runs supersede historical quality-v1 runs.

### Detector findings

Matching rule detectors achieved precision, recall, and F1 of 1.0 for the deliberately injected missingness, exact duplicates, and invalid numeric sentinels on both references. The quality-v2 categorical rule achieved precision/recall/F1 of 1.0 on the tested combined whitespace-plus-case and isolated pure case-only synthetic generators at 1%, 5%, and 10% on both references.

These perfect scores are optimistic controlled results: the generator and detector share defect semantics. They do not estimate real-world performance, and legitimate minority spellings can still be flagged by the modal-spelling heuristic.

Numerical detector F1 mean ± sample SD (ddof=1) across the three corruption seeds:

| Reference / detector | 1% cell corruption | 5% cell corruption | 10% cell corruption |
|---|---:|---:|---:|
| Wine — IQR | 0.775 ± 0.015 | 0.971 ± 0.006 | 0.995 ± 0.004 |
| Wine — modified robust Z | 0.780 ± 0.013 | 0.977 ± 0.005 | 0.994 ± 0.002 |
| Wine — Isolation Forest, contamination 0.05 | 0.542 ± 0.036 | 0.192 ± 0.003 | 0.126 ± 0.005 |
| Bike Sharing — IQR | 0.932601 ± 0.000745 | 0.989284 ± 0.000531 | 0.997517 ± 0.000045 |
| Bike Sharing — modified robust Z | 0.991432 ± 0.000371 | 0.998389 ± 0.000145 | 0.999390 ± 0.000107 |
| Bike Sharing — Isolation Forest, contamination 0.05 | 0.988159 ± 0.002227 | 0.362621 ± 0.002259 | 0.218159 ± 0.000385 |

IQR and modified robust-Z recall was 1.0 in the deliberately high-extreme-value benchmark. This does not establish performance on subtle, naturally occurring, or domain-valid extremes.

The Bike Sharing Isolation Forest sensitivity experiment measured affected-row prevalence of 4.8833%, 22.5789%, and 40.8405% under 1%, 5%, and 10% cell corruption across five numeric features. Contamination 0.05 gave the best tested F1 at 1% (0.9882); contamination 0.10 gave the best tested F1 at 5% and 10% (0.6138 and 0.3934), with recall only 0.4428 and 0.2449. Cell corruption rate is not row-level anomaly prevalence, and no universal contamination setting is justified.

### Downstream model findings

- UCI Wine one-feature alcohol_band classification produced macro-F1 0.524946 ± 0.024922 for clean, corrupted, and production-cleaned conditions at 5%, 10%, and 20%; this is a narrow null result, not proof that categorical defects are harmless.
- Bike Sharing regression evaluated five training-only defect families at 1%, 5%, and 10% over three seeds: 45 rate/seed trials and 135 Ridge fits. The chronological holdout contained 13,034 training rows and 4,345 future test rows.
- Missing-value cleaning had mixed downstream effects and did not show a consistent benefit.
- Exact duplicate removal restored the original aligned training rows and clean-baseline metrics in the inserted-copy condition; this does not mean repeated real-world events are always invalid.
- Invalid-value production cleaning matched the model pipeline's training-fitted median coercion/imputation; this demonstrates preprocessing parity, not predictive improvement.
- IQR clipping improved MAE, RMSE, and R² relative to corrupted training at all tested rates, but did not recover the clean baseline. It also clipped 48–87 additional non-injected training cells per seed, so it remains high-risk and manual-review-only.
- Pure case-only normalization restored the clean Bike Sharing baseline for the documented case-insensitive semantic labels; the corrupted effects were small and not consistently directional.

The clean Ridge rolling-origin experiment evaluated all 5,214 rows in the final 30% of the chronology once across three non-overlapping future windows. Mean ± sample SD across those windows was MAE 102.337591 ± 14.717943, RMSE 134.584052 ± 16.832018, and R² 0.610930 ± 0.007623. This is temporal-window dispersion, not random-seed uncertainty or a confidence interval.

### Research disposition

- RQ1 — answered only for the declared synthetic protocols and two references.
- RQ2 — open: no controlled hybrid-versus-individual detector ablation.
- RQ3 — partially answered: cleaning effects range from exact restoration/parity to mixed or conditional effects; no universal benefit is supported.
- RQ4 — open: no controlled dataset-size/runtime scaling study.

Detailed per-seed metrics, confusion counts, artifact hashes, software versions, and workflow provenance remain in [RESEARCH_RESULTS.md](RESEARCH_RESULTS.md). Cross-study interpretation and threats to validity remain in [RESEARCH_SYNTHESIS.md](RESEARCH_SYNTHESIS.md).

## Milestone disposition

| Milestone | Final disposition |
|---|---|
| M1 Foundation | Complete |
| M2 Ingestion | Complete |
| M3 Profiling | Complete |
| M4 Quality rules | Core API/rules implemented; interactive schema-authoring UI deferred |
| M5 Explainable DQS | Complete |
| M6 Anomaly review | Complete for implemented IQR, modified robust-Z, and Isolation Forest scope |
| M7 Cleaning/versioning | Complete |
| M8 ML readiness/baselines | Complete |
| M9 Research lab | Planned prototype experiments and synthesis complete; RQ2/RQ4 remain open |
| M10 Hardening/delivery | Complete for trusted-environment research-prototype delivery |

## Operational and security limitations

The supported topology is one FastAPI instance, one Uvicorn worker, SQLite, and a persistent local data volume containing the database, immutable original uploads, and derived versions. This is not a horizontally scalable architecture.

The current prototype has no application authentication, authorization, tenant isolation, or API rate limiting. CORS is a browser policy, not an access-control boundary. There is no automated coordinated backup/restore subsystem, no completed dependency vulnerability review, and the Python lock is version-pinned but not hash-verified. Centralized monitoring, production threat-model review, and a real hosting deployment remain outside this delivery.

Do not expose the unauthenticated API directly to an untrusted public network or upload sensitive/private datasets. Use a trusted ingress/VPN with access controls until application-level identity, authorization, abuse controls, and operational safeguards are implemented and tested.

## Recommended follow-on work

1. Add application identity, authorization, tenant isolation, rate limits, upload quotas, timeouts, and resource controls before any public deployment.
2. Add coordinated backup/restore and a rehearsed recovery procedure.
3. Add dependency vulnerability scanning and hash-verified Python artifacts.
4. Implement interactive schema-contract authoring and user-facing validation evidence.
5. If research scope is extended, preregister a hybrid-detector ablation and a controlled dataset-size/runtime experiment with matched schemas/workloads.
6. Expand public references and obtain independently annotated, naturally occurring defects before making general performance claims.

**Final assessment:** DataSentry satisfies the stated 30-day objective as a credible, runnable, tested research prototype with documented research evidence and explicit scope cuts. It is not a production-ready service or a generally validated benchmark.
