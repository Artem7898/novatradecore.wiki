# Development and checks

[English](Development-EN) · [Русский](Development-RU) · [Home](Home)

## Requirements and reproducibility

Python 3.12 and 3.13 are supported (`requires-python = ">=3.12,<3.14"`); `.python-version` selects 3.12 by default. You need Git and `uv`; container workflows require Docker with Compose v2, and `make` commands require GNU Make. CI pins `uv 0.12.23`; the Docker builder uses the `uv 0.13.12` image. These are tool versions, separate from the application version.

`pyproject.toml` defines permitted dependencies; `uv.lock` records resolved versions, sources and hashes. Development installation and CI use `--frozen` so installation does not update the lock file. To change dependencies, run `uv lock` separately, review the diff and repeat the checks. Do not edit hashes manually or replace the lock file with a package list from an unrelated environment.

| Set | Contents and installation |
|---|---|
| Runtime | Django, ASGI server, Pydantic, PostgreSQL/Redis clients, dotenv, structlog; `uv sync --frozen --no-dev` |
| `dev` | pytest, Hypothesis, coverage, Ruff, Pyright, Bandit, pip-audit, pre-commit and build tools; installed by default with `uv sync --frozen` |
| `load` | Locust; enabled explicitly with `uv sync --frozen --group load` |

`uv` creates `.venv` inside the repository. Commands such as `uv run --frozen ...` use that environment without manual activation. `.venv`, `.env` and ordinary check outputs are excluded from Git. `package-lock.json` is not a Python dependency file.

## Local Docker setup

```bash
git clone https://github.com/Artem7898/novatradecore.git
cd novatradecore
make init
make up
```

`make init` creates `.env` with independent random secrets, `0600` permissions and a `local-ingestor` client. It preserves an existing file: a repeated invocation exits with a message instead of replacing settings. `.env.example` is a template; its empty passwords cannot be used to start the service. Do not commit a populated `.env`.

`make up` starts PostgreSQL and Redis, builds web, runs migrations and `collectstatic`, then starts the API at `http://127.0.0.1:8000`. Development Compose mounts `config/` and `trades/` as read-only source bind mounts and runs Uvicorn with reload. PostgreSQL and Redis do not publish ports to the host.

```bash
curl --fail http://127.0.0.1:8000/health/live/
curl --fail http://127.0.0.1:8000/health/ready/
docker compose logs --tail=100 web
docker compose run --rm web python manage.py createsuperuser
```

Use the [API example](API-EN) to try ingestion. Django admin is available at `/admin/`; trade events are read-only there.

`make down` stops the project while retaining volumes. Follow the separate [operations runbook](Operations-EN) for production: development Compose, reload and `runserver` are unsuitable for production deployment.

## Fast checks without external services

```bash
uv sync --frozen
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen pyright
uv run --frozen pytest --cov --cov-report=term-missing
uv run --frozen python manage.py makemigrations --check --dry-run --settings=config.settings.test
uv run --frozen bandit -c pyproject.toml -r trades config
```

By default, pytest selects `config.settings.test`: in-memory SQLite, a local cache, fixed test tokens and a fast password hasher. These values belong to test settings and are unsuitable for a public service. Environment variables take precedence over `.env`; for a predictable local run, do not leave `TEST_DATABASE_ENGINE=postgresql` set if you expect SQLite.

Tests of actual PostgreSQL and Redis behavior are skipped when the corresponding services are not configured. Passing the fast suite does not replace the CI integration jobs.

| Check | What it verifies |
|---|---|
| Schemas and Hypothesis | Decimal boundaries, invalid representations, round trips without float, and multiplication matching integer arithmetic |
| Services and bulk ingestion | Risk score boundaries, exact notional, idempotency and batch rollback on conflict |
| HTTP, security, health/admin | Authorization before payload parsing, statuses, body/quota limits, dependency failures and read-only admin |
| Migrations and preflight | Database constraints, preservation of legacy `pnl`, data validation and downgrade conflicts |
| PostgreSQL/Redis integration | `numeric(40,18)`, NaN constraints, concurrent writes and a shared atomic quota |

The suite uses pytest fixtures, `parametrize`, `monkeypatch` and Hypothesis. Coverage measures branches in the `trades` package, excluding migrations, admin and apps; the minimum threshold is 80%. This defines the measurement scope rather than proving coverage of the entire application. Separate tests check migration and admin behavior.

Selected runs:

```bash
uv run --frozen pytest tests/test_schemas.py tests/test_services.py
uv run --frozen pytest tests/test_security.py -v
uv run --frozen pytest -m postgresql -v
```

The last command requires the PostgreSQL backend to be selected; the marker itself does not switch backends.

## Checks with PostgreSQL and Redis

Use dedicated PostgreSQL 16 and Redis 7.4 test services. Do not point tests at production or use production credentials. `pytest-django` creates and drops a separate test database; the PostgreSQL role needs `CREATEDB` and the required privileges. Existing development Compose does not publish database or Redis ports for native pytest: the `postgres` and `redis` hostnames belong to the container network.

For a native run, configure services reachable from the host and pass settings through the environment. Set `DATABASE_PASSWORD` securely beforehand:

```bash
export TEST_DATABASE_ENGINE=postgresql
export DATABASE_HOST=127.0.0.1
export DATABASE_PORT=5432
export DATABASE_NAME=novatrade_test
export DATABASE_USER=nova_test
export TEST_REDIS_URL=redis://127.0.0.1:6379/15
uv run --frozen pytest --cov --cov-report=term-missing
```

