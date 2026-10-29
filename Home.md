# Log Anomaly + Root Cause Analysis

## Overview

This project aims to build a metrics-based anomaly detection and root-cause analysis system for a simulated distributed application.

The system will investigate how effectively statistical methods and machine learning can identify unusual service behavior and rank probable causes of incidents.

## Objectives

- Generate reproducible synthetic telemetry for a simulated distributed system.
- Inject controlled faults to evaluate detection and diagnosis.
- Compare a statistical baseline against a machine learning detector.
- Rank probable root causes and evaluate diagnostic accuracy.
- Provide an API for accessing system functionality and results.

## Technology Stack

- **Language:** Python
- **API:** FastAPI
- **Testing:** pytest
- **Code quality:** Ruff
- **CI:** GitHub Actions
- **Planned data storage:** PostgreSQL
- **Planned ML tooling:** scikit-learn

## Current Status

**Phase 1 — Project foundation**

**Next:** Define the telemetry data contract and service topology, then implement synthetic telemetry generation.

## Repository Structure

- `app/` — application code
- `tests/` — automated tests
- `scripts/` — development and experiment scripts
- `docs/` — project documentation
- `.github/workflows/` — GitHub Actions workflows

## Project Links

- [[Source Code](https://github.com/ritesh-shar/log-anomaly-root-cause)](https://github.com/ritesh-shar/log-anomaly-root-cause)
- [[Issues](https://github.com/ritesh-shar/log-anomaly-root-cause/issues)](https://github.com/ritesh-shar/log-anomaly-root-cause/issues)
- [[CI Workflows](https://github.com/ritesh-shar/log-anomaly-root-cause/actions)](https://github.com/ritesh-shar/log-anomaly-root-cause/actions)

## Development Philosophy

The project prioritizes reproducible experiments, explicit validation, measurable evaluation, separation of ground truth from model inputs, and automated testing.