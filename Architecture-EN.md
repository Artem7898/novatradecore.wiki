# NovaTradeCore Architecture

[English](Architecture-EN) · [Русский](Architecture-RU) · [Home](Home)

Documentation and source revision: **2026-12-09**, commit [`5a5662d`](https://github.com/Artem7898/novatradecore/commit/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a).

NovaTradeCore 2.0.0 accepts normalized trade events, validates financial data, calculates trade value and a deterministic risk assessment, then persists the result in PostgreSQL. The HTTP application runs on Django 5.2 LTS through ASGI; supported Python versions are 3.12 and 3.13. Production request quotas are shared through Redis.

This page describes the implemented architecture. Future work is covered in [maintenance](Maintenance-EN); deployment and migration procedures are in [operations](Operations-EN).

## Project structure and module boundaries

The project uses a flat layout: `config` and `trades` are top-level packages in the repository. `setuptools` includes only `config*` and `trades*` in the wheel, excluding `tests*`. This is a conventional Django project structure; adopting `src-layout` should address a concrete packaging or import-control need.

| Path | Responsibility and dependencies |
|---|---|
| `config/asgi.py`, `config/wsgi.py` | Server entry points; select production settings by default |
| `config/settings/` | Shared configuration and separate development, test and production settings |
| `config/urls.py`, `config/health.py` | Routes, liveness and readiness |
| `trades/api/v1.py` | HTTP adapter: authorization, JSON parsing, validation, service invocation and status codes |
| `trades/api/security.py` | Service Bearer tokens and shared fixed-window rate limiting |
| `trades/api/dependencies.py` | `IngestTradeService` factory; a simple service replacement point in the adapter |
| `trades/schemas/` | Pydantic input and output contracts |
| `trades/domain/money.py` | Pure exact `Decimal` arithmetic, without Django or I/O |
| `trades/services/ingest_trade.py` | Application use case, transaction, idempotency and ORM persistence |
| `trades/services/risk_engine.py` | Deterministic risk rules; depends on schemas and the financial calculation |
| `trades/services/bulk_ingestor.py` | Bounded atomic batches using the same persistence rules |
| `trades/models/`, `trades/migrations/` | ORM model and database schema evolution |
| `trades/admin.py` | Trade inspection without create, update or delete through admin |
| `trades/management/commands/validate_trade_data.py` | Legacy-data preflight and downgrade-constraint checks |
| `scripts/`, `Makefile`, Compose files | Environment initialization, release procedure, health checks and measurements |
| `tests/` | Contract, service, HTTP, migration and integration checks |

The separation follows a layered architecture: HTTP adapter → application service → financial calculation and ORM. Full Clean/Hexagonal Architecture is not implemented: the application service imports the Django model directly, repository ports are absent, and risk rules use Pydantic schemas. Additional abstractions should follow actual storage alternatives or integration requirements.

`__init__.py` files mark Python packages. `trades.models` explicitly exports `Trade`; other classes and functions are imported from their concrete modules, such as `trades.services.ingest_trade.IngestTradeService`. The empty `trades/api/endpoints/` package contains no registered endpoints. No independently stable library API for external Python consumers is declared; the client contract is HTTP API v1.

## Request flow

```mermaid
flowchart TD
    Client[Service client] --> Proxy[Reverse proxy and TLS]
    Proxy --> HTTP[Django ASGI: POST /api/v1/trades/ingest/]
    HTTP --> Auth[Bearer token validation]
    Auth --> Rate[Per-client request quota]
    Rate <--> Redis[(Redis in production)]
    Rate --> Schema[JSON and TradeSchemaIn]
    Schema --> Service[IngestTradeService.ingest]
    Service --> Bridge[sync_to_async: thread_sensitive]
    Bridge --> Transaction[transaction.atomic]
    Transaction --> Risk[Decimal: notional and risk rules]
    Risk --> ORM[ORM get_or_create and replay validation]
    ORM <--> DB[(PostgreSQL)]
    ORM --> Result[Trade and created flag]
    Result --> Response[TradeSchemaOut: JSON, 201 or 200]
```

1. `config.urls` routes the request to `trades.api.v1.ingest_trade`. Only `POST` is permitted.
2. The Bearer token and request quota are checked before the body is parsed. Secrets are compared with `secrets.compare_digest`; the Redis key contains a hash of the client name. Unavailable admission control prevents writes.
3. JSON is validated by the immutable, strict `TradeSchemaIn`; unknown fields are forbidden. The body limit is 64 KiB.
4. The service moves the entire synchronous ORM block and transaction through `sync_to_async(..., thread_sensitive=True)`. `close_old_connections()` runs before and after the operation, including calls outside HTTP. `CONN_MAX_AGE=0` disables persistent Django connections.
5. Risk and notional are calculated inside the transaction, and `get_or_create` uses the event key. New results are persisted together; replayed input is compared with stored values.
6. The adapter serializes the trade and returns `201` for creation or `200` for an identical replay. An event-key conflict returns `409`; a storage error returns `503` without database details.

Detailed fields and error codes are in [API](API-EN). ASGI alone does not make synchronous ORM work nonblocking: the bridge moves the work off the event loop, but the transaction still occupies a thread and a connection. Concurrent performance requires measurement.

## Financial contract

`price` and `quantity` must be positive, finite decimal strings: up to 11 integer digits, 9 fractional digits and 20 significant digits. JSON numbers, exponent notation, signs, `NaN`, `Infinity`, leading zeros such as `01`, and excess precision are rejected. Zero is forbidden.

Storage uses `numeric(20, 9)` for price and quantity and `numeric(40, 18)` for notional:

```text
notional = price × quantity
quote_currency = the right-hand part of symbol
```

`calculate_notional` uses a local decimal context with precision 40 and the `Inexact` trap. Multiplication of valid operands therefore does not silently round to the default 28 digits. JSON price, quantity and notional values are decimal strings.

`notional` is the trade value in its quote currency. It is not profit or loss: the system does not calculate position cost basis, fees or realized P&L. The nullable `pnl` field preserves historical records; new ingestion neither populates it nor exposes it through the API.

Supported symbols follow `[A-Z0-9]{1,14}/(USD|USDT|USDC)`. Risk rules compare these quote currencies at nominal 1:1 parity; FX conversion, stablecoin depeg assessment and a market oracle are absent. The side must be `BUY` or `SELL`. `exchange_id` and `trade_id` are nonempty, contain no whitespace, and have maximum lengths of 50 and 100 respectively.

### Risk assessment

| Condition | Score addition | Reason |
|---|---|---|
| `notional > 1000000` | 60 | `Large trade volume` |
| `quantity > 10000` | 40 | `Suspicious qty` |

Thresholds are strict: equality does not add points. The total is 0, 40, 60 or 100; `is_high_risk = risk_score >= 50`. Reasons are joined with `; `; no matching rule returns `null`. BUY and SELL use the same rules. This is simple deterministic business logic, without market data, a statistical model or trading recommendations.

## Idempotency and transactions

The pair `(exchange_id, trade_id)` identifies an event and is protected by a database unique constraint. The same `trade_id` is permitted at different exchanges.

A replay is identical when `symbol`, `side`, `price` and `quantity` match. Monetary values are compared as `Decimal`, so `"1"` and `"1.0"` represent the same price. An identical replay returns the stored trade with its original `id`, `created_at` and risk assessment; new input does not overwrite it. Changed input under the same key raises `TradeConflictError` and returns HTTP `409`.

`get_or_create` relies on database uniqueness for concurrent requests. Calculation and persistence of a single trade run inside one `transaction.atomic`. There is no separate outbox, delivery queue or guarantee of event delivery by the client; clients must retry eligible requests with the same key.

`BulkIngestorService.bulk_insert_trades` is an internal Python service, not a public batch endpoint. It accepts already validated `TradeSchemaIn` instances, allows at most 5000 items and returns an empty list for empty input. Each item uses the same `persist`; the whole batch is one transaction and rolls back on a conflict or error. The returned list preserves input order, including repeated references to a trade for identical events. The implementation calls the ORM sequentially, uses neither PostgreSQL COPY nor `bulk_create`, and makes no throughput guarantee.

## Persistence model

The main table is `trades_trade`.

| Fields | Type and meaning |
|---|---|
| `id` | UUID primary key, generated by the application |
| `exchange_id`, `trade_id` | Event identity with composite uniqueness |
| `symbol`, `side` | Market and trade side |
| `price`, `quantity` | `numeric(20, 9)`, positive values below `10^11` |
| `notional`, `quote_currency` | `numeric(40, 18)`, positive notional below `10^22`; quote currency |
| `risk_score`, `is_high_risk`, `risk_reason` | Score from 0 to 100, resulting flag, and nullable reason up to 200 characters |
| `pnl` | Nullable `numeric(20, 9)`, historical data only |
| `created_at` | Timezone-aware creation time; project settings use UTC |

Database constraints validate bounds for price, quantity, notional and score, and the permitted side. They do not replace the entire input contract: for example, `notional = price × quantity`, the quote currency's correspondence to the symbol, and consistency between risk fields are enforced by the service rather than SQL constraints. Direct SQL or ORM writes bypassing the service can violate these relationships. Trade admin forbids event modification, but this is not a global UPDATE/DELETE prohibition for the database role.

Separate indexes cover `symbol`, `exchange_id` and `created_at`; the composite `idx_trades_symbol_created` covers `(symbol, created_at DESC)`. Event-pair uniqueness also creates its corresponding index. The model orders records newest first by default; no public trade-list endpoint is implemented.

## Migration sequence

| Migration | Behavior |
|---|---|
| `0001_initial` | Historical table with globally unique `trade_id` and nullable `pnl` |
| `0002_add_hot_index_trades` | Historical migration without `operations`: Django does not automatically call its `upgrade`/`downgrade` methods; the file preserves migration history |
| `0003_financial_contract` | Adds notional, quote currency and risk reason; validates historical records, computes exact notional and currency; replaces global uniqueness with exchange/event uniqueness and adds constraints |
| `0004_concurrent_symbol_index` | Repairs the missing index and synchronizes migration state; uses `CREATE INDEX CONCURRENTLY` on PostgreSQL and ordinary creation on SQLite |

`0003` is atomic and reads/updates data in batches of 1000. A legacy record that cannot be repaired automatically stops the migration with its identifier; a partial backfill must not be treated as success. Historical `pnl` and previously calculated risk are not recalculated. Before migrating, run `validate_trade_data`, take a backup and stop all old writers: transactional backfill and DDL can block a large table.

`0004` is non-atomic, as required for a concurrent PostgreSQL index. An existing invalid index stops the migration and must be repaired. A concurrent index does not make the full migration chain safe for deployment without downtime.

Downgrading to global uniqueness may become impossible after the same `trade_id` appears at different exchanges. `validate_trade_data --check-downgrade` detects this conflict but does not repair records. Recovery procedures are covered in the [runbook](Operations-EN).

## Operational boundaries and further development

- Production PostgreSQL is the source of truth. Redis provides admission control and participates in readiness; it is neither trade storage nor a message broker.
- `GET /health/live/` checks that the application responds; `GET /health/ready/` also executes `SELECT 1` and accesses the cache. Diagnostic secrets are not returned to clients.
- Test SQLite and LocMemCache support quick checks but do not reproduce PostgreSQL locking, concurrent indexes or shared Redis quotas. CI uses PostgreSQL and Redis for the corresponding integrations.
- Migrations and static collection run as a separate release step; production web processes should not have DDL privileges. Deployment requires configured TLS/reverse proxy, secrets, database roles and observability.
- The application has no broker, background workers, WebSocket, automatic OpenAPI/TypeScript SDK or demonstrated HFT throughput. Historical load results do not prove the performance of the current implementation.

Development priorities remain API protection, financial correctness and reproducible checks, followed by real-load measurements. Those measurements should guide decisions about connection pooling, COPY/batching, new indexes, a durable queue, service separation or `src-layout`.

## Three weaknesses and priorities

| Weakness | Practical consequence | Priority and next action |
|---|---|---|
| Limited risk model: two thresholds, nominal 1:1 USD/USDT/USDC treatment, no position, fee or market data | The score is not a complete trading-risk assessment, P&L calculation or sufficient basis for a trading decision | **P1:** agree the score's permitted meaning and scope with the business; before expanding markets, define market/FX-data contracts and separate financial-correctness checks |
| Synchronous ORM and sequential batches; target-deployment performance is unproven | Threads, connections and long transactions can limit throughput; ASGI and the 5000-item bound do not demonstrate 15K writes/s | **P2:** measure successful RPS, errors, p95/p99, connections, locks and CPU/I/O on the actual configuration, then select pooling, COPY/batching or a queue |
| Production procedures depend on external infrastructure and operator actions | Compose/CI do not establish TLS, branch protection, backup/restore, alerts or a safe migration window; skipped steps threaten availability and data | **P1:** verify roles and secrets, rehearse backup/restore and migrations on a copy, document stopping all writers, and configure readiness and alerts before production release |

`P1` means resolve before the corresponding production use; `P2` means measure before optimizing and adding complexity. These are concrete application limitations, not claims of an ongoing incident. API protection, financial invariants and reproducible checks remain prerequisites for architectural expansion.

## Sources and related guides

Sources are pinned to the same revision as this page:

- [Dependencies and packaging](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/pyproject.toml), [routes](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/config/urls.py), [HTTP adapter](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/api/v1.py), [authentication and quota](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/api/security.py).
- [Input schema](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/schemas/requests.py), [output schema](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/schemas/responses.py), [financial arithmetic](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/domain/money.py), [risk rules](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/services/risk_engine.py).
- [Transactional service](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/services/ingest_trade.py), [batch service](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/services/bulk_ingestor.py), [model](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/models/trade.py), [0001](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/migrations/0001_initial.py), [0002](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/migrations/0002_add_hot_index_trades.py), [0003](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/migrations/0003_financial_contract.py), [0004](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/migrations/0004_concurrent_symbol_index.py), [preflight command](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/management/commands/validate_trade_data.py).

Related pages: [features](Features-EN), [getting started](Getting-Started-EN), [API](API-EN), [configuration](Configuration-EN), [development and tests](Development-EN), [operations](Operations-EN), [maintenance](Maintenance-EN).
