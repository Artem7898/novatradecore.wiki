# HTTP API

[English](API-EN) · [Русский](API-RU) · [Home](Home)

This page describes the implemented API v1 contract. The public API accepts one normalized trade event per request. The project has no HTTP endpoint for batch ingestion, trade listing, WebSocket, an automatically published OpenAPI schema or service-token issuance.

## Routes

| Method and path | Purpose | Access |
|---|---|---|
| `POST /api/v1/trades/ingest/` | Persist an event and its risk assessment | Service Bearer token |
| `GET /health/live/` | Check whether the process responds | No Bearer token |
| `GET /health/ready/` | Check database and cache connectivity | No Bearer token |
| `/admin/` | Django admin; trade records are read-only | Django session authentication and user permissions |

Use paths with a trailing `/`: event ingestion should not depend on redirecting a POST request. `Host` validation and production middleware apply to all routes. Django serves `/static/` itself only when `DEBUG=True`; production requires a separate static server or reverse proxy.

## Authentication and quota

Send an `Authorization: Bearer <token>` header. The operator configures tokens in `INGEST_API_TOKENS`; the request does not contain a client name. The `Bearer` scheme is case-insensitive. An admin session does not replace an ingestion service token. The ingestion endpoint is exempt from CSRF checks, so protect its Bearer token and send it over HTTPS.

The code compares the credential against every configured key using `secrets.compare_digest`. A missing, unknown or excessively long credential returns `401` with `WWW-Authenticate: Bearer`. The JSON body is not parsed for such a request. The allowed HTTP method is checked before authentication.

The default allowance is 300 authenticated requests per client name in a fixed 60-second window. The counter is shared by application instances using the same production Redis and key prefix. The cache key contains a SHA-256 hash of the client name, not the token. A short burst is possible at window boundaries: this quota does not provide a constant request rate.

Every authenticated request admitted to payload validation consumes quota, including invalid JSON, conflicting events and idempotent retries. Exhausting the quota returns `429` and `Retry-After`, expressed as seconds until the next window. If the counter is unavailable, ingestion stops with `503` and `Retry-After: 1`; a Redis failure does not bypass admission control. Development uses a process-local cache, which cannot enforce a shared quota across multiple processes.

## Ingestion request

The recommended `Content-Type` is `application/json`. The body must be a JSON object containing exactly these fields:

| Field | JSON type | Constraints |
|---|---|---|
| `symbol` | string | `^[A-Z0-9]{1,14}/(?:USD\|USDT\|USDC)$`, at most 20 characters overall |
| `side` | string | Exactly `BUY` or `SELL`, case-sensitive |
| `price` | string | Positive finite decimal amount; at most 11 integer digits and 9 fractional digits |
| `quantity` | string | Same rules as `price` |
| `exchange_id` | string | 1–50 characters, without whitespace |
| `trade_id` | string | 1–100 characters, without whitespace |

All fields are required; additional fields are forbidden. Values are not trimmed or automatically converted to uppercase. `price` and `quantity` accept strings only, such as `"150.25"`, `"1"` and `"0.000000001"`. JSON numbers, `+`/`-` signs, exponents, leading zeroes such as `"01"`, `".5"`, `"1."`, `NaN`, infinity, zero and excessive precision are rejected. The maximum accepted value is `"99999999999.999999999"`.

The application body limit is 64 KiB (`DATA_UPLOAD_MAX_MEMORY_SIZE`). Configure a size limit on the reverse proxy as well. Invalid JSON, another JSON value type and a schema violation produce the same short error without reflecting input data.

Example body:

```json
{
  "symbol": "SOL/USDT",
  "side": "BUY",
  "price": "150.250000000",
  "quantity": "10.500000000",
  "exchange_id": "binance",
  "trade_id": "example-trade-001"
}
```

This example targets the local service. Set `INGEST_TOKEN` securely in the environment to match a configured key. The secret is not embedded in the command text; the private header file is temporary and removed when the shell exits:

```bash
(
  umask 077
  header_file=$(mktemp)
  trap 'rm -f "$header_file"' EXIT
  printf 'Authorization: Bearer %s\n' "${INGEST_TOKEN:?Set INGEST_TOKEN securely}" > "$header_file"
  curl --fail-with-body --silent --show-error \
    --header @"$header_file" \
    --header 'Content-Type: application/json' \
    --data '{"symbol":"SOL/USDT","side":"BUY","price":"150.250000000","quantity":"10.500000000","exchange_id":"binance","trade_id":"example-trade-001"}' \
    http://127.0.0.1:8000/api/v1/trades/ingest/
)
```

