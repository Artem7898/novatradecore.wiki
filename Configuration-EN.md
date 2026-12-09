# Configuration and secrets

[English](Configuration-EN) · [Русский](Configuration-RU) · [Home](Home)

## Choosing an environment

| Mode | `DJANGO_SETTINGS_MODULE` | Database | Cache |
|---|---|---|---|
| Local development | `config.settings.development` | PostgreSQL configured by `DATABASE_*` | Process-local `LocMemCache` |
| Default tests | `config.settings.test` | In-memory SQLite | Isolated `LocMemCache` |
| Integration tests | `config.settings.test` and `TEST_DATABASE_ENGINE=postgresql` | PostgreSQL configured by `DATABASE_*` | `LocMemCache` by default; the separate Redis test switches its own backend |
| Production | `config.settings.production` | PostgreSQL configured by `DATABASE_*` | Shared Redis configured by `REDIS_URL` |

`manage.py` selects development when the variable is unset. ASGI and WSGI entrypoints default to production. The Docker image also selects production, while development Compose explicitly overrides it with development. Administrative commands can specify `--settings=config.settings.test` or another module explicitly. Pytest uses the test settings configured in `pyproject.toml`.

Shared settings load `.env` from the project root through `python-dotenv` with `override=False`: existing process variables take precedence. Docker Compose separately uses `.env` to substitute `${...}` in YAML; production passes only the variables enumerated in Compose to the web container. Adding an arbitrary line to `.env` does not guarantee it reaches production web.

`make init` creates a new `.env` from [.env.example](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.env.example), generates random secrets, sets permissions to `0600` and preserves an existing file. It does not print secrets. The template with blank passwords is not a usable production configuration. `.env` is excluded from Git and the Docker build context; store production credentials separately with access controls, for example in a secret manager.

## Application variables

| Variable | Default / development behavior | Production requirements |
|---|---|---|
| `DJANGO_SETTINGS_MODULE` | Depends on the entrypoint, see above | `config.settings.production` |
| `SECRET_KEY` | The development fallback applies only when the variable is absent | Required; ≥50 characters and ≥10 distinct characters; a unique random secret |
| `ALLOWED_HOSTS` | When absent: `localhost,127.0.0.1,[::1]` | Required nonempty comma-separated host list; no `*`, URL scheme or `/` |
| `INGEST_API_TOKENS` | `{}` — ingestion is closed | Nonempty JSON object of client names and generated tokens; each token ≥32 characters |
| `INGEST_RATE_LIMIT` | `300` | Integer from 1 to 1,000,000; requests per client name per window |
| `INGEST_RATE_WINDOW_SECONDS` | `60` | Integer from 1 to 86,400; fixed-window duration |
| `DATABASE_NAME` | `novatrade` | Database name; production Compose requires an explicit value |
| `DATABASE_USER` | `nova` | Runtime role with DML privileges; production Compose requires an explicit value |
| `DATABASE_PASSWORD` | Empty | Required; ≥32 characters, generated secret |
| `DATABASE_HOST` | `postgres` | PostgreSQL address; Compose explicitly sets `postgres` |
| `DATABASE_PORT` | `5432` | PostgreSQL port; Compose explicitly sets `5432` |
| `REDIS_URL` | This variable does not switch the development cache | Required URL with a host and `redis://` or `rediss://` scheme |
| `SECURE_SSL_REDIRECT` | Development does not read this setting from the environment | Defaults to `true`; only `true` / `false`, case-insensitive |
| `TRUST_PROXY_HEADERS` | Development does not read this setting from the environment | Defaults to `false`; only `true` / `false` |
| `SECURE_HSTS_SECONDS` | Development does not read this setting from the environment | Defaults to `3600`; integer from 1 to 31,536,000 |
| `CSRF_TRUSTED_ORIGINS` | Not read from the environment in development | Optional comma-separated origins including schemes, for Django admin |

Production rejects secrets with obvious placeholder prefixes: `django-insecure-`, `replace-`, `change-me`, `test-token` and `development-`. Length and format checks do not replace random generation and secure storage. Use separate credentials in separate environments. An empty `SECRET_KEY=` in `.env` is different from an absent variable and does not activate the development fallback.