Check the port, username and Redis authentication against your test services. `TEST_REDIS_URL` selects Redis for the quota integration test; PostgreSQL mode also permits a fallback to `REDIS_URL`. Other tests retain a local cache. The Redis test uses an isolated prefix and expiring keys without flushing the external database. CI uses dedicated test values, PostgreSQL at `127.0.0.1:5432` and Redis at `127.0.0.1:6379`.

To reproduce both CI interpreters, run installations and tests sequentially with `UV_PYTHON=3.12` and `UV_PYTHON=3.13`; for example, `UV_PYTHON=3.13 uv sync --frozen --python 3.13`, then `UV_PYTHON=3.13 uv run --frozen pytest`. Do not use one `.venv` concurrently from processes that change its Python version.

## Static analysis and pre-commit

Configuration lives in [pyproject.toml](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/pyproject.toml): Ruff checks errors, imports, modern Python constructs, common bugs and async antipatterns; `ruff format` handles formatting. Pyright runs in strict mode over `trades` and `config`, excluding migrations. Bandit scans application source. There are no separate Black, isort or mypy configurations: Ruff handles formatting and imports, and Pyright checks types.

```bash
uv run --frozen pre-commit install
uv run --frozen pre-commit run --all-files
```

Hooks run Ruff with automatic fixes, the formatter, Pyright and a missing-migrations check using test settings. Review changed files afterward and include fixes in your commit. Hooks do not run the full pytest suite, dependency audit or Docker build; CI performs those checks.

## Builds and dependency audit

```bash
uv build --wheel --out-dir dist
uv run --frozen python .github/scripts/verify_wheel.py
uv export --frozen --all-groups --no-emit-project --format requirements-txt --output-file /tmp/novatrade-requirements.txt
uv run --frozen pip-audit --disable-pip --no-deps --require-hashes -r /tmp/novatrade-requirements.txt
docker build --tag novatradecore:local .
```

`verify_wheel.py` expects exactly one project wheel in `dist/` and checks for Django settings, the ASGI entry point and the model. For repeated local builds, use a clean `dist/` directory or manually remove old wheels after checking their purpose. Setuptools packages the `config*` and `trades*` packages; tests are excluded from the wheel.

The audit exports all groups, including `load`, and checks locked versions with hashes. Exit code 1 with CVEs is an audit result requiring dependency investigation; it differs from a GitHub job that cannot start. Do not add CVE exceptions merely to obtain a green check. The [maintenance guide](Maintenance-EN) describes updates and review.

## CI and failure handling

The [ci.yml](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.github/workflows/ci.yml) workflow runs on pull requests, pushes to `master` and manual dispatch. Review the following current results:

| Job | Contents |
|---|---|
| Python 3.12 / PostgreSQL | Frozen install, interpreter verification, Ruff, Pyright, migrations, pytest/coverage, wheel and Bandit |
| Python 3.13 / PostgreSQL | The same checks on the second supported Python version |
| Locked dependency audit | Export of all groups and pip-audit |
| Container build | Docker image build |

Both Python jobs use real PostgreSQL and Redis services. Coverage XML is saved as a separate artifact for each Python version when generated. CI builds the container but does not automatically deploy to production. Configure required checks and review rules separately in GitHub; the YAML does not set those policies.

[security.yml](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.github/workflows/security.yml) audits all dependency groups on Mondays at `06:17 UTC` (`09:17` Moscow time) and through `workflow_dispatch`. If a job reports `Startup failure` without executed steps, inspect annotations and GitHub Actions service status, then rerun it. If steps ran, investigate the specific exit code and log: vulnerabilities reported by `pip-audit` require a lock-file update and repeated checks. An old green PR check does not establish compatibility with today's `master`.

| Symptom | Action |
|---|---|
| `uv sync --frozen` cannot install the environment | Check the supported Python version, package-index access and consistency between `pyproject.toml` and `uv.lock`; review lock changes separately |
| `makemigrations --check` finds changes | Create a migration alongside the model change, review its SQL/compatibility and test it; do not bypass the check |
| PostgreSQL tests cannot create a database | Check the service address, password and `CREATEDB` privilege of the dedicated test role |
| Redis integration test is skipped | Set `TEST_REDIS_URL`, or select PostgreSQL mode with `REDIS_URL` |
| pre-commit changed files | Review the diff and rerun hooks after fixes |
| Wheel check finds several archives | Keep only the project wheel under review in `dist/` |

## Make command reference

| Command | Purpose |
|---|---|
| `make init` / `make sync` | Local secrets / frozen Python environment |
| `make services` / `make build` | Development PostgreSQL and Redis / web image |
| `make migrate` / `make static` / `make release` | Separate release commands; `release` runs the first two sequentially |
| `make up` / `make down` | Full development start / stop without deleting volumes |
| `make production-up` | Production services, build, stop web, preflight, release, start web; the operator stops other writers |
| `make test` / `make lint` / `make check` | pytest / Ruff + formatting + Pyright / both sets |
| `make benchmark` | Authenticated Locust; requires the `load` group, see [load testing](Operations-EN#load-testing) |

Make accepts `COMPOSE`, `PRODUCTION_COMPOSE`, `RELEASE_SERVICE`, `BENCHMARK_HOST`, `BENCHMARK_USERS` and `BENCHMARK_DURATION`. Defaults and operation sequences are defined in the [Makefile](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/Makefile).
