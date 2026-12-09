# Getting started

[English](Getting-Started-EN) · [Русский](Getting-Started-RU) · [Home](Home)

This guide starts the development environment and sends a first trade. For production, use [Configuration](Configuration-EN) and [Operations](Operations-EN), including separate database roles, TLS, backups and the migration procedure.

Source snapshot: [`5a5662d`](https://github.com/Artem7898/novatradecore/commit/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a), documented on 2026-12-09. The declared application version is `2.0.0`.

## Requirements

- Git, Docker with Compose v2, and GNU Make.
- Python **3.12 or 3.13**, available as `python`, for local helper commands. The project supports `>=3.12,<3.14`.
- [uv](https://docs.astral.sh/uv/) for native Python checks; the Docker quickstart installs application dependencies inside the image. CI selects uv `0.12.23`, while the Docker builder currently obtains uv from image `0.13.12`.

Choose a local environment with port `127.0.0.1:8000` available and enough resources for Docker, PostgreSQL and Redis. For a managed environment reserving this port, adapt the Compose host port and the request URLs to an available port before starting.

## Start the development stack

```bash
git clone https://github.com/Artem7898/novatradecore.git
cd novatradecore
make init
make up
```

`make init` generates independent random secrets in a private `.env` with mode `0600` and creates a service client named `local-ingestor`. It does not print secrets or overwrite an existing file. An existing `.env` must already contain valid settings; the blank credentials in `.env.example` are a template, not working shared passwords.

`make up` starts PostgreSQL and Redis, builds the web image, runs `migrate` and `collectstatic` explicitly, then starts the application. Development Compose mounts the `config/` and `trades/` source directories read-only and enables Uvicorn reload. PostgreSQL and Redis ports are internal to Compose; the API is bound to host loopback.

```bash
docker compose ps
curl --fail http://127.0.0.1:8000/health/live/
curl --fail http://127.0.0.1:8000/health/ready/
```

Both successful probes return `{"status":"ok"}`. Liveness checks the application process; readiness checks the database and configured cache. Development uses a process-local cache even though the stack starts Redis. Production enables the shared Redis backend explicitly.

## Send a first trade

The following Bash example reads the `local-ingestor` token inside the running web container and writes it to a private temporary header file. The credential does not appear in the curl command arguments or the example's output. Run it from the repository directory after `make up`; do not enable shell tracing or publish the temporary file.

```bash
(
  set -eu
  umask 077
  header_file=$(mktemp)
  trap 'rm -f "$header_file"' EXIT
  docker compose exec -T web python - <<'PY' > "$header_file"
import django
django.setup()
from django.conf import settings
print("Authorization: Bearer " + settings.INGEST_API_TOKENS["local-ingestor"])
PY
  curl --fail-with-body --silent --show-error \
    --header @"$header_file" \
    --header 'Content-Type: application/json' \
    --data '{"symbol":"SOL/USDT","side":"BUY","price":"150.250000000","quantity":"10.500000000","exchange_id":"binance","trade_id":"wiki-example-001"}' \
    --write-out '\nHTTP %{http_code}\n' \
    http://127.0.0.1:8000/api/v1/trades/ingest/
)
```

If your existing configuration uses a different client name, select that configured name in the Python lookup. For another deployment, obtain the intended token securely and use the environment-based example in [API](API-EN).

The first successful delivery returns `201` and a JSON record with a server UUID, creation time, amounts, `notional`, `quote_currency` and `risk`. Here the exact notional is `1577.625` USDT and risk is zero; trailing decimal zeros may differ between representations. Decimal response fields are strings.

Run the example again unchanged: it returns `200` with the same record. Keeping the same `(exchange_id, trade_id)` while changing the symbol, side, numeric price or quantity returns `409`. A new source event needs its own source identifier. Do not change an identifier merely to bypass a conflict.

See [API](API-EN) for all input restrictions and errors. A request without a valid Bearer token returns `401`; quota exhaustion returns `429` with `Retry-After`. Monetary inputs must be decimal strings, not JSON numbers.

## Inspect trades in admin

Create an administrator explicitly:

```bash
docker compose run --rm web python manage.py createsuperuser
```

Open `http://127.0.0.1:8000/admin/` and sign in with that Django account. Trade records support inspection, filters and search; creation, modification and deletion through admin are disabled. A service token cannot be used as an admin login.

## Run local checks

```bash
uv sync --frozen
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen pyright
uv run --frozen pytest --cov --cov-report=term-missing
uv run --frozen python manage.py makemigrations --check --dry-run --settings=config.settings.test
```

Default tests use isolated in-memory SQLite and local cache; PostgreSQL/Redis-specific integration tests need real dedicated services. The development Compose network names are not host addresses and its database ports are not published for native pytest. Follow [Development](Development-EN) to reproduce the PostgreSQL/Redis test environment and both CI interpreters.

## Stop and diagnose

```bash
docker compose logs --tail=100 web
make down
```

`make down` stops containers without deleting the database volumes. A restart can reuse the existing `.env` with `make up`; repeated `make init` preserves the file and reports that it already exists.

| Symptom | Check |
|---|---|
| Startup reports a missing password | Generate a fresh development `.env` with `make init` if none exists; review the configured values if a file already exists |
| A host request cannot connect | Check `docker compose ps`, web logs and whether the selected host port is available |
| Liveness succeeds, readiness fails | Check the database and configured cache from the application network |
| First trade returns `401` | Confirm that the selected configured client exists and its Bearer header is being supplied |
| Trade returns `422` | Check decimal strings, symbol/side case, identifiers and unknown fields against the API contract |
| Updated `.env` password is rejected by an existing database | Existing PostgreSQL roles are not reinitialized with the volume; change the database credentials through a reviewed procedure |

Keep `.env`, credentials and full environment dumps out of Git, logs, issues and PRs. No production data or volumes need to be deleted for this quickstart. Further topics: [Features](Features-EN), [Architecture](Architecture-EN), [Configuration](Configuration-EN), [Operations](Operations-EN).

Sources: [Makefile](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/Makefile), [development Compose](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/docker-compose.yml), [environment generator](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/scripts/init_env.py), [project metadata](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/pyproject.toml).
