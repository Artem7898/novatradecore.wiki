# Operations

[English](Operations-EN) · [Русский](Operations-RU) · [Home](Home)

[Configuration](Configuration-EN) · [API](API-EN) · [Development and checks](Development-EN)

## Service boundaries

NovaTradeCore accepts events from trusted service clients. A token grants permission to ingest trades; it is not a user session or a complete role management system. Authorization applies to the active Django route. The rate limit counts requests against the configured client name, so rotating a secret without changing the name must not be used to bypass its quota.

In production, Redis holds shared rate-limit counters. If Redis is unavailable, ingestion fails with 503. Redis is not a durable queue: stopping or clearing it loses current counters, but not trades stored in PostgreSQL. Do not expose Redis to external clients or clear the production cache to address API errors.

`USD`, `USDT` and `USDC` are supported under an explicit nominal 1:1 assumption. An FX rate or depeg valuation requires a separate quote model. `notional` does not mean P&L. Risk assessment consists of deterministic rules; it is not an AML model or investment advice.

## Production configuration

Create `.env` on the target server from `.env.example` and supply your own values. `make init` generates development configuration. Production requires:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | A random Django secret of at least 50 characters |
| `ALLOWED_HOSTS` | An explicit list of hostnames without `*` |
| `INGEST_API_TOKENS` | A JSON object `{ "client-name": "random-service-secret" }`; each secret must have at least 32 characters |
| `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD` | A dedicated database and application runtime role with DML privileges; password of at least 32 characters |
| `MIGRATION_DATABASE_USER`, `MIGRATION_DATABASE_PASSWORD` | A separate release role that owns tables; no SUPERUSER, password of at least 32 characters |
| `POSTGRES_ADMIN_PASSWORD` | Bootstrap password for the PostgreSQL `postgres` role; not passed to the web process |
| `DATABASE_HOST`, `DATABASE_PORT` | PostgreSQL address reachable from the application network |
| `REDIS_URL`, `REDIS_PASSWORD` | Shared Redis and its private credentials |
| `INGEST_RATE_LIMIT`, `INGEST_RATE_WINDOW_SECONDS` | Per-client quota; defaults to 300 requests per 60 seconds |
| `TRUST_PROXY_HEADERS` | Defaults to `false`; enable only behind a trusted TLS ingress |
| `APP_IMAGE_TAG` | A unique release tag; do not reuse it if updates must be reproducible |

Protect `.env` with filesystem permissions and use a secret manager if your infrastructure provides one. Keep keys and passwords out of Git, access logs, traces and benchmark metadata.

Serve `/static/` files through a reverse proxy or a separate static server. Give it read-only access to the output of `collectstatic`, such as the Compose `static_data` volume. Uvicorn does not serve these files with production settings.

TLS terminates at the reverse proxy. Only that proxy should be able to reach the application's HTTP port. Enable trust in `X-Forwarded-Proto` only if the proxy removes client-supplied forwarded headers and sets a verified value. Otherwise, a client can spoof the application's view of the request scheme. Cookie, HTTPS redirect and HSTS settings must match the actual TLS route; do not disable them just to make an external healthcheck pass.

## Initial deployment and updates

Production Compose does not use application code bind mounts or reload; a separate SQL file is mounted only to initialize PostgreSQL roles. PostgreSQL and Redis are accessible on the internal Compose network. The API is published on loopback for a reverse proxy running on the same server.

The image uses a multistage build with `uv sync --frozen --no-dev`, runs as UID/GID `10001` and contains production dependencies. Runtime Compose uses a read-only root filesystem, `/tmp` in tmpfs, `cap_drop: ALL` and `no-new-privileges`; `static_data` remains a separate writable volume for release tasks. The current Python base is `3.12.14-slim-bookworm`. Validate Docker image changes with a build and smoke checks, as well as Python dependency installation.

Before an update, stop upstream ingestion and every old application instance, including other Compose projects, processes and replicas. Migration `0003` changes the write contract and must not run alongside the previous binary. `make production-up` stops only this Compose project's web service; the operator must stop all other writers.

```bash
docker compose -f docker-compose.production.yml build web release
docker compose -f docker-compose.production.yml up -d postgres redis
docker compose -f docker-compose.production.yml stop web
docker compose -f docker-compose.production.yml run --rm release python manage.py validate_trade_data
docker compose -f docker-compose.production.yml run --rm release python manage.py migrate --noinput
docker compose -f docker-compose.production.yml run --rm release python manage.py collectstatic --noinput
docker compose -f docker-compose.production.yml run --rm web python manage.py check --deploy
docker compose -f docker-compose.production.yml up -d web
```

Set `APP_IMAGE_TAG` for this release in the Compose environment or protected `.env` before starting. `make production-up` performs the same main sequence through starting web, but does not create a backup, stop external writers or perform external smoke checks. `check --deploy` may report `security.W005`/`security.W021`: HSTS `includeSubDomains` and preload are intentionally disabled until the operator confirms HTTPS for every subdomain and readiness for preload. This is a separate decision for the domain.

