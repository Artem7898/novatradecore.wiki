# Application capabilities

[English](Features-EN) · [Русский](Features-RU) · [Home](Home)

NovaTradeCore 2.0.0 accepts normalized trade events from configured service clients, stores them in PostgreSQL and returns an exact trade value with a deterministic risk assessment. It runs on Django 5.2 LTS with Python 3.12/3.13 and exposes an ASGI HTTP application.

This page describes the implementation at source revision [`5a5662d`](https://github.com/Artem7898/novatradecore/commit/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a), checked on 2026-12-09.

## Implemented capabilities

| Capability | What the application does | Boundary |
|---|---|---|
| Normalized event intake | Accepts one event through `POST /api/v1/trades/ingest/` | The sender supplies the normalized symbol, side, amounts and source identifiers |
| Service authentication | Checks configured Bearer credentials with constant-time secret comparison | Tokens are provisioned and rotated by the operator; admin sessions are separate |
| Admission control | Applies a per-client fixed-window quota; defaults to 300 requests per 60 seconds | Production uses shared Redis; development cache is local to a process |
| Financial validation | Accepts positive finite decimal strings with up to 11 integer and 9 fractional digits | Quotes are limited to USD, USDT and USDC; unknown fields are rejected |
| Exact trade value | Calculates `notional = price × quantity` using Decimal arithmetic and returns the quote currency | No position accounting, fees, realized profit or FX conversion is calculated |
| Deterministic risk | Scores an event using two explicit thresholds and stores the score, reason and flag | These are simple rules, without market data or a statistical model |
| Idempotent persistence | Uses `(exchange_id, trade_id)` as the database-enforced event key | Identical retries reuse the original record; conflicting payloads are rejected |
| Atomic internal batches | Processes up to 5000 already validated events in one transaction | Python service only; sequential ORM calls, without a public batch HTTP route |
| Read-only trade administration | Displays, filters and searches recorded trades in Django admin | Trade add/change/delete actions are disabled in the admin interface |
| Health and diagnosis | Provides process liveness, database/cache readiness and structured application events | Monitoring, retention, dashboards and alerts require infrastructure configuration |
| Reproducible delivery | Provides a uv lockfile, regression/property/integration tests, CI, Docker and separate release commands | A successful build does not prove a deployment's availability or throughput |

## How an integration uses the service

An upstream adapter obtains a trade from its source, normalizes it to the [API contract](API-EN), and sends it with a configured service token. NovaTradeCore validates and persists the event, then returns its UUID, creation time, amounts, notional, quote currency and risk assessment. The application does not fetch trades from exchanges or execute exchange orders.

A practical integration can use the stored assessment for a downstream review workflow or another application decision. This repository does not deliver that assessment through a message broker, email, WebSocket or a dedicated alerts endpoint. Clients receive it in the ingestion response; operators can inspect persisted trades in admin.

Use stable source identifiers when retrying a delivery. The event key is shared across credentials: separate Bearer tokens do not create separate namespaces. The same `trade_id` is allowed for different exchanges. An identical retry preserves the original UUID, timestamp and stored risk; it does not update the record. Price strings such as `"1"` and `"1.0"` are numerically equivalent for replay comparison.

| Result | HTTP | Integration response |
|---|---|---|
| New event | `201` | Record the successful delivery |
| Identical event already stored | `200` | Treat it as a successful retry |
| Same key, different trade data | `409` | Investigate the original source event |
| Invalid credentials or payload | `401` / `422` | Correct configuration or input before retrying |
| Body above 64 KiB | `413` | Correct the sender's payload |
| Client quota exceeded | `429` | Observe `Retry-After` and reduce the request rate |
| Admission cache or trade storage unavailable | `503` | Use bounded retries with backoff and the original event key |

The full response and error contracts are in [API](API-EN). Network failure after a commit can leave the caller unsure whether the event was saved; retrying with the same key resolves that uncertainty without creating a second trade.

## What the risk score means

| Condition | Points | Persisted reason |
|---|---|---|
| `notional > 1000000` | 60 | `Large trade volume` |
| `quantity > 10000` | 40 | `Suspicious qty` |

Thresholds are strict: equality does not add points. The possible scores are 0, 40, 60 and 100; `is_high_risk` becomes true at 50. Both BUY and SELL use the same rules. If both conditions apply, reasons are joined with `; `; otherwise an event without reasons has `null`.

USD, USDT and USDC are treated at nominal 1:1 parity for these thresholds. `notional` is the event's value in the quote currency. It is not P&L, and the service does not assess stablecoin depeg, a portfolio's exposure or the quality of a trade decision.

## Three current weaknesses and practical next steps

| Weakness | Consequence | Next step |
|---|---|---|
| Limited risk model and market context | Two thresholds cannot establish portfolio risk, profit, fees, FX exposure or depeg risk | Agree on the required financial model, market data, units and acceptance tests before adding trading decisions |
| Synchronous persistence behind the async adapter | A transaction occupies a thread and connection; internal batches perform ORM work sequentially | Measure successful RPS, p95/p99, errors, database I/O and connection/lock usage; select pooling, batching/COPY or a queue only when measurements justify them |
| Production operations live outside the application | Health routes and Compose do not create backups, restore drills, alerting or a trusted TLS ingress | Follow [Operations](Operations-EN), rehearse migration and restore, configure monitoring and define deployment-specific availability targets |

There is no verified HFT, 15K writes/s or zero-downtime guarantee. The retained May 2026 Locust CSV concerns an earlier implementation: 33,711 requests, 15,837 failures (46.98%) and p95 270 ms. It does not establish current capacity. The present benchmark reports successful throughput, errors and latency for the tested configuration.

## Scope and reading path

The current application has no public list-trades endpoint, public batch endpoint, order execution, message workers, WebSocket alerts, automatically published OpenAPI schema or generated TypeScript SDK. A broker and `src-layout` remain decisions to make from actual integration needs and measured load.

Start with [Getting started](Getting-Started-EN), then read [API](API-EN), [Architecture](Architecture-EN), [Configuration](Configuration-EN), [Development](Development-EN) and [Operations](Operations-EN). Dependency and documentation maintenance are covered in [Maintenance](Maintenance-EN).

The repository states **Proprietary — all rights reserved**. Author: Artem Alimpiev, [ORCID](https://orcid.org/0009-0007-6740-7242). Use and redistribution require the rights holder's authorization.

Implementation references: [HTTP adapter](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/api/v1.py), [risk rules](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/services/risk_engine.py), [transactional ingestion](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/services/ingest_trade.py), [internal batches](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/services/bulk_ingestor.py), [admin](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/admin.py).