`INGEST_API_TOKENS` is a JSON object mapping `client name → secret string`. A name is a nonempty string of at most 100 characters; a token is a nonempty ASCII string of at most 1024 characters without whitespace. Different clients must have different token values. JSON in `.env` may be enclosed in single quotes, as `make init` does. The HTTP API does not issue tokens and tokens have no built-in expiration; the operator manages their lifecycle. See [service-token rotation](Operations-EN#service-token-rotation).

Production Redis uses the key prefix `novatradecore` and socket connection/read timeouts of 2 seconds each. A shared quota requires consistent clients, windows and limits, plus a common Redis, across replicas. Use a separate Redis database/namespace for independent environments. Admission-control failure rejects requests with `503`. A `REDIS_URL` in `.env` does not turn the development `LocMemCache` into a Redis cache.

## PostgreSQL, Compose and container startup

| Variable | Used by | Purpose |
|---|---|---|
| `POSTGRES_ADMIN_PASSWORD` | Production PostgreSQL bootstrap | Password for the `postgres` role; not passed to runtime web |
| `MIGRATION_DATABASE_USER` | Production PostgreSQL bootstrap and release | `nova_migrator` in the template; a separate schema-owner and migration role |
| `MIGRATION_DATABASE_PASSWORD` | Production PostgreSQL bootstrap and release | Migration-role password; release passes it to the application as `DATABASE_PASSWORD` |
| `REDIS_PASSWORD` | Compose Redis | `requirepass` password; must match credentials in `REDIS_URL` |
| `DATABASE_WAIT_TIMEOUT` | PostgreSQL wait script in the entrypoint | Defaults to 60 seconds; allowed range 1–300 |
| `WAIT_FOR_DATABASE` | Container entrypoint | Defaults to `1`; waits only when its value is the string `1` |
| `APP_IMAGE_TAG` | Production Compose | Defaults to `local`; set a unique tag for a specific release |
| `ENV_FILE` | Only the web `env_file` in development Compose | Defaults to `.env`; does not automatically change Compose's own substitution file |

To use another Compose substitution file, pass its `--env-file` option; also check the selected development web `env_file`. Do not publish `docker compose config` output if it exposes substituted secrets. Production Compose does not enumerate `WAIT_FOR_DATABASE`: changing it requires an explicit environment override, not only a line in `.env`.

On a new PostgreSQL volume, bootstrap creates separate runtime and migration roles without SUPERUSER. Their names must differ from each other and from `postgres`. Runtime receives DML privileges; release owns objects and executes DDL. Production web receives neither bootstrap nor migration secrets; release substitutes its own database credential pair. Production settings validate the release password as `DATABASE_PASSWORD`, so it must also meet the ≥32-character requirement.

Initialization SQL is not rerun on an existing volume. Changing a line in `.env` does not change a role's password in an existing database. Moving to separate roles requires checking ownership and privileges on a restored copy. See [operations](Operations-EN) for updates, migrations and backups. Development Compose uses one database role and does not demonstrate production privilege separation.

The entrypoint waits for the database for a bounded time, then executes the supplied command. It does not run migrations or `collectstatic` automatically. Persistent Django connections are disabled for ASGI (`CONN_MAX_AGE=0`); connection health checks are enabled, and the PostgreSQL connection timeout is 10 seconds. These are fixed code settings, not `.env` variables.

## HTTPS, proxy and limits

Production enables secure session/CSRF cookies, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, `X-Frame-Options: DENY`, HTTPS redirects and HSTS. HSTS subdomains and preload are intentionally disabled: adopting them requires reviewing every affected domain. Current configuration validation does not allow `SECURE_HSTS_SECONDS=0`.

TLS terminates at a trusted reverse proxy. Enable `TRUST_PROXY_HEADERS=true` only if HTTP backend access is restricted to that proxy and the proxy removes client-supplied `X-Forwarded-Proto` before setting a verified value. Otherwise, do not trust the forwarded header. When required, `CSRF_TRUSTED_ORIGINS` specifies origins such as `https://trades.example.org` for the CSRF-protected admin, not Bearer ingestion.

Health paths are exempt from HTTPS redirects for internal probes. The container healthcheck accesses loopback with an allowed `Host` selected from `ALLOWED_HOSTS`. Do not add a wildcard for a healthcheck. Production Compose publishes the API only on `127.0.0.1:8000`; PostgreSQL and Redis ports are not published externally.

The 64 KiB ingestion body limit is defined by `DATA_UPLOAD_MAX_MEMORY_SIZE`, not `.env`. Ingress queue and connection limits, TLS certificates and `/static/` serving are configured outside the application. An HTTP `200` liveness response does not confirm successful migrations or database writes.

## Tests and load testing

| Variable | Behavior |
|---|---|
| `TEST_DATABASE_ENGINE` | Defaults to `sqlite`; accepts `postgresql`; other values are rejected |
| `TEST_REDIS_URL` | Dedicated Redis URL for the admission-control integration test |
| `REDIS_URL` during PostgreSQL tests | Redis-test fallback when `TEST_REDIS_URL` is absent; does not switch the global test cache |
| `BENCHMARK_TOKEN` | Service token for Locust/benchmark; when absent, the wrapper may select a key from `INGEST_API_TOKENS` |
| `BENCHMARK_SUMMARY_PATH` | Locust JSON-summary path; the wrapper sets it |

Test settings fix a separate `SECRET_KEY`, service token and quota, disable HTTPS redirects and secure cookies, and use a fast test password hasher. Do not use them for deployments accessible to users. The shared settings module loads before test overrides: malformed `INGEST_API_TOKENS` JSON or invalid numeric limits in the environment can prevent tests from loading too.

PostgreSQL tests require a separate database and a role allowed to create the test database; Redis tests require dedicated test Redis, not the production namespace. See [development and checks](Development-EN) for complete commands. Benchmark options (`--token-client`, load parameters, SLOs and output files) are listed by `uv run --frozen --group load python scripts/benchmark.py --help` and described in [load testing](Operations-EN#load-testing).

Sources: [shared settings](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/config/settings/base.py), [development](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/config/settings/development.py), [production](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/config/settings/production.py), [test](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/config/settings/test.py), [production Compose](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/docker-compose.production.yml), [`.env` generator](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/scripts/init_env.py), [entrypoint](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/entrypoint.sh).
