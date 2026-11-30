# PhishGuardX

PhishGuardX is a URL phishing-detection demo with a FastAPI backend and a
Next.js interface. The backend combines a trained model, deterministic URL
heuristics, protocol and domain checks, and explainable reasons. Each analysis
is recorded in a bounded SHA-256 hash-chained audit ledger.

## Architecture

```text
Browser / API client
        |
        v
FastAPI routes -> URL features -> ML + heuristic scoring -> policy adjustments
        |                                                    |
        +------------------ explainable result <-------------+
        |
        +-> SHA-256 hash-chained audit ledger
```

The base risk score is `0.72 * ML probability + 0.23 * heuristic risk +
0.05 * HTTPS risk`. Domain trust, suspicious path patterns, and deterministic
rule overrides adjust that score. The result includes the score, verdict,
signals, and reasons so a reviewer can see which kinds of evidence contributed.

By default, the verdict thresholds are `safe` below `0.45`, `suspicious` from
`0.45` through `0.93`, and `phishing` above `0.93`. The phishing boundary is
the default `0.90` decision threshold plus a `0.03` uncertainty margin; model
metadata may override these values. The separate `risk_level` display field
uses its own `0.45` and `0.70` bands and is not the verdict.

## Project structure

```text
.
├── app/                    # Next.js pages, UI components, and browser utilities
├── src/                    # Shared TypeScript components, hooks, and workers
├── lib/                    # Frontend analysis, storage, and visualization modules
├── backend/
│   ├── api/                # FastAPI detection, report, ledger, and brand routes
│   ├── models/             # Serialized Python model artifacts
│   ├── core_detection.py   # Detection orchestration and response explainability
│   ├── feature_extraction.py
│   ├── scoring_engine.py   # ML + heuristic score and policy adjustments
│   ├── rule_engine.py      # Deterministic risk rules
│   ├── ledger.py           # SHA-256 chained audit records
│   └── run_backend.py      # Local API runner
├── tests/                  # Unit and benchmark tests
├── backend/test_*.py       # Backend tests and smoke checks
├── training/               # Dataset preparation, training, and model export
├── datasets/               # Small sample data
├── evaluation/             # Evaluation scripts and benchmark artifacts
├── scripts/                # Project utilities
├── docs/                   # Architecture, guides, research, and reports
├── requirements.txt        # Python service and project dependencies
├── package.json            # Frontend scripts and dependencies
└── .gitignore
```

The repository is a combined frontend, backend, and research project, so its
top-level structure intentionally keeps those parts separate rather than
moving files and risking import or tooling changes.

## Documentation map

- [Documentation index](docs/README.md): guides to the material grouped by use.
- [Current architecture](ARCHITECTURE.md) and
  [backend scoring and ledger](docs/architecture/ARCHITECTURE.md): runtime flow,
  thresholds, and audit-chain behavior.
- [Implementation guide](docs/guides/IMPLEMENTATION_GUIDE.md),
  [testing guide](docs/guides/TESTING_GUIDE.md), and
  [deployment guide](docs/guides/DEPLOYMENT_GUIDE.md): development workflows.
- [Training README](training/README.md) and
  [training summary](docs/research/TRAINING_PIPELINE_SUMMARY.md): model and
  dataset workflows.
- [Project report](PROJECT_REPORT.md) and
  [viva preparation](VIVA_PREPARATION.md): presentation and academic materials.

The root `requirements.txt` supports the application and project workflows.
Training-specific pins are in `training/requirements.txt`; optional storage
experiments are listed separately in `requirements_storage.txt`.

## Quick start

### Backend API

Use a Python environment supported by the pinned packages in
`requirements.txt`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python backend\run_backend.py
```

The API listens on `http://127.0.0.1:8000`. The runner binds to loopback for
local demonstration. The configured CORS origins are
`http://localhost:3000` and `http://127.0.0.1:3000`.

### Frontend

In another terminal:

```powershell
npm install
npm run dev
```

The UI is available at `http://localhost:3000`.

## API example

Analyze a URL:

```bash
curl -X POST http://127.0.0.1:8000/api/detect/url \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com","model_type":"rf"}'
```

The response contains the decision and the model/heuristic evidence. For the
reserved documentation domain above, the detector returns a safe verdict. The
following abbreviated example shows selected response fields:

```json
{
  "label": "safe",
  "verdict": "safe",
  "risk_score": 0.0,
  "risk_level": "Low",
  "reasons": ["Reserved/documentation domain explicitly marked as safe"],
  "model_used": "reserved_domain_bypass",
  "ledger_valid": true
}
```

Other useful endpoints include `GET /health`, `POST /api/report`,
`POST /api/report/pdf`, `POST /api/scan-brand`, and the audit endpoints under
`/api/ledger/` (`GET /`, `GET /export`, and `POST /verify`).

## Audit log verification

Each ledger block hashes canonicalized record data—including its timestamp,
URL, verdict, risk score, and previous block hash—with SHA-256. The first
block links to a 64-zero genesis value. Verification recomputes each block hash
and checks that every `previous_hash` matches the preceding block; changing a
retained record without rebuilding the chain causes verification to fail.
Check the result with:

```bash
curl -X POST http://127.0.0.1:8000/api/ledger/verify
```

The ledger retains only the latest 50 records and rebuilds their links after
trimming. It is tamper-evident for the retained data, not an immutable archive:
someone able to rewrite the file and recompute every hash can replace the chain.
Use external signing or protected storage for stronger production guarantees.

The destructive `POST /api/ledger/clear` endpoint is disabled unless
`PHISHGUARDX_LEDGER_ADMIN_TOKEN` is configured in the backend process
environment. When enabled, it requires the `X-Admin-Token` header. Keep this
token out of frontend code and source control. This unauthenticated demo API
should not be exposed directly to the internet.

## Checks

Compile the Python sources without generating bytecode:

```powershell
python -c "import ast, pathlib; files = list(pathlib.Path('backend').rglob('*.py')); [ast.parse(p.read_text(encoding='utf-8'), filename=str(p)) for p in files]; print(f'Parsed {len(files)} Python files')"
```

Run the frontend unit and end-to-end suites with `npm test` and
`npx playwright test`, respectively.