Use an HTTPS URL for a remote environment. Do not publish environment dumps, `.env`, tokens or the temporary header file. Repeating this example with the same event key returns the existing trade.

## Successful response and financial meaning

A new trade returns `201`; an identical retry returns `200`. The UUID and timestamp in this example response are illustrative:

```json
{
  "id": "2b9eddf2-94dc-4a79-811e-d35ee9b3eb7b",
  "symbol": "SOL/USDT",
  "side": "BUY",
  "price": "150.250000000",
  "quantity": "10.500000000",
  "notional": "1577.625000000000000000",
  "quote_currency": "USDT",
  "risk": {
    "is_high_risk": false,
    "risk_score": "0",
    "reason": null
  },
  "created_at": "2026-12-08T10:00:00Z"
}
```

`id` is a server-generated UUID; `created_at` is the record creation time, not the exchange event time. Monetary amounts and `risk_score` are serialized as strings; the number of trailing zeroes is not part of the contract. Clients must parse them with a decimal type, not `float`. `exchange_id` and `trade_id` form the request event key but are not included in the current response.

`notional = price × quantity` is the exact trade value in `quote_currency`, without rounding to cents. It is not P&L: the service does not account for position cost basis, fees or realized profit. New ingestion neither populates the historical database field `pnl` nor returns it through the API.

The risk assessment is deterministic:

| Condition | Points | Reason |
|---|---|---|
| `notional > 1000000` | +60 | `Large trade volume` |
| `quantity > 10000` | +40 | `Suspicious qty` |
| Neither condition applies | 0 | `null` |

`is_high_risk` is `true` for a total of at least 50 points. When both conditions apply, the reasons are joined as `Large trade volume; Suspicious qty`. Thresholds are strict: equality alone adds no points. USD, USDT and USDC amounts are compared nominally 1:1; FX rates and stablecoin depegging are not modeled. These are simple business rules, not an investment model or a complete market-risk model.

## Idempotency and delivery

The unique event key is `(exchange_id, trade_id)`, shared across all service clients. Different exchanges may use the same `trade_id`; separate Bearer tokens do not create separate event namespaces.

A retry compares `symbol`, `side`, numeric `price` and numeric `quantity`. Consequently, `"150.25"` and `"150.250000000"` are equivalent. A matching retry returns the original `id`, `created_at` and stored risk assessment; it neither creates a row nor updates the event. Changing a compared field while reusing the key returns `409` and preserves the original record. The check and persistence run in a transaction backed by a database uniqueness constraint.

When the network outcome is uncertain, resend the same key and content. Honor `Retry-After` following `429`; use bounded retries with backoff for transient network errors and `503`. A `409` needs investigation against the source event, while `401` and `422` require correcting credentials or payload. Idempotency alone does not guarantee delivery by the sender.

## Errors

| HTTP | JSON `error` field | Additional information |
|---|---|---|
| `401` | `Unauthorized` | `WWW-Authenticate: Bearer` |
| `409` | `Event key conflicts with an existing trade` | Event-key conflict |
| `413` | `Request body too large` | Body limit exceeded |
| `422` | `Invalid trade payload` | Invalid JSON or schema |
| `429` | `Rate limit exceeded` | `Retry-After` until the next window |
| `503` | `Admission control unavailable` | `Retry-After: 1`; quota counter failure |
| `503` | `Trade storage unavailable` | Database error during persistence |

Example error body: `{"error":"Invalid trade payload"}`. An unsupported method returns Django `405` with an `Allow` header; the body is not necessarily JSON. Middleware and reverse-proxy responses, including invalid `Host` errors and HTTPS redirects, have their own formats. Clients must therefore not assume this JSON contract applies to every HTTP response.

## Health and admin

Both health endpoints return `{"status":"ok"}` and `200` on success. Liveness does not access the database or cache. Readiness executes `SELECT 1` and a cache read; handled dependency failures return `{"status":"unavailable"}` and `503`. Readiness checks connectivity, but does not prove that all migrations are applied, writes succeed or data is correct. A successful cache check does not require the probe key to exist. Production health paths are exempt from HTTPS redirects for internal probes; apply the intended external-access policy at ingress.

Django admin permits viewing trades and disallows adding, changing or deleting them through its interface. Create an administrator separately; an ingestion service token is not an admin account. Trade-event writes should pass through the validated ingestion contract.

Contract sources: [routes](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/config/urls.py), [HTTP adapter](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/api/v1.py), [admission control](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/api/security.py), [input schema](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/schemas/requests.py), [response schema](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/schemas/responses.py), [transactional service](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/services/ingest_trade.py), [risk engine](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/trades/services/risk_engine.py).