On an empty PostgreSQL volume, the bootstrap script creates two distinct roles without SUPERUSER; their names must differ from each other and from `postgres`. The application runtime role receives DML privileges, while the release role owns tables and runs migrations. Administrative and migration secrets must not enter the web container's environment. The runtime process does not perform DDL. `Trade` records are read-only in Django admin. Ingestion creates new events; changing an existing event under the same key is rejected as a conflict.

PostgreSQL initialization scripts do not rerun for an existing volume. Moving an existing installation to separate roles requires reviewed DBA provisioning: create the roles, check schema/table ownership and current/default privileges, then test release and web on a copy. Changing passwords in `.env` alone does not change the passwords of existing PostgreSQL roles. Do not delete a production volume to apply the initialization script.

If preflight or migration fails, `make production-up` deliberately leaves web stopped. First establish the cause and schema state; do not resume writes from the old binary without checking compatibility. Resume upstream ingestion only after validating the new version successfully.

Before updating a live database, create a backup and rehearse migrations on a restored copy.

`validate_trade_data` checks legacy data before new constraints are applied. A fresh database without a trade table should not require manual table creation. Migrations are separate from web container startup; the entrypoint does not change the schema automatically.

External checks after release:

- `/health/live/`: the process responds; this endpoint does not check the database.
- `/health/ready/`: database and cache connectivity; returns 503 if a dependency fails.
- An authorized request with a new unique `trade_id`: 201; an identical replay: 200.
- A request without a token: 401; invalid monetary values: 422.

The built-in container probe connects to loopback and uses the first valid `ALLOWED_HOSTS` value as `Host`, so there is no need to add `localhost` solely for the probe. Use an allowed `Host` without a wildcard for custom readiness probes. If startup fails, check the startup timeout, logs and database state; dependency waits are bounded. Do not run production with `manage.py runserver`.

The container healthcheck checks liveness only, not PostgreSQL and Redis readiness. Configure readiness-based traffic routing and external alerts separately. Health endpoints are exempt from HTTPS redirect for internal probes; infrastructure still controls network access. The entrypoint waits for PostgreSQL up to `DATABASE_WAIT_TIMEOUT` (60 seconds by default, allowed range 1–300), then exits if the dependency remains unavailable. Migrations and `collectstatic` do not run every time web starts.

## Legacy data migration

The migration adds `notional` and `quote_currency`, backfills the trade value as the exact product of price and quantity, and introduces database constraints. The existing `pnl` field remains as legacy data; the new API neither returns nor populates it. Historical risk assessments are not recalculated automatically.

Non-finite or non-positive prices/quantities and risk scores outside 0–100 must be corrected before migration. Do not replace such records with zeros or random values: recover them from the original source or agree on a separate process for handling invalid events.

The transactional data migration may lock or rewrite the table. A large database requires a maintenance window and timing measurements on a copy. A separate index migration uses concurrent creation, but this does not guarantee the entire update is free of locks.

A schema rollback is different from an image rollback. The new `(exchange_id, trade_id)` uniqueness allows the same `trade_id` on different exchanges; restoring the previous global uniqueness may fail. Before downgrading, run `docker compose -f docker-compose.production.yml run --rm release python manage.py validate_trade_data --check-downgrade`, verify code compatibility and test backup restoration. Do not automatically downgrade after new events have been ingested without a validated plan.

## Service token rotation

1. Generate a new random secret and add it to `INGEST_API_TOKENS` under a temporary, separate client name, retaining the old key for a short transition window. A separate name receives a separate quota.
2. Restart application instances with the new configuration, then switch the sender to the new token. Do not transmit the secret through logs or an issue/PR.
3. Verify ingestion, remove the old entry and update application instances again. The old token must receive 401.

If a key is compromised, remove it immediately and investigate suspicious events by their identifiers. A token does not encrypt traffic: HTTPS is required. Rotating Django `SECRET_KEY` affects sessions and signatures and is a separate procedure.

## Backup and restoration

Keep backups off the application host with restricted access, encryption and a retention policy. This example creates a dump without printing the password:

```bash
docker compose -f docker-compose.production.yml exec -T postgres \
  sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
  > novatrade-backup.dump
docker compose -f docker-compose.production.yml exec -T postgres pg_restore --list < novatrade-backup.dump
```

First restore the dump into a separate test PostgreSQL instance and check record counts, constraints, migrations and repeated ingestion. Restore production only during an agreed maintenance window, with writes stopped and a validated switchover procedure. Automatic database/volume deletion commands are not part of this workflow. Periodically measure RPO/RTO through actual restoration.

A custom-format dump includes one database's schema and data, but does not create server roles or preserve reverse proxy/secret manager configuration. Prepare runtime and release roles on the target PostgreSQL server beforehand and check object ownership and privileges after restoration. Store PostgreSQL version, image commit/tag, `django_migrations` state, timestamp and restoration-check results alongside the backup; do not include secrets in metadata. A preflight failure after restoration requires fixing data against its original source, rather than disabling constraints.

## Logs, metrics and troubleshooting

