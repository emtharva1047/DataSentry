# DataSentry

**An intelligent framework for automated dataset quality assessment, anomaly detection, and machine-learning readiness analysis.**

DataSentry is a research-oriented full-stack application that profiles tabular datasets, detects quality issues using statistical, rule-based, and machine-learning techniques, recommends transparent cleaning actions, and evaluates how data defects affect downstream ML models.

> **Status:** The FastAPI backend and Next.js dashboard provide validated CSV ingestion, statistical profiling, explainable DQS, explicit schema/domain validation, anomaly review, safe cleaning with immutable versions, numeric version comparison, ML-readiness diagnostics, and baseline classification/regression. The complete browser-to-API workflow passed Playwright Chromium on 16 November 2026. Research now includes UCI Wine detector/classification evaluation, UCI Bike Sharing detector and downstream regression experiments, and a 19 November Isolation Forest contamination-sensitivity sweep (three contamination values, three cell-corruption rates, and three seeds; 27 IF seed runs plus 54 invariant IQR/Robust-Z control runs). Measured results, artifacts, and limitations are recorded in [docs/RESEARCH_RESULTS.md](docs/RESEARCH_RESULTS.md). Quality version 2 has been re-benchmarked on UCI Wine and Bike Sharing at 1%, 5%, and 10% across three seeds; the combined whitespace-plus-case synthetic defect achieved precision/recall/F1 of 1.0 on both references. A dedicated pure case-only benchmark completed on UCI Wine and Bike Sharing at 1%, 5%, and 10% across three seeds; the controlled synthetic F1 was 1.0 on both references. This is not a real-world performance estimate. On 21 November, the Bike Sharing downstream regression workflow completed training-only exact duplicate-row evaluation alongside missingness at 1%, 5%, and 10% across seeds 42, 123, and 2026. Production duplicate removal restored the original aligned training rows and clean-baseline metrics exactly; duplicate-weighting effects were small and mixed. On 22 November, the regression runner was extended to training-only invalid numeric tokens. The explicit production numeric-median cleaning operation now converts non-numeric/non-finite selected cells to missing, reports those separately from pre-existing missing cells, and imputes from finite training values. The 22 November three-seed invalid-value experiment completed all 27 defect/rate/seed trials and its artifact was inspected. On 23 November, a production review-only Tukey 1.5×IQR clipping operation and training-only numerical-anomaly regression condition were added. The measured three-rate/three-seed experiment improved all three metrics over corrupted training but did not restore the clean baseline; IQR clipping also affected pre-existing outliers beyond injected cells. The chronological test partition remained untouched. A 24 November downstream regression extension is now implemented for pure case-only categorical corruption on UCI Bike Sharing: the adapter maps integer codes to documented semantic labels, injects case-only changes into training cells, and applies the production lowercase operation plus the same deterministic inference-copy normalization without fitting test statistics. The five-defect-family workflow completed on the implementation code and the final PR head; the artifact was downloaded and inspected. At 1%, 5%, and 10% case-only training corruption, the cleaned condition restored the clean baseline (MAE 100.727961, RMSE 135.411983, R² 0.621147); corrupted effects were small and not consistently directional. The future-test fingerprint was identical across all 45 rate/seed runs. Full metrics, hashes, and limitations are in docs/RESEARCH_RESULTS.md. A 25 November clean-baseline rolling-origin evaluation now measures temporal-window variability across three non-overlapping future windows; it reports mean and sample SD without mislabeling deterministic Ridge repeats as random-seed uncertainty. The consolidated detector, downstream-model, and temporal-window findings are in [docs/RESEARCH_SYNTHESIS.md](docs/RESEARCH_SYNTHESIS.md); the known-limitations/deployment audit and final delivery remain.


> **Final prototype delivery — 30 November 2026:** The 30-day objective is met as a runnable, tested research prototype. Backend, frontend, clean-runner API demo, and Chromium upload-to-baseline checks passed on main at e39c1a6. Interactive schema-authoring UI and research questions 2/4 remain explicit scope cuts; this is not production-ready. See [the final delivery report](docs/FINAL_DELIVERY_REPORT.md), [research synthesis](docs/RESEARCH_SYNTHESIS.md), and [deployment limitations](docs/DEPLOYMENT.md).

## Deployment posture

