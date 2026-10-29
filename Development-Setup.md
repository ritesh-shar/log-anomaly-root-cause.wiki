# Development Setup

## Prerequisites

- Python 3.12 or a compatible version supported by the project
- Git
- PowerShell on Windows (commands can be adapted for other operating systems)

## 1. Clone the Repository

```powershell
git clone https://github.com/ritesh-shar/log-anomaly-root-cause.git
cd log-anomaly-root-cause
```

## 2. Create a Virtual Environment

```powershell
py -3.12 -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use the virtual environment's Python executable directly instead.

## 3. Install Dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt
```

## 4. Run Tests

```powershell
python -m pytest -q
```

## 5. Run Linting

```powershell
python -m ruff check app tests
```

## 6. Start the API

```powershell
python -m uvicorn app.main:app --reload
```

The local API will be available at:

- Health endpoint: http://127.0.0.1:8000/health
- Interactive API documentation: http://127.0.0.1:8000/docs

Stop the server with `Ctrl+C`.

## Continuous Integration

GitHub Actions runs the project's lint and test checks when changes are pushed to `main` or a pull request targets `main`.

Check the [[Actions page](https://github.com/ritesh-shar/log-anomaly-root-cause/actions)](https://github.com/ritesh-shar/log-anomaly-root-cause/actions) to inspect workflow results.

## Troubleshooting

- **Python not found:** Check that Python 3.12 is installed and available through the `py` launcher.
- **Dependencies fail to install:** Confirm your virtual environment is active and inspect the installation error.
- **Tests fail:** Run `python -m pytest -q` locally and review the failure details.
- **CI fails:** Open the failed workflow run and inspect the step logs.

## Current Limitations

This setup currently provides a minimal FastAPI application and automated quality checks. Telemetry generation, anomaly detection, root-cause analysis, and database persistence are planned features and are not yet implemented.