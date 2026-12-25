# SE4ML Assignment II - Group 7

This repository contains Group 7's submission for the
**AIMLZG546 Software Engineering for Machine Learning, Assignment II**:
_Implementation, Code Quality and Quality Assurance_.

The assignment continues the Group 7 Assignment I credit-risk system and
develops it into a production-style Python service. The implementation
includes a research prototype, a production package, model training and
registry support, policy-based reason codes, a FastAPI REST API, quality
checks, tests, and container support.

## Repository contents

| File or directory | Description |
| --- | --- |
| `Group7.ipynb` | Main assignment notebook. It documents all tasks, setup and execution steps, research-to-production changes, linting, testing, deployment and security considerations, and runs the implementation end to end. |
| `Group7_code.zip` | Packaged implementation for the assignment. Extract this archive to obtain the runnable `group7_credit_risk/` project. |
| `Group7.pdf` | Rendered/exported copy of the assignment notebook or report. |
| `Assignment 2.pdf` | Original Assignment II task specification. |

## Packaged implementation

The `group7_credit_risk/` directory inside `Group7_code.zip` contains:

- `credit_risk/` - production Python package with configuration, logging,
  exceptions, data ingestion and quality checks, feature engineering,
  training and evaluation, model registry, inference and explanations,
  credit-policy rules, and FastAPI application code.
- `credit_risk/data/german_credit.csv.gz` - packaged German Credit (Statlog)
  dataset used by the pipeline.
- `research/prototype.py` - the Assignment I research baseline retained for
  comparison with the production implementation.
- `tests/` - unit, data, machine-learning, and integration tests using pytest.
- `lint_history/package_draft/` - the initial package draft retained to
  demonstrate linting and code-quality improvements.
- `pyproject.toml` and `.flake8` - Python packaging and formatting, linting,
  pytest, and coverage configuration.
- `requirements.txt` and `Dockerfile` - Python dependencies and container
  setup.

## Running the notebook

Open `Group7.ipynb` in Jupyter and run it with **Restart & Run All**. Extract
`Group7_code.zip` into the notebook's working directory when the notebook
prompts you to use the packaged project.

## Running the extracted service

```bash
cd group7_credit_risk
pip install -r requirements.txt pytest pytest-cov httpx black isort flake8 pylint

python -m pytest --cov
black --check credit_risk tests
isort --check-only credit_risk tests
flake8 credit_risk tests
pylint credit_risk

python -m credit_risk.train --registry model_registry
CREDIT_RISK_API_KEYS=change-me uvicorn credit_risk.api.main:app --port 8000
```

With the API running, open `http://127.0.0.1:8000/docs` for the Swagger UI.