The current prototype is intended for a trusted, single-instance environment. Python dependencies are version-pinned in `backend/requirements.lock`, and the frontend commits `frontend/package-lock.json`; CI installs from these snapshots with `pip install -r requirements.lock` and `npm ci`. The Python lock does not include package hashes. API CORS origins are explicitly configurable with `DATASENTRY_CORS_ORIGINS`; see [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for persistent SQLite/upload storage, build-time frontend API configuration, TLS/reverse-proxy guidance, health checks, backup considerations, and limitations. **CORS is not authentication:** the application has no user authentication or rate limiting and must not be exposed directly to an untrusted public network.

## Current capabilities

- CSV upload with extension/header validation, UTF-8/Windows-1252 decoding, byte/row/column limits, generated storage names, SHA-256 fingerprints, and metadata persistence.
- Dataset list/detail APIs that never expose internal storage paths.
- Read-only dataset profiling: inferred column types, missingness, unique counts, numeric summaries, categorical frequencies, numeric histograms, and Pearson correlations (up to 20 numeric columns).
- Read-only inferred quality assessment for missing values, exact duplicate rows, likely numeric type mismatches, surrounding whitespace, and non-dominant case-only category variants.
- Explicit schema/domain validation for expected columns, required values, string/integer/number/boolean types, inclusive numeric ranges, allowed-value sets, and unexpected columns.
- Explainable DQS with completeness (30%), validity (30%), uniqueness (20%), and consistency (20%); inapplicable components are excluded and active weights are renormalized.
- Browser workspace with API status, dataset listing, CSV upload, upload feedback, and refresh.
- Interactive quality report viewer with overall DQS, component numerators/denominators, severity counts, issue evidence, and detector notes.
- Interactive numerical anomaly review with IQR, modified robust Z-score, and Isolation Forest selection; configurable thresholds, contamination, random seed, and tree count; numeric-column eligibility diagnostics; flagged-row evidence; and source fingerprint display.
- Interactive safe-cleaning workflow with advisory recommendations, explicit operation selection, read-only before/after row previews, a review acknowledgement before apply, immutable version history, and DQS/numeric-profile comparison.
- Interactive ML workspace with profile-driven target selection, classification/regression task selection, feature checkboxes, ML-readiness diagnostics, warning/blocker review, seeded baseline execution, holdout metrics, and classification confusion matrix. Baseline preprocessing remains fitted on training rows only.
- Read-only ML-readiness diagnostics for target completeness, classification imbalance, suspicious target copies/associations, duplicate feature-vector split risks, feature redundancy, missing feature values, and dataset-size caveats; seeded logistic-regression and Ridge baseline evaluation with train-only preprocessing.
- Internal deterministic synthetic-corruption utilities for five defect types with exact cell/row labels; a benchmark runner connects applicable rule detectors and production numerical detectors to defect-specific ground truth. A public UCI Wine workflow executes the benchmark at 1%, 5%, and 10% across seeds 42, 123, and 2026, and runs a downstream classification comparison with corruption restricted to training features and an untouched clean test partition. GitHub Actions publishes the JSON report as an artifact.

Anomaly review is available beside the quality check for each dataset. The dashboard sends detector selections and validated parameters to `POST /api/datasets/{id}/anomalies`, then displays per-detector flagged counts, row references, numeric eligibility, and method notes. The scan uses all eligible numeric-like columns; column-level filtering remains API-only. Anomaly findings are not included in DQS and never change source rows.

Quality findings are evidence for review, not automatic corrections. The inferred validity detector is conservative; explicit business rules must be supplied rather than guessed. Schema validation is available through the API and is supplemental to the inference-based DQS in this version. Surrounding whitespace is always flagged. For casefold-equivalent groups, only a non-dominant spelling is flagged when one spelling has a unique highest count; tied groups remain ambiguous and are not case-only flags. This frequency heuristic is a review aid, not a business rule. The endpoint does not mutate or delete source data.

### Numeric median cleaning and invalid values

When a user explicitly selects fill_numeric_median for a column, DataSentry parses observed values as finite numbers. Non-numeric and non-finite observed cells are treated as missing and imputed from the median of finite values. The preview reports missing_cells_filled and invalid_cells_coerced_to_missing separately; affected_cells is their sum. If no finite numeric values remain, the operation is rejected. This behaviour is explicit and auditable and does not alter the uploaded original.

### Categorical case-only downstream regression

The Bike Sharing regression adapter maps integer-coded calendar/weather predictors to the same documented semantic labels used by detector research. The isolated categorical-inconsistency condition defaults to pure case-only corruption, with exact training-cell ground truth. The cleaned condition uses the explicit lowercase-categories operation on training data and applies the same fixed lowercase transform to an inference copy of the future test features. No test statistics are fitted, and the raw future test partition fingerprint remains unchanged. Lowercasing is high-risk and is used here only because these documented semantic labels are case-insensitive; this is not a universal cleaning recommendation.

## Version quality comparison

When a derived version is selected in the cleaning workspace, DataSentry recalculates the original upload and selected version with the same inference-based DQS rules. The response includes overall and component-level score deltas, applicability, issue counts, row/column counts, and SHA-256 fingerprints. A positive DQS delta indicates a higher score under this rule-based definition; it is not proof of improved downstream model performance. If component applicability changes, the active-weight denominator also changes and must be considered. Numeric comparison now includes before/after numeric summaries, aligned 10-bin histograms, and pairwise Pearson correlation deltas for up to 20 numeric columns. Histograms use shared per-column bin edges when a column is numeric in both versions; correlation deltas are omitted when either correlation is undefined. Categorical frequency comparisons remain out of scope.

## Technology

- Frontend: Next.js App Router, React, TypeScript, Tailwind CSS.
- Backend: Python 3.12, FastAPI, SQLAlchemy, SQLite.
- Data science: Pandas, NumPy, SciPy, scikit-learn; Plotly for planned visual reporting.

## Dataset API

- `POST /api/datasets/upload` — multipart CSV upload; response contains safe metadata.
- `GET /api/datasets` — list dataset metadata.
- `GET /api/datasets/{id}` — retrieve one dataset.
- `GET /api/datasets/{id}/profile` — generate a read-only statistical profile on demand.
- `GET /api/datasets/{id}/quality` — generate inferred rule-based issue evidence and an explainable DQS on demand.
- `POST /api/datasets/{id}/quality/validate` — validate against a caller-supplied schema/domain contract.
- `POST /api/datasets/{id}/anomalies` — run selected read-only numerical anomaly detectors with reproducible parameters.
- `GET /api/datasets/{id}/cleaning/recommendations` — return advisory, non-executing cleaning suggestions.
- `POST /api/datasets/{id}/cleaning/preview` — preview explicitly selected operations without writing a version.
- `POST /api/datasets/{id}/cleaning/apply` — apply selected operations into a new immutable version.
- `GET /api/datasets/{id}/cleaning/versions` — list derived versions and their parent lineage.
- `GET /api/datasets/{id}/cleaning/versions/{version_id}/quality-comparison` — recalculate original and selected version DQS and compare numeric summaries, shared-bin histograms, and defined Pearson correlation pairs.
- `POST /api/datasets/{id}/ml-readiness` — deterministic target, class-balance, leakage-heuristic, duplicate-split, redundancy, and sample-size diagnostics; does not fit a model.
- `POST /api/datasets/{id}/baseline-model` — fit a seeded logistic-regression classifier or Ridge regressor using a holdout split and preprocessing fitted only on training rows.
- `GET /api/health` and `GET /api/overview` — service and database status.

### Explicit schema validation

Submit a JSON body to `POST /api/datasets/{id}/quality/validate`:

```json
{
  "columns": {
    "age": {
      "type": "integer",
      "required": true,
      "minimum": 0,
      "maximum": 120
    },
    "status": {
      "type": "string",
      "allowed_values": ["active", "inactive"],
      "case_sensitive": false
    },
    "enabled": {
      "type": "boolean"
    }
  },
  "allow_extra_columns": false
}
```

Supported types are `string`, `integer`, `number`, and `boolean`. Integer values must be finite whole numbers; number values must be finite. Boolean parsing accepts true/false, 1/0, and yes/no (case-insensitive, surrounding whitespace ignored). Numeric minimum and maximum bounds are inclusive and apply only to integer/number columns. Allowed values are exact by default; case-insensitive matching is opt-in and does not trim whitespace. Missing expected columns, missing required cells, type mismatches, range violations, disallowed values, and unexpected columns are returned as separate findings with affected counts, severity, and bounded one-based data-row evidence.

The schema request is validated before the CSV is read. Unknown schema fields, empty schema names, more than 200 expected columns, empty allowed-value lists, and contradictory numeric bounds are rejected with HTTP 422. A dataset that does not exist returns 404; a stored source file that is missing or unsafe returns 410. Validation is read-only: the uploaded bytes and SHA-256 fingerprint remain unchanged. These schema findings are supplemental to the inference-based DQS and do not change its component scores in this version.

### Quality assessment method

The DQS components are each scored from 0–100 with explicit numerators and denominators:

- Completeness: non-missing cells / all cells.
- Validity: finite, parseable values / non-missing values in inferred numeric-like columns. A column is considered numeric-like when at least 80% of its non-missing values parse as finite numbers and at least two values are valid.
- Uniqueness: rows excluding duplicate occurrences after the first / all rows.
- Consistency: categorical values without detected surrounding whitespace or non-dominant case-only variants / non-missing categorical values.

The nominal weights are 30%, 30%, 20%, and 20%. If a component has no assessable denominator, it is marked inapplicable and the remaining weights are renormalized. The overall score is a weighted mean of applicable components. The report includes component numerators, denominators, active weights, issue severity, affected counts, and one-based data-row evidence (excluding the header).

Severity is high at an affected rate of at least 20%, medium at 5% to below 20%, and low below 5%. Exact duplicate detection counts repeated occurrences after the first. Missing-value behavior follows pandas CSV parsing defaults. The numeric type check is not a substitute for business-domain validation; no arbitrary value ranges are inferred. Anomaly flags are separate from DQS.

Initial backend upload limits: 10 MiB, 100,000 data rows, and 200 columns. Uploaded files use generated UUID storage names; originals are not modified. Profiles and quality reports are computed on request and are not persisted as separate records.

## Safe cleaning and immutable versions

Cleaning is explicit and versioned. The recommendation endpoint never changes data. A preview is read-only and returns bounded before/after row evidence. Only a separate apply request writes a new generated CSV under the backend version directory and records an immutable version in SQLite. The original upload and earlier versions are retained.

Example preview or apply request:

```json
{
  "base_version_id": null,
  "drop_exact_duplicates": true,
  "fill_numeric_median": ["amount"],
  "fill_categorical_mode": ["city"],
  "trim_whitespace": ["city"],
  "lowercase_categories": []
}
```

Supported operations are exact duplicate removal (first occurrence retained), median imputation for finite numeric columns, mode imputation for categorical columns, whitespace trimming, explicitly requested lower-case normalization, and high-risk Tukey 1.5×IQR clipping for explicitly selected numeric columns. IQR clipping is never selected automatically; review the fitted fences and affected-cell counts before apply. Numeric median imputation explicitly coerces non-numeric and non-finite observed cells to missing before imputation. IQR clipping rejects non-numeric/non-finite observed values unless a separate median-imputation operation is explicitly selected first. Mode ties use the first value returned by pandas mode ordering. Lower-case normalization is marked high risk because case can be semantically meaningful.

Use base_version_id to branch from a prior immutable version; omit it or set it to null to start from the original upload. Each successful apply receives a monotonically increasing per-dataset version number and records its parent, operation manifest, row/column counts, file size, and SHA-256. Storage paths are never returned. A valid operation that produces no changes returns HTTP 409 and creates no version. Preview evidence is capped at ten changed rows and ten cells per row. These operations are deterministic for a fixed input and request, but imputation choices are statistical assumptions and must be reviewed before applying.

### Dashboard cleaning workflow

Open the dataset library and choose **Review cleaning** for a dataset. Select the original upload or a previously created immutable version as the base. Recommendations are advisory; choose only operations justified by the dataset context. Generate a read-only preview, inspect row counts and bounded before/after cell evidence, acknowledge the preview, and then explicitly create a new version. The dashboard refreshes the version history and selects the new version as the next base. The original upload and prior versions are retained.

The dashboard compares row counts, sampled cell changes, DQS components, numeric summaries, aligned histograms, and defined Pearson correlation pairs for up to 20 numeric columns. Categorical frequency distributions are not compared in the current version; live browser-to-FastAPI workflow verification passed in Playwright Chromium on 16 November 2026. Lowercase normalization remains high-risk and is not selected by default.


## Baseline model evaluation

Submit a JSON body to `POST /api/datasets/{id}/baseline-model`:

```json
{
  "target_column": "outcome",
  "task_type": "classification",
  "feature_columns": ["age", "region", "income"],
  "test_size": 0.25,
  "random_state": 42
}
```

`feature_columns` is optional; when omitted, every column except the target is selected. The target is required and must not also appear as a feature. The test fraction must be greater than 0.1 and less than 0.5. At least 10 rows with usable target values are required. Classification requires at least two classes, at least two observations per class, and enough rows to place every class in both partitions. Regression excludes missing, non-numeric, and non-finite target labels before splitting.

The classification baseline is class-weighted logistic regression. The regression baseline is Ridge regression. Numeric feature types are inferred from the training partition only using at least two finite values and 80% parseability among observed training values. The train/test split is created before this inference. Median imputation and standard scaling for numeric features, and constant missing-value imputation plus one-hot encoding for categorical features, are fitted inside a scikit-learn Pipeline using training rows only. Unseen test categories are ignored by the fitted encoder.

Classification metrics include accuracy, balanced accuracy, macro precision/recall/F1, confusion counts, and binary ROC AUC when applicable. Regression metrics include MAE, RMSE, and R². The response records split seed, test fraction, train/test counts, inferred feature types, preprocessing fit scope, runtime, source SHA-256, and pandas/NumPy/scikit-learn versions. No model artifact is persisted and the source CSV is never modified.

This is a single seeded holdout baseline, not model selection or a performance guarantee. Random row splitting does not prevent duplicate entities or feature vectors crossing partitions; inspect the ML-readiness report and use group-aware splitting when appropriate. Small datasets and single-split metrics have high uncertainty. Repeat with at least three seeds and report mean and standard deviation before making research claims. The untouched-test-set corruption experiment remains a separate research milestone.

## Controlled research utilities

The backend research module app.services.dataset_research provides in-memory experiment construction; these are not public API endpoints and do not persist corrupted datasets.

- inject_synthetic_corruption(frame, rate, seed, defects, categorical_mode) returns a separate corrupted DataFrame and exact ground-truth labels (schema v2). Categorical modes are `combined` (case swap plus surrounding whitespace), `whitespace_only`, and `case_only` (swap letter case without adding whitespace).
- The rate is applied to the currently eligible cells for cell-level defects and eligible source rows for duplicate insertion. Counts are rounded up to at least one when candidates exist. The seed is a 32-bit unsigned integer.
- Ground truth distinguishes zero-based positions in the returned corrupted frame from one-based data-row numbers. Duplicate labels identify only the newly appended row and retain its source-row reference. Cell labels identify each injected cell and defect type.
- Ineligible defect types are reported as skipped with a reason; the generator does not invent labels. The input DataFrame is never modified.
- evaluate_binary_detector returns precision, recall, F1, accuracy, and TP/FP/TN/FN counts. Undefined precision/recall/F1 denominators use an explicit zero convention.
- aggregate_seed_metrics requires at least three distinct seeds and identical finite numeric metric names across runs. It reports the arithmetic mean and sample standard deviation (ddof=1).

The first UCI Wine benchmark has been executed at 1%, 5%, and 10% across three seeds; the downstream classification comparison has been executed at 5%, 10%, and 20% training-only categorical corruption. Measured results and limitations are in docs/RESEARCH_RESULTS.md. The detector runner evaluates missingness, exact duplicates, categorical inconsistency, and invalid numeric values at cell/row-appropriate units, and evaluates IQR, robust Z-score, and Isolation Forest for numerical anomalies. Each requested seed must complete before an aggregate is emitted; skipped runs remain visible. Runtime covers full detector execution, including Isolation Forest fit/predict, but excludes corruption generation and metric calculation. Memory uses Python tracemalloc and does not capture every native NumPy/scikit-learn allocation. Synthetic corruption rates are controlled settings, not estimates of real-world defect prevalence.

## Detector benchmark runner

The reproducible command-line runner is `backend/scripts/run_detector_benchmark.py`. From the backend directory, run:

```powershell
python -m scripts.run_detector_benchmark reference.csv --rates 0.01,0.05,0.10 --seeds 42,123,2026 --output benchmark-report.json
```

The input CSV is read-only. Before injecting defects, the runner rejects pre-existing missing cells, exact duplicate rows, detected categorical whitespace or non-dominant case-only variants, and invalid values in inferred numeric-like columns. Tied casefold-equivalent groups remain ambiguous and are not rejected by the case-only heuristic. Statistical outliers are not rejected; if a detector flags them, they count as false positives against injected-only labels. The report records the filename, SHA-256, size, shape, Python, pandas, NumPy, and scikit-learn versions. Each rate/defect/detector experiment retains per-seed confusion counts and metrics; mean and sample standard deviation are emitted only when every requested seed completes. Missingness, categorical inconsistency, and invalid-value checks use cell-level labels; duplicate and numerical-anomaly checks use row-level labels. IQR, modified robust Z-score, and Isolation Forest reuse the production anomaly implementations. Python-traced memory is an allocation proxy and excludes some native-library memory. A report is not a substitute for the separate downstream experiment with an untouched clean test set.

## Public reference experiment

Run the reproducible public-reference experiment from the backend directory:

```powershell
python -m scripts.run_public_reference_experiments --rates 0.01,0.05,0.10 --seeds 42,123,2026 --n-estimators 100 --ml-corruption-rates 0.05,0.10,0.20 --output research-results/uci-wine-reference-experiment.json
```

The runner uses scikit-learn's bundled copy of the UCI Wine Recognition dataset (UCI dataset 109; 178 observations and 13 original numeric features). It adds a documented derived `alcohol_band` feature from `alcohol` using fixed cut points at 12.0 and 13.0 solely so categorical inconsistency can be evaluated. The original target is excluded from detector benchmarking. The source and derived-frame SHA-256 fingerprints and software versions are recorded.

The downstream classification experiment creates a stratified 75/25 split from the clean reference separately for seeds 42, 123, and 2026. It uses only the derived alcohol_band feature (excluding its source alcohol column) to isolate the categorical signal, and compares clean, corrupted, and cleaned-corrupted training at 5%, 10%, and 20% categorical case/whitespace inconsistency on the same untouched test partition within each seed. The cleaned condition applies DataSentry's production trim-whitespace and lowercase operations to training features only. The clean and cleaned-corrupted conditions should match on predictive metrics because the cleaning operations exactly reverse the seeded corruption; this is tested as a control. The logistic-regression preprocessing pipeline is fitted separately on each condition's training rows only. Seed-level metrics and mean/sample-standard-deviation aggregates are retained.

GitHub Actions workflow `.github/workflows/research-evaluation.yml` executes the full 1%/5%/10% detector benchmark and downstream classification sensitivity runs at 5%/10%/20%, then publishes `uci-wine-reference-experiment.json` as a 30-day workflow artifact. The first measured run and interpretation are documented in [docs/RESEARCH_RESULTS.md](docs/RESEARCH_RESULTS.md). The dataset is small and results are dataset-specific. The derived category is not an original UCI feature. This Wine-specific downstream experiment covers classification and categorical inconsistency only. The separate UCI Bike Sharing regression experiment is documented below; other regression corruption families remain outstanding.

## Local setup

Run the backend and frontend in separate terminals.

### Backend (Windows PowerShell)

```powershell
cd backend
py -3.12 -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
pip install -r requirements.lock
$env:PYTHONPATH = "."
pytest -q
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Frontend (Windows PowerShell)

```powershell
cd frontend
Copy-Item .env.example .env.local
npm ci
npm run dev
```

Open `http://localhost:3000`. The frontend defaults to `http://127.0.0.1:8000`; override `NEXT_PUBLIC_API_BASE_URL` in `.env.local` if the API uses another address. The backend CORS allowlist permits the default localhost frontend origins.

Frontend checks:

```powershell
npm run lint
npm run typecheck
npm run build
```

## Research integrity and security

Preserve originals; cleaning creates a new version. Anomaly flags are not proof of invalid data. Fit preprocessing only on training data. Record dataset provenance, configurations, random seeds, software versions, and limitations. Do not fabricate research results. Validate uploads, sanitize filenames, never execute user files, and do not commit secrets or private datasets.

See [docs/ROADMAP.md](docs/ROADMAP.md), [docs/RESEARCH_PLAN.md](docs/RESEARCH_PLAN.md), and [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT.


## Full-stack browser verification

The `Full-stack browser E2E` workflow builds the production Next.js frontend and runs it against a real FastAPI/SQLite process in Chromium. The deterministic browser journey verifies upload/list/detail metadata, quality assessment, schema validation, anomaly review, cleaning preview and explicit apply, immutable version/DQS comparison, ML readiness, and classification/regression baseline execution. It asserts that the original upload fingerprint remains unchanged and that baseline preprocessing is fitted only on training rows. Run locally with `npx playwright install chromium` followed by `npm run test:e2e` from `frontend/`; Playwright starts both services and uses the isolated `backend/.e2e-data/` root.


## UCI Bike Sharing downstream regression experiment

DataSentry includes a reproducible mixed-type regression experiment using the hourly UCI Bike Sharing dataset (dataset 275, DOI 10.24432/C5W894, CC BY 4.0). The loader downloads the official ZIP archive, validates the source schema and the identity `cnt = casual + registered`, sorts records by the source `instant` field, and derives a documented `day_index` from `dteday`.

The model excludes `instant`, `dteday`, `casual`, and `registered`; the latter two are direct components of the target and would leak the answer. Eight coded calendar/weather fields are treated as categorical, while temperature, apparent temperature, humidity, wind speed, and the derived day index are numeric.

The downstream experiment uses a chronological 75/25 holdout. It injects missingness into training features only, compares clean, corrupted, and production-cleaned training with Ridge regression, fits preprocessing independently on each training condition, and leaves the future test partition unchanged. Seeds 42, 123, and 2026 vary the corruption selection; they do not change the chronological split.

Run from `backend/`:

```powershell
python -m scripts.run_bike_sharing_regression_experiment --rates 0.01,0.05,0.10 --seeds 42,123,2026 --test-size 0.25 --alpha 1.0 --output /tmp/uci-bike-sharing-regression.json
```

The GitHub Actions workflow publishes the full JSON report as a 30-day artifact. The experiment is a single chronological holdout with a Ridge baseline, not rolling-origin cross-validation or tuned model selection.


The first measured UCI Bike Sharing regression results (17 November 2026) are recorded in [docs/RESEARCH_RESULTS.md](docs/RESEARCH_RESULTS.md), with the full three-rate/three-seed JSON artifact linked there. The results show mixed effects rather than a consistent downstream benefit from the production cleaning policy.


## UCI Bike Sharing mixed-type detector benchmark

The mixed-type detector benchmark uses the same hourly UCI Bike Sharing reference as the downstream regression experiment (dataset 275, DOI 10.24432/C5W894, CC BY 4.0). It excludes the regression target and direct target components. The eight integer-coded calendar/weather predictors are converted to documented semantic string labels before synthetic corruption; this prevents numeric-looking category codes from being inferred as continuous measurements. The five continuous predictors remain numeric.

Run from `backend/`:

```powershell
python -m scripts.run_bike_sharing_detector_benchmark --rates 0.01,0.05,0.10 --seeds 42,123,2026 --n-estimators 100 --contamination 0.05 --iqr-multiplier 1.5 --robust-z-threshold 3.5 --output /tmp/uci-bike-sharing-detectors.json
```

The workflow evaluates the five supported defect families with the applicable production rule or numerical detectors, using cell-level metrics for missingness/category/type defects and row-level metrics for duplicates/numerical anomalies. It records the semantic label maps, detector-frame fingerprint, clean-reference preflight, per-seed confusion counts, precision/recall/F1/accuracy, runtime, and Python-traced peak allocation. Aggregation requires all three seeds to complete. The GitHub Actions workflow publishes the full JSON report as a 30-day artifact. Statistical outliers are not rejected from the reference; the categorical rule may flag legitimate case variants; and Python tracemalloc does not capture every native allocation. Results are specific to this reference and corruption protocol.


### UCI Bike Sharing detector benchmark — measured results (18 November 2026)

The first mixed-type Bike Sharing detector workflow (quality version 1, 18 November) completed 21 detector/rate combinations across three seeds. Its categorical precision of 0.010–0.100 is retained as a historical baseline because the rule flagged every member of casefold-equivalent groups. The quality-version-2 re-benchmark on 19 November completed the same three rates and seeds on both UCI Wine and Bike Sharing; combined whitespace-plus-case categorical defects achieved precision/recall/F1 of 1.0 on both references. The synthetic injection combines whitespace and case changes, so this does not isolate pure case-only performance. Full provenance, per-seed confusion counts, runtime, memory proxy, and limitations are in [docs/RESEARCH_RESULTS.md](docs/RESEARCH_RESULTS.md).


## Isolation Forest contamination sensitivity

The UCI Bike Sharing sensitivity runner evaluates the production Isolation Forest implementation at multiple contamination thresholds while holding the clean semantic reference, synthetic corruption rates, and random seeds constant. It records exact injected row support and predicted row prevalence per seed, so the configured contamination threshold can be compared with the actual row-level anomaly prevalence rather than the cell-level corruption rate.

Run from `backend/`:

```powershell
python -m scripts.run_bike_sharing_contamination_sensitivity --rates 0.01,0.05,0.10 --seeds 42,123,2026 --contaminations 0.01,0.05,0.10 --n-estimators 100 --output /tmp/uci-bike-sharing-if-sensitivity.json
```

The report retains precision, recall, F1, confusion counts, runtime, Python-traced memory, actual ground-truth row prevalence, and predicted row prevalence for each seed. IQR and robust Z-score are repeated as contamination-independent controls; the runner verifies that their quality metrics and confusion counts remain invariant. Every requested seed must complete before aggregates are reported. The GitHub Actions workflow publishes the complete JSON report as a 30-day artifact. Contamination is a threshold parameter, not a calibrated estimate of real-world anomaly prevalence.


### Isolation Forest contamination sensitivity — measured results (19 November 2026)

The UCI Bike Sharing sweep completed all 9 contamination/rate combinations and 27 Isolation Forest seed runs, plus 54 IQR/robust-Z control runs. Actual row-level anomaly prevalence was 4.88%, 22.58%, and 40.84% for 1%, 5%, and 10% cell corruption across five numeric features. The best F1 among tested contamination values was 0.988 at 0.05 contamination for 1% cell corruption, and 0.614/0.393 at 0.10 contamination for 5%/10% cell corruption. At higher rates, 0.10 contamination still under-detected the injected rows (recall 0.443 and 0.245). All six IQR/robust-Z control groups were invariant. These are dataset- and corruption-specific sensitivity results, not a universal calibration rule. Full per-seed confusion counts, prevalence, runtime, memory proxy, provenance, and limitations are in [docs/RESEARCH_RESULTS.md](docs/RESEARCH_RESULTS.md). The JSON artifact is available in [workflow run 44442153834](https://github.com/emtharva1047/DataSentry/actions/runs/44442153834/artifacts/14491785761).


### Categorical consistency heuristic (quality version 2)

Surrounding whitespace is flagged independently. For values that become equal after trimming and casefolding, DataSentry treats a uniquely most-frequent trimmed spelling as the observed canonical form and flags only less-frequent spellings. If the highest frequency is tied, the group is reported as ambiguous by the analysis helper and no case-only variant is flagged. This reduces the prior behavior that marked every member of a casefold-equivalent group, but it remains a frequency heuristic: a legitimate minority spelling can still be flagged, and a genuine error can be missed in an ambiguous group. No values are normalized automatically.


### Quality version 2 benchmark result

The 19 November refreshed UCI Wine and Bike Sharing detector runs completed all three corruption rates and seeds. The combined whitespace-plus-case synthetic categorical defect achieved precision, recall, and F1 of 1.0 on both references. Because the generator adds whitespace as well as swapped case, this result does not isolate pure case-only detection; direct tests cover unique-majority and tied case-only groups. See [docs/RESEARCH_RESULTS.md](docs/RESEARCH_RESULTS.md) for measured runtime, memory proxy, hashes, and artifacts.


### Pure case-only categorical evaluation

Run the isolated public-reference benchmark from `backend/`:

```powershell
python -m scripts.run_case_only_categorical_benchmark --rates 0.01,0.05,0.10 --seeds 42,123,2026 --output research-results/pure-case-only-categorical.json
```

This workflow uses the production quality-v2 canonical-spelling detector on UCI Wine and semantically mapped UCI Bike Sharing. Unlike the combined mode, `case_only` swaps alphabetic case without adding whitespace. Ground-truth schema version 2 records the selected mode. Results are kept separate from combined whitespace-plus-case metrics.


Run the pure case-only public-reference experiment with:

```powershell
python -m scripts.run_case_only_categorical_benchmark --rates 0.01,0.05,0.10 --seeds 42,123,2026 --output research-results/pure-case-only-categorical.json
```

The 20 November 2026 run completed both references with no skipped trials. Measured per-seed confusion counts, runtimes, allocation proxies, provenance hashes, and limitations are recorded in [docs/RESEARCH_RESULTS.md](docs/RESEARCH_RESULTS.md).


### Downstream duplicate-row regression experiment

Run all three supported training-only corruption conditions from the backend directory:

~~~powershell
python -m scripts.run_bike_sharing_regression_experiment --rates 0.01,0.05,0.10 --corruption-types missingness,duplicates,invalid_values --seeds 42,123,2026 --test-size 0.25 --alpha 1.0 --output research-results/uci-bike-sharing-regression.json
~~~

For duplicate corruption, the complete training row includes its regression target before exact copies are appended, preserving feature/target alignment. For invalid-value corruption, exact ground-truth tokens replace selected numeric training cells only. The explicit production fill_numeric_median operation parses finite values, treats non-numeric/non-finite observed cells as missing, and imputes them from the median of finite training values; preview evidence separates invalid cells from pre-existing missing cells. The future chronological test partition is never passed to corruption or cleaning. Per-seed counts, ground-truth hashes, clean/corrupted/cleaned metrics, and paired cleaned-minus-corrupted deltas are retained. The 22 November workflow completed 27 experiments (three defect types × three rates × three seeds; 81 Ridge fits) with no skipped trials. Invalid-value injection was applied to the five declared numeric predictors only; the production cleaner converted exactly 652, 3,259, and 6,517 injected cells to missing at 1%, 5%, and 10%, respectively. The corrupted model pipeline and production-cleaned condition produced identical metrics, confirming median-imputation parity. Results, paired deltas, test-set fingerprint, provenance, and limitations are recorded in docs/RESEARCH_RESULTS.md.


The shared synthetic corruption generator accepts explicit numeric feature columns from typed reference adapters. This prevents numeric-looking categorical codes from being treated as continuous fields during invalid-value and numerical-anomaly experiments.


## Reproducible API-level demo

From the backend directory, run:

~~~powershell
python -m scripts.run_end_to_end_demo
~~~

The command builds a deterministic sample CSV in memory and exercises the FastAPI upload-to-baseline journey: health/overview, upload/list/detail, profiling, inferred quality and DQS, caller-supplied schema validation, IQR/robust-Z/Isolation Forest review, cleaning recommendations, read-only preview, explicit immutable apply, version comparison, ML readiness, and a Ridge regression baseline. It verifies the original upload SHA-256 remains unchanged and that baseline preprocessing is fitted only on training rows.

The demo uses an isolated in-memory SQLite database and a temporary upload/version directory. It does not read or write the normal application database, does not require credentials or network access, and removes its temporary files on exit. Run its automated integration test with pytest -q tests/test_end_to_end_demo.py from backend/.

This is an API integration demo using FastAPI TestClient; it complements, but does not replace, the real-browser Playwright workflow described above.
