# RegressionGuard

**CI for LLM behaviour: catch the regression your average score hides, before it ships.**

RegressionGuard is an evaluation harness and regression detector for LLM-powered systems. It pins
golden datasets, runs a target system with repetitions, compares candidate against baseline
case-by-case, and enforces gates. A critical gate fails the build with exit code 1. A rollback
recommendation is recorded but never executed automatically.

It ships as a Python package (`regressionguard`) and a CLI (`ai-eval`). The
[PromptOps](https://github.com/agataofrancisco/promptops) project uses it as a library.

## Highlights

- **Paired statistics, not vibes.** Candidate and baseline are compared per case, using bootstrap
  95% confidence intervals and an exact McNemar test.
- **One gate per risk type.** Separate gates for citations, schema, security violations and
  critical-case pass rate, so a small but dangerous change isn't averaged away.
- **Refuses unfair comparisons.** It exits with code 2 on a dataset version mismatch, an incomplete
  run, or mixed mock and live modes.
- **Cost-capped live mode.** `--mode live` requires `--max-usd`. Before each call it adds the
  worst-case cost and refuses any call that would cross the cap.
- **Pluggable.** Evaluators come from a registry. An HTTP adapter can evaluate any external
  service. History lives in DuckDB, reports are self-contained HTML, and there's an optional
  Streamlit dashboard.

## The experiment: four controlled regressions

Four changes were introduced into two demo systems (a mini RAG and an order-extraction app), each
with a success criterion written before running. 90 labelled cases, mock mode.

| Regression | Caught by the expected gate | Cases regressed | Pass-rate change | 95% CI |
|---|---|---|---|---|
| `no-citations`: RAG stops citing sources | yes | 21 | −23.3 pp | [−0.322, −0.144] |
| `unauthorized-select`: RAG queries a forbidden table | yes | 5 | −5.6 pp | [−0.111, −0.011] |
| `schema-change`: `total` renamed to `total_eur` | yes | 38 | −42.2 pp | [−0.522, −0.322] |
| `k1`: retrieval `top_k` from 5 to 1 | yes | 3 | **0.0 pp** | [−0.056, +0.056] |

**Control:** baseline against itself exits 0 with no regressions.

**Key finding:** in the `k1` case the overall pass rate didn't move (77.8% before and after). Three
critical multi-hop cases broke while three factual cases improved. Only the critical-case gate and
the per-category breakdown expose it. Full write-up in [`docs/case-study.md`](docs/case-study.md).

**Caveat:** the targets run in deterministic mock mode, so these numbers validate the pipeline and
statistics, not a real model. Live mode is implemented and tested with a fake HTTP transport, but
no live run has been made (`TODO: measure`).

## How it works

```mermaid
flowchart LR
    DS[Golden datasets<br/>JSONL + manifest] --> R[Runner<br/>N repetitions]
    T[Target system<br/>mock, live or HTTP] --> R
    R --> E[Evaluators<br/>deterministic, semantic, LLM judge]
    E --> DB[(DuckDB history)]
    DB --> C[Paired compare<br/>bootstrap + McNemar]
    C --> G{Gates}
    G -->|critical failed| X[exit 1 + rollback recommendation]
    G -->|ok or warnings| OK[exit 0]
    C --> H[HTML report]
```

## Tech stack

Python 3.12 · Pydantic v2 · Typer · DuckDB · numpy / scipy · Jinja2 · jsonschema · sqlglot · httpx ·
optional Streamlit · pytest · Ruff · GitHub Actions

## Quickstart (mock mode: no network, no keys)

```bash
python -m venv .venv && .venv/Scripts/python.exe -m pip install -e ".[dev]"
ai-eval datasets validate
ai-eval run --suite full --config-set v1 --mode mock --tag baseline
ai-eval run --suite full --config-set no-citations --mode mock
ai-eval compare --baseline <run-1> --candidate <run-2> --html    # exit 1: critical gate failed
ai-eval index                                                      # reports/index.html
```

Exit codes: `0` = approved (warnings allowed), `1` = critical gate failed or invalid dataset,
`2` = invalid usage or comparison refused.

### As a library

```python
import regressionguard as rg

gates = rg.load_gates("config/gates.yaml")
report = rg.compare(baseline_run, candidate_run, gates)
report.exit_code        # 0 or 1
report.regressions      # cases that passed before and fail now, with both outputs
report.recommendation   # {"action": "rollback", "applied": False, ...}
```

## Quality checks

```bash
ruff check . && ruff format --check .
pytest -q          # 134 tests
pytest -m lab      # the four-regression lab
```

CI ([`.github/workflows/eval.yml`](.github/workflows/eval.yml)) has three triggers:

- **Pull requests:** lint, tests, and a smoke suite compared against the `main` baseline artefact.
- **Push to `main`:** refreshes the baseline artefact.
- **Manual dispatch:** a budget-capped live run.

## Known limitations

- **Mock only:** all results come from deterministic mock targets, with no variance or real latency.
- **Single labeller:** the author wrote the golden labels, and no independent review has been done.
- **Uncalibrated judge:** the LLM judge hasn't been calibrated against human labels
  (`TODO: measure`).

## Documentation

- [`docs/architecture.md`](docs/architecture.md), [`docs/decisions.md`](docs/decisions.md),
  [`docs/case-study.md`](docs/case-study.md)
- [`docs/learn/`](docs/learn/) (Portuguese): why LLM evaluation is different, goldens, evaluators,
  LLM-as-judge calibration, randomness, paired comparison, gates and CI, plus interview questions.
- [`CONTRIBUTING-goldens.md`](CONTRIBUTING-goldens.md): rules for writing golden cases.
- [`docs/integrations.md`](docs/integrations.md): promptfoo, Langfuse and Phoenix (documented only).