The application writes structured JSON events through structlog: `trade_ingested` includes whether a record was created and its exchange, `trade_storage_unavailable` reports storage failure, and `ingest_rate_limit_unavailable` reports a counter failure with the error type. These events do not include tokens or request bodies. Uvicorn writes its own access/server logs; the reverse proxy and log collector are configured separately. The repository does not include a configured Prometheus/Grafana stack, distributed tracing or a log retention policy.

```bash
docker compose -f docker-compose.production.yml ps
docker compose -f docker-compose.production.yml logs --tail=100 web
docker compose -f docker-compose.production.yml logs --tail=100 postgres redis
docker compose -f docker-compose.production.yml run --rm release python manage.py showmigrations trades
```

Restrict log access and check proxy/observability configuration for redaction of `Authorization`, cookies and connection strings. Do not publish full environment output, `docker inspect` or `docker compose config` containing substituted secrets in issues or PRs.

A minimum operational dashboard should show successful ingestion RPS, 4xx/5xx rates by status, p95/p99, container restarts, database/Redis readiness, PostgreSQL connections/locks, CPU, memory and disk space. Define alert thresholds and an on-call owner; repository YAML does not create these automatically.

| Symptom | Checks and action |
|---|---|
| `ImproperlyConfigured` during startup | Check required production settings and their format, generated secret lengths, explicit hosts and valid Redis URL; keep secrets out of diagnostic output |
| Web exits before Uvicorn starts | Check PostgreSQL availability and `DATABASE_WAIT_TIMEOUT`; fix the address/credentials rather than disabling the wait |
| `/health/live/` = 200, `/health/ready/` = 503 | The process runs, but the database or cache is unavailable; check dependencies and access from the web network |
| Ingestion returns 401 | Check the Bearer header and client configuration; after rotation, update every application instance and the sender |
| Ingestion returns 409 | The same `(exchange_id, trade_id)` already exists with different data; compare the event with its source instead of changing its identifier to bypass the check |
| Ingestion returns 422 | Check the strict financial contract and identifiers in the [API](API-EN) |
| Ingestion returns 429 | Respect `Retry-After` and reduce the client's request rate; the named client's quota is shared across all web workers |
| Ingestion returns 503 | Check PostgreSQL and Redis, then retry the same event with bounded retries and backoff; a successful commit may have preceded a lost response |
| HTTPS redirect loop | Check TLS termination and replacement of `X-Forwarded-Proto`; trust forwarded headers only behind a restricted proxy |
| Admin CSS is missing | Check the separate `collectstatic` step and reverse proxy/static server access to `static_data` |
| The database rejects a password after `.env` changes | Volume initialization does not update existing PostgreSQL roles; change credentials through an agreed DBA procedure |

For temporary network failures, use bounded retries with backoff and jitter, preserving the original event identifier. The client must distinguish a 200 replay from a 409 conflict. If 5xx responses persist, stop increasing load and investigate the dependency; unlimited immediate retries amplify the failure.

## Load testing

Install the `load` group: `uv sync --frozen --group load`. Run load only against an environment intended for it. Pass `BENCHMARK_TOKEN` through the environment from a secret manager or secure input; do not put its value on the command line. For local runs, the script also reads `INGEST_API_TOKENS` from `.env` and selects `local-ingestor` (or the name supplied with `--token-client`).

```bash
make benchmark BENCHMARK_HOST=http://127.0.0.1:8000
```

Inspect available options with `uv run --frozen --group load python scripts/benchmark.py --help`. The script stores workload configuration and summaries separately from secrets. Record the code version, run time, number of clients, duration, resource configuration, successful RPS, error rate and p95/p99 for successful requests. By default, results go into a new `work/benchmarks/<UTC timestamp>/` directory: `report.json`, `measurements.json`, Locust CSV and logs. The measurement window includes ramp-up; metadata records the commit and whether the working tree was modified. Change one material parameter at a time when comparing results.

Default acceptance checks require successful requests and an error rate no greater than 1%; there is no minimum RPS or maximum p95 by default. To check an SLO, set `--min-success-rps` and `--max-p95-ms`; `--max-error-rate` changes the error budget. Passing the defaults does not establish target throughput.

The ingestion quota also applies during a benchmark. For throughput measurement, give a test client an appropriate quota in an isolated environment; do not disable production protection. First verify response correctness and idempotency, then measure CPU, I/O, database connections, locks and query plans. Total RPS with many rejected requests is not successful throughput.

The historical Locust CSV with 46.98% errors describes the previous implementation. Comparison requires accounting for missing metadata and unknown error causes; it is not a baseline of successful operation.

The current Docker image starts two Uvicorn workers. PostgreSQL is accessed through the synchronous ORM in an async adapter, with `CONN_MAX_AGE=0`; adjust worker and connection counts after measurement. HTTP accepts one event per request; the internal `BulkIngestorService` is not a public batch endpoint and does not use PostgreSQL COPY. Redis serves the quota, rather than processing events. Choose partitioning, pooling and a broker based on load profiles and delivery requirements, as described in [maintenance and modernization](Maintenance-EN).
