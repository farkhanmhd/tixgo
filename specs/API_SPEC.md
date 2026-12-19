# TixGo: API Specification

| | |
|---|---|
| **Project** | TixGo, a flash-sale event ticketing REST API |
| **Status** | Draft v0.1 (PRD D1 to D10, FEATURES D11 to D13, DATA_MODEL D14 to D21 locked) |
| **Date** | 2026-12-19 |
| **Inputs** | `PRD.md`, `FEATURES.md`, `ARCHITECTURE.md`, `DATA_MODEL.md` |
| **Feeds** | `TESTING.md`, `TASKS.md` |

This is the **design contract** for the HTTP API. The interactive reference (Scalar) is generated later from handler annotations; if the two ever disagree, fix the code or this document, not both silently. Field names match `DATA_MODEL.md`; behavior matches `FEATURES.md`.

---

## 1. Conventions

### 1.1 Base URLs and versioning

| Surface | Base URL (local) | Audience |
|---|---|---|
| Public API | `http://localhost:8080/api/v1` | Clients |
| Internal API | `http://localhost:8080/internal/v1` | Payment mini-service only |
| Operational | `http://localhost:8080/healthz`, `/readyz`, `/docs` | Orchestrator, developers |
| Payment mini-service | `http://localhost:9090` | API and testers (section 7) |

- The major version is in the path. Adding fields or endpoints is non-breaking; removing or changing meaning needs `/api/v2`.
- Unknown JSON fields in requests are rejected (strict parsing).

### 1.2 Format rules

| Topic | Rule |
|---|---|
| Content type | `application/json; charset=utf-8` for requests and responses (exports excepted) |
| Field naming | `snake_case` |
| IDs | UUID strings (v7) |
| Money | Integer minor units, never decimals. `"price": 750000` with `"currency": "IDR"` means Rp750,000 |
| Timestamps | RFC 3339 in UTC with `Z`, for example `"2027-03-20T12:00:00Z"` (BR-27) |
| Dates (filters) | `YYYY-MM-DD`, interpreted as UTC days |
| Enums | Lowercase snake_case strings exactly as in `DATA_MODEL.md` section 3.2 |
| Null | Nullable fields are present with `null`, not omitted |
| Body limit | 1 MB; larger requests get `PAYLOAD_TOO_LARGE` |

### 1.3 Response envelopes

**Success, single resource**

```json
{ "data": { "id": "0193b5c2-..." } }
```

**Success, list**

```json
{
  "data": [ { "id": "..." } ],
  "meta": {
    "pagination": { "page": 1, "page_size": 20, "total_items": 134, "total_pages": 7 }
  }
}
```

**Error (all failures, one shape)**

```json
{
  "error": {
    "code": "TICKETS_SOLD_OUT",
    "message": "Regular is sold out.",
    "details": [ { "field": "items[0].category_id", "reason": "sold_out", "available": 0 } ],
    "request_id": "0193b5c2-7f4a-7c1e-9b0d-2d1f0a5e8a11"
  }
}
```

- `code` is stable and machine-readable; `message` is for humans and may change.
- `details` is an array that may be empty. For validation errors it lists every failing field.
- `request_id` equals the `X-Request-ID` response header and appears in server logs.
- `204 No Content` responses have no body.

### 1.4 Pagination

Query parameters: `page` (default 1, minimum 1) and `page_size` (default 20, maximum 100; larger values are rejected with `VALIDATION_FAILED`). A page beyond the last returns an empty `data` array, not an error. Responses carry `meta.pagination`.

### 1.5 Authentication

- Header: `Authorization: Bearer <access_token>`. The security scheme in the docs is named `BearerAuth`.
- Tokens are JWTs valid for 15 minutes (D7). There is no refresh; log in again.
- The role is read from the token. A role change (for example organizer approval) takes effect at the next login.
- Roles per endpoint are shown in each card. `any` means any authenticated user.

### 1.6 Headers

| Header | Direction | Used on | Meaning |
|---|---|---|---|
| `Authorization` | request | protected routes | Bearer token |
| `X-Request-ID` | request (optional), response (always) | all | Correlation ID. A client value (8 to 64 safe characters) is reused; otherwise generated |
| `Idempotency-Key` | request | `POST /bookings` | Optional, 8 to 100 characters. See 1.9 |
| `Retry-After` | response | `429`, `503` | Seconds to wait |
| `Location` | response | `201` | URL of the created resource |
| `X-Service-Token` | request | internal routes | Shared secret of the mini-service |
| `X-Webhook-Signature`, `X-Webhook-Timestamp` | request | webhook receiver | See section 7.3 |
| `Cache-Control: no-store` | response | authenticated routes | No HTTP caching; caching is done in Redis |

### 1.7 Status code policy (D23)

| Code | Use |
|---|---|
| 200 | Success with a body |
| 201 | Resource created (with `Location`) |
| 204 | Success with no body (delete) |
| 400 | Request cannot be parsed (malformed JSON, wrong types, bad query syntax) |
| 401 | Missing, invalid or expired token, or bad credentials |
| 403 | Authenticated but the role or ownership does not allow the action |
| 404 | Resource does not exist **or is not visible to the caller** (see 1.8) |
| 409 | **Any rejection caused by the current state of the system**: sold out, limit reached, sale closed, invalid state transition, duplicates |
| 413 | Body too large |
| 415 | Content type is not JSON |
| 422 | The request is well-formed but its **own values** fail validation (field rules and cross-field rules, including date relations to the parent resource) |
| 429 | Rate limited |
| 500 | Unexpected error |
| 503 | A dependency is unavailable or rebuilding (`STOCK_UNAVAILABLE`, `PAYMENT_GATEWAY_UNAVAILABLE`) |
| 504 | Request timeout |

Simple test: *would the same request succeed if the server's data were different?* If yes it is `409`. If it would fail no matter what, it is `422`.

### 1.8 404 versus 403 (D22)

- If the caller **cannot see the resource at all**, answer `404`. This covers: bookings and payments of other users, draft or unpublished events for non-owners, organizer requests of others.
- If the resource is **visible** to the caller but the action is not allowed, answer `403`. This covers: editing a published event owned by another organizer, calling an admin route as a customer.

This prevents probing for the existence of private data.

### 1.9 Idempotency

| Boundary | Mechanism |
|---|---|
| `POST /bookings` | Optional `Idempotency-Key`. Same key and same body within 24 hours returns the original booking (`200`, with header `Idempotent-Replayed: true`). Same key with a different body returns `IDEMPOTENCY_KEY_REUSED`. Same key while the first call is still running returns `IDEMPOTENT_REQUEST_IN_PROGRESS` with `Retry-After` |
| `POST /bookings/{id}/payments` | Naturally idempotent: an open payment is returned instead of creating another |
| `POST /bookings/{id}/cancel` | Repeating a cancel of an already cancelled booking returns `200` with the same booking |
| Webhooks | Deduplicated by provider event ID; a repeat returns success with `already_processed` |

### 1.10 Rate limits (BR-26)

| Scope | Default | Key |
|---|---|---|
| `/auth/*` | 10 per minute | IP |
| `POST /bookings` | 5 per 10 seconds | User |
| All other routes | 100 per minute | IP |

Exceeded limits return `429 RATE_LIMITED` with `Retry-After`. Values come from configuration.

### 1.11 CORS and caching

CORS origins come from configuration. No ETag or `Cache-Control` for client caching in the MVP.

---

## 2. Error code catalog

| Code | HTTP | When | Details | Feature |
|---|---|---|---|---|
| `MALFORMED_REQUEST` | 400 | Invalid JSON, wrong field types, unknown field, bad query syntax | | all |
| `VALIDATION_FAILED` | 422 | Field or cross-field rule failed | one item per field: `field`, `reason` | all |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Body is not JSON | | all |
| `PAYLOAD_TOO_LARGE` | 413 | Over 1 MB | | all |
| `UNAUTHENTICATED` | 401 | No, malformed, expired or wrongly signed token | | F-AUTH-04 |
| `INVALID_CREDENTIALS` | 401 | Wrong email or password (same for unknown email) | | F-AUTH-02 |
| `FORBIDDEN` | 403 | Role or ownership does not allow the action | | F-AUTH-04 |
| `NOT_FOUND` | 404 | Missing or not visible resource | | all |
| `RATE_LIMITED` | 429 | Limit exceeded | `retry_after_seconds` | F-PLT-05 |
| `REQUEST_TIMEOUT` | 504 | Request exceeded its time budget | | F-RPT-01 |
| `INTERNAL_ERROR` | 500 | Unexpected failure; log has details | | F-PLT-06 |
| `EMAIL_ALREADY_REGISTERED` | 409 | Email exists (any case) | | F-AUTH-01 |
| `ORGANIZER_REQUEST_PENDING` | 409 | User already has a pending request | | F-AUTH-05 |
| `ALREADY_ORGANIZER` | 409 | User is already an organizer | | F-AUTH-05 |
| `REQUEST_ALREADY_REVIEWED` | 409 | Request is not `pending` | | F-AUTH-06 |
| `EVENT_NOT_PUBLISHABLE` | 409 | Event has no categories | | F-EVT-03 |
| `EVENT_TAKEN_DOWN` | 409 | Action not allowed on a taken-down event | | F-EVT-03, F-EVT-08 |
| `EVENT_NOT_DRAFT` | 409 | Delete of an event that is not in `draft` | `status` | F-EVT-07 |
| `EVENT_HAS_BOOKINGS` | 409 | Delete of an event that ever had a booking | | F-EVT-07 |
| `CATEGORY_NAME_TAKEN` | 409 | Duplicate name within the event | | F-CAT-01 |
| `CATEGORY_HAS_BOOKINGS` | 409 | Delete of a category referenced by bookings | | F-CAT-03 |
| `LAST_CATEGORY_OF_PUBLISHED_EVENT` | 409 | Deleting the only category of a published event | | F-CAT-03 |
| `QUOTA_BELOW_COMMITTED` | 409 | New quota is below sold plus held | `committed`, `requested_quota` | F-CAT-02 |
| `EVENT_NOT_AVAILABLE` | 409 | Event is not published, has started or is taken down | | F-BOOK-01 |
| `SALES_NOT_OPEN` | 409 | Category sale window is closed or not started | `category_id`, window | F-BOOK-01 |
| `TICKETS_SOLD_OUT` | 409 | Not enough stock for a line item | `category_id`, `available` | F-BOOK-01, F-BOOK-04 |
| `TICKET_LIMIT_EXCEEDED` | 409 | Over 4 per event | `limit`, `already_active`, `remaining` | F-BOOK-02 |
| `STOCK_UNAVAILABLE` | 503 | Redis down or counters rebuilding | `Retry-After` | F-BOOK-09 |
| `IDEMPOTENCY_KEY_REUSED` | 409 | Same key, different body | | F-BOOK-08 |
| `IDEMPOTENT_REQUEST_IN_PROGRESS` | 409 | Same key still being processed | `Retry-After` | F-BOOK-08 |
| `BOOKING_NOT_CANCELLABLE` | 409 | Status is `payment_pending` or `confirmed` | `status` | F-BOOK-05 |
| `BOOKING_NOT_PAYABLE` | 409 | Booking is expired, cancelled, confirmed or past its deadline | `status` | F-PAY-01 |
| `PAYMENT_GATEWAY_UNAVAILABLE` | 503 | Gateway call failed or timed out; booking stays `held` | `Retry-After` | F-PAY-01 |
| `INVALID_SIGNATURE` | 401 | Webhook signature missing or wrong | | F-PAY-02 |
| `STALE_TIMESTAMP` | 401 | Webhook timestamp outside the 5-minute window | | F-PAY-02 |
| `UNKNOWN_PROVIDER` | 404 | Unknown provider in the webhook path | | F-PAY-02 |

---

## 3. Shared schemas

Only fields clients see. Types: `uuid`, `string`, `int`, `bool`, `ts` (RFC 3339 UTC), `null` where nullable.

### 3.1 User

| Field | Type | Notes |
|---|---|---|
| id | uuid | |
| name | string | |
| email | string | Lower-cased |
| role | string | `customer`, `organizer`, `admin` |
| organizer_request | object or null | `{ id, status, created_at }` of the user's latest request (D24) |
| created_at | ts | |

### 3.2 Event

**EventSummary** (lists): `id`, `title`, `venue`, `city`, `starts_at`, `ends_at`, `from_price` (int, lowest category price), `sold_out` (bool, may lag up to 60 s in lists).

**EventDetail** (detail, organizer views): all summary fields except `sold_out`, plus `description`, `organizer_id`, `status`, `published_at`, `takedown_reason` (only for owner and admin), `categories` (array of Category), `created_at`, `updated_at`.

### 3.3 Category

| Field | Type | Notes |
|---|---|---|
| id | uuid | |
| event_id | uuid | |
| name | string | |
| price | int | Minor units |
| currency | string | `IDR` |
| quota | int | |
| sale_starts_at, sale_ends_at | ts | |
| available | int | Live (public detail and availability endpoint only; see 5.3) |
| sold_out | bool | `available == 0` |
| on_sale | bool | Window open now and event published |

### 3.4 Booking

| Field | Type | Notes |
|---|---|---|
| id | uuid | |
| event_id | uuid | |
| event_title | string | |
| status | string | `held`, `payment_pending`, `confirmed`, `cancelled`, `expired` |
| items | array | `{ category_id, category_name, quantity, unit_price, subtotal }` |
| total_quantity | int | 1 to 4 |
| total_amount | int | Minor units |
| currency | string | |
| expires_at | ts | Payment deadline (the customer-visible deadline, not the internal sweep time) |
| seconds_remaining | int or null | Only while `held` or `payment_pending`; never negative |
| server_time | ts | Time of the response, for client countdowns |
| confirmed_at, cancelled_at, expired_at | ts or null | |
| payment | object or null | Latest payment `{ id, attempt, status, amount, gateway_ref }` (detail only) |
| created_at | ts | |

### 3.5 Payment

| Field | Type | Notes |
|---|---|---|
| id | uuid | |
| booking_id | uuid | |
| attempt | int | 1, 2, ... |
| status | string | `created`, `succeeded`, `failed`, `orphaned` |
| amount, currency | int, string | |
| gateway_ref | string or null | |
| payment_url | string or null | Simulated payment page, only while `created` |
| failure_reason, orphan_reason | string or null | |
| created_at, succeeded_at | ts, ts or null | |

### 3.6 OrganizerRequest

`id`, `user` (`{ id, name, email }`, admin view only), `organization_name`, `reason`, `status`, `review_reason`, `reviewed_at`, `created_at`.

---

### Route registration

The API composition root mounts platform cards 1–3, accounts 4–11, events 12–24, bookings 25–28, payments 29–31 and reports 32–34. Payments registers card 35 on the private service-token group only. Notifications run as workers. The simulator exposes §7 independently. Internal Go clients carry typed values and errors. Only the HTTP layer applies §1 envelopes, status codes and documentation schemas.

## 4. Endpoint index

Auth column: **none**, **any** (authenticated), or role names.

| # | Method | Path | Auth | Feature |
|---|---|---|---|---|
| 1 | GET | `/healthz` | none | F-PLT-01 |
| 2 | GET | `/readyz` | none | F-PLT-01 |
| 3 | GET | `/docs` | none (when enabled) | F-DOC-01, F-DOC-02 |
| 4 | POST | `/api/v1/auth/register` | none | F-AUTH-01 |
| 5 | POST | `/api/v1/auth/login` | none | F-AUTH-02 |
| 6 | GET | `/api/v1/users/me` | any | F-AUTH-03 |
| 7 | PATCH | `/api/v1/users/me` | any | F-AUTH-03 |
| 8 | POST | `/api/v1/users/me/organizer-requests` | customer | F-AUTH-05 |
| 9 | GET | `/api/v1/admin/organizer-requests` | admin | F-AUTH-06 |
| 10 | POST | `/api/v1/admin/organizer-requests/{request_id}/approve` | admin | F-AUTH-06 |
| 11 | POST | `/api/v1/admin/organizer-requests/{request_id}/reject` | admin | F-AUTH-06 |
| 12 | GET | `/api/v1/events` | none | F-EVT-04 |
| 13 | GET | `/api/v1/events/{event_id}` | none (drafts: owner, admin) | F-EVT-05 |
| 14 | GET | `/api/v1/events/{event_id}/availability` | none | F-CAT-04 |
| 15 | POST | `/api/v1/events` | organizer, admin | F-EVT-01 |
| 16 | PATCH | `/api/v1/events/{event_id}` | owner, admin | F-EVT-02 |
| 17 | POST | `/api/v1/events/{event_id}/publish` | owner, admin | F-EVT-03 |
| 18 | POST | `/api/v1/events/{event_id}/unpublish` | owner, admin | F-EVT-03 |
| 19 | DELETE | `/api/v1/events/{event_id}` | owner, admin | F-EVT-07 |
| 20 | GET | `/api/v1/organizer/events` | organizer, admin | F-EVT-06 |
| 21 | POST | `/api/v1/admin/events/{event_id}/takedown` | admin | F-EVT-08 |
| 22 | POST | `/api/v1/events/{event_id}/categories` | owner, admin | F-CAT-01 |
| 23 | PATCH | `/api/v1/events/{event_id}/categories/{category_id}` | owner, admin | F-CAT-02 |
| 24 | DELETE | `/api/v1/events/{event_id}/categories/{category_id}` | owner, admin | F-CAT-03 |
| 25 | POST | `/api/v1/bookings` | any | F-BOOK-01, 02, 03, 04, 08 |
| 26 | GET | `/api/v1/bookings` | any | F-BOOK-07 |
| 27 | GET | `/api/v1/bookings/{booking_id}` | owner | F-BOOK-07 |
| 28 | POST | `/api/v1/bookings/{booking_id}/cancel` | owner | F-BOOK-05 |
| 29 | POST | `/api/v1/bookings/{booking_id}/payments` | owner | F-PAY-01 |
| 30 | GET | `/api/v1/admin/payments` | admin | F-PAY-05 |
| 31 | GET | `/api/v1/admin/payment-events` | admin | F-PAY-03, F-PAY-05 |
| 32 | GET | `/api/v1/organizer/events/{event_id}/sales-report` | owner, admin | F-RPT-01 |
| 33 | GET | `/api/v1/admin/reports/revenue` | admin | F-RPT-02 |
| 34 | GET | `/api/v1/exports/bookings` | owner (own events), admin | F-RPT-03 |
| 35 | POST | `/internal/v1/payment-events` | service token | F-PAY-02, F-PAY-03, F-PAY-04, F-PAY-05 |

Total: 35 routes on the main service (31 public API, 1 internal, 2 operational, 1 docs), plus the mini-service routes in section 7.

---

## 5. Endpoint specifications

Every endpoint can also return `401 UNAUTHENTICATED` (protected routes), `429 RATE_LIMITED`, `500 INTERNAL_ERROR` and `504 REQUEST_TIMEOUT`. Those are not repeated in each card. Path IDs that are not valid UUIDs return `404 NOT_FOUND`.

### 5.1 Operational

#### GET /healthz
Liveness. `200 { "status": "ok" }` without touching dependencies.

#### GET /readyz
Readiness (F-PLT-01 AC-2, AC-3).
- `200` when PostgreSQL and Redis respond in time and the stock-ready marker is present.
- `503` otherwise, and always during shutdown.

```json
{ "status": "ready", "checks": { "postgres": "ok", "redis": "ok", "stock_counters": "ready" } }
```

#### GET /docs
Scalar reference. Production defaults to disabled. Explicit enablement controls both the UI and its schema. Returns `404` when docs are disabled (F-DOC-02).

### 5.2 Auth and users

#### POST /api/v1/auth/register
**Feature** F-AUTH-01 · **Auth** none · **Limit** auth

Request:
```json
{ "name": "Rani Putri", "email": "rani@example.com", "password": "s3cret-pass" }
```
Rules: name 2 to 100, email valid and at most 254, password 8 to 72 bytes.
Success `201` with `Location` of `/users/me`: `data` is a **User** (no password data).
Errors: `VALIDATION_FAILED`, `EMAIL_ALREADY_REGISTERED`, `MALFORMED_REQUEST`.

#### POST /api/v1/auth/login
**Feature** F-AUTH-02 · **Auth** none · **Limit** auth

Request: `{ "email": "...", "password": "..." }`
Success `200`:
```json
{
  "data": {
    "access_token": "eyJhbGciOi...",
    "token_type": "Bearer",
    "expires_in": 900,
    "user": { "id": "...", "name": "Rani Putri", "email": "rani@example.com", "role": "customer" }
  }
}
```
Errors: `INVALID_CREDENTIALS` (identical for wrong password and unknown email), `VALIDATION_FAILED`, `RATE_LIMITED`.

#### GET /api/v1/users/me
**Feature** F-AUTH-03 · **Auth** any. Returns a **User**, including `organizer_request` when one exists (D24).

#### PATCH /api/v1/users/me
**Feature** F-AUTH-03 · **Auth** any. Body: `{ "name": "..." }`. Only `name` is accepted; `email` and `role` are rejected as unknown fields (`MALFORMED_REQUEST`). Success `200` with the updated **User**. Errors: `VALIDATION_FAILED`.

#### POST /api/v1/users/me/organizer-requests
**Feature** F-AUTH-05 · **Auth** customer

Request: `{ "organization_name": "Budi Live Events", "reason": "We run local concerts in Medan." }`
Success `201`: an **OrganizerRequest** with status `pending`.
Errors: `VALIDATION_FAILED`, `ORGANIZER_REQUEST_PENDING`, `ALREADY_ORGANIZER`.

#### GET /api/v1/admin/organizer-requests
**Feature** F-AUTH-06 · **Auth** admin. Query: `status` (default `pending`), `page`, `page_size`. Newest first. Success `200` paginated list of **OrganizerRequest** (admin view with `user`).

#### POST /api/v1/admin/organizer-requests/{request_id}/approve
**Feature** F-AUTH-06 · **Auth** admin. No body. Sets the request to `approved` and the user's role to `organizer`. Success `200` with the **OrganizerRequest**. Errors: `NOT_FOUND`, `REQUEST_ALREADY_REVIEWED`.

#### POST /api/v1/admin/organizer-requests/{request_id}/reject
**Feature** F-AUTH-06 · **Auth** admin. Body: `{ "reason": "..." }` (required, up to 500 characters). Success `200`. Errors: `VALIDATION_FAILED`, `NOT_FOUND`, `REQUEST_ALREADY_REVIEWED`.

### 5.3 Events

#### GET /api/v1/events
**Feature** F-EVT-04 · **Auth** none · cached (60 s safety TTL)

| Query | Type | Default | Notes |
|---|---|---|---|
| `q` | string | | Matches title, partial and case-insensitive; max 100 characters |
| `city` | string | | Exact, case-insensitive |
| `from`, `to` | date | | Events starting within the range (UTC days) |
| `sort` | string | `starts_at` | `starts_at`, `-starts_at`, `-created_at`; anything else is `VALIDATION_FAILED` |
| `page`, `page_size` | int | 1, 20 | |

Returns only published, not-yet-ended events. Success `200`: paginated **EventSummary** list.

#### GET /api/v1/events/{event_id}
**Feature** F-EVT-05 · **Auth** none; drafts and unpublished events are visible to the owner and admin only (otherwise `NOT_FOUND`).

Static event data comes from cache; each category's `available` is read live and merged (ARCHITECTURE section 9).

```json
{
  "data": {
    "id": "0193b5c2-1111-7000-8000-000000000001",
    "title": "Medan Rock Night",
    "description": "One night, five bands.",
    "venue": "Gelora Stadium",
    "city": "Medan",
    "starts_at": "2027-03-20T12:00:00Z",
    "ends_at": "2027-03-20T16:00:00Z",
    "from_price": 350000,
    "status": "published",
    "organizer_id": "0193b5c2-2222-7000-8000-000000000002",
    "published_at": "2026-12-20T03:00:00Z",
    "categories": [
      {
        "id": "0193b5c2-3333-7000-8000-000000000003",
        "event_id": "0193b5c2-1111-7000-8000-000000000001",
        "name": "Regular",
        "price": 350000,
        "currency": "IDR",
        "quota": 500,
        "sale_starts_at": "2027-01-10T05:00:00Z",
        "sale_ends_at": "2027-03-20T10:00:00Z",
        "available": 312,
        "sold_out": false,
        "on_sale": true
      }
    ],
    "created_at": "2026-12-19T09:00:00Z",
    "updated_at": "2026-12-20T03:00:00Z"
  }
}
```
Errors: `NOT_FOUND`.

#### GET /api/v1/events/{event_id}/availability
**Feature** F-CAT-04 · **Auth** none · **never cached**. A small endpoint for polling during a sale.
```json
{
  "data": {
    "event_id": "0193b5c2-1111-7000-8000-000000000001",
    "server_time": "2027-01-10T05:00:03Z",
    "categories": [ { "category_id": "...", "available": 312, "sold_out": false } ]
  }
}
```
Falls back to a database-derived value if Redis is down (slower, still correct). Errors: `NOT_FOUND`.

#### POST /api/v1/events
**Feature** F-EVT-01 · **Auth** organizer, admin

Request:
```json
{
  "title": "Medan Rock Night",
  "description": "One night, five bands.",
  "venue": "Gelora Stadium",
  "city": "Medan",
  "starts_at": "2027-03-20T12:00:00Z",
  "ends_at": "2027-03-20T16:00:00Z"
}
```
Rules: title 3 to 120, description up to 5000, `starts_at` in the future, `ends_at` after `starts_at`.
Success `201` (status `draft`, owned by the caller) with `Location`: **EventDetail**.
Errors: `VALIDATION_FAILED`, `FORBIDDEN` (customer).

#### PATCH /api/v1/events/{event_id}
**Feature** F-EVT-02 · **Auth** owner, admin. Partial update of the same fields. A new `starts_at` must not be earlier than any category's `sale_ends_at` and must be in the future.
Success `200`: **EventDetail**. Errors: `VALIDATION_FAILED`, `FORBIDDEN`, `NOT_FOUND`, `EVENT_TAKEN_DOWN`.

#### POST /api/v1/events/{event_id}/publish
**Feature** F-EVT-03 · **Auth** owner, admin. No body. Success `200`: **EventDetail** with status `published`. Errors: `EVENT_NOT_PUBLISHABLE`, `EVENT_TAKEN_DOWN`, `FORBIDDEN`, `NOT_FOUND`. Publishing an already published event returns `200` unchanged.

#### POST /api/v1/events/{event_id}/unpublish
**Feature** F-EVT-03 · **Auth** owner, admin. No body. Status returns to `draft`; existing bookings are untouched (BR-15). Errors: `FORBIDDEN`, `NOT_FOUND`, `EVENT_TAKEN_DOWN`.

#### DELETE /api/v1/events/{event_id}
**Feature** F-EVT-07 · **Auth** owner, admin. Soft-deletes a draft. Success `204`. Errors: `EVENT_NOT_DRAFT` (a published event must be unpublished first), `EVENT_HAS_BOOKINGS`, `FORBIDDEN`, `NOT_FOUND`.

#### GET /api/v1/organizer/events
**Feature** F-EVT-06 · **Auth** organizer, admin. Query: `status` (optional filter), `page`, `page_size`. Organizers see their own events in any status except soft-deleted; admins see all. Success `200`: paginated **EventDetail** list without `categories` (use detail for those).

#### POST /api/v1/admin/events/{event_id}/takedown
**Feature** F-EVT-08 · **Auth** admin. Body: `{ "reason": "..." }` (required). Status becomes `taken_down`; new reservations stop; bookings stay valid; no refund (D5). Success `200`: **EventDetail**. Errors: `VALIDATION_FAILED`, `NOT_FOUND`.

### 5.4 Ticket categories

#### POST /api/v1/events/{event_id}/categories
**Feature** F-CAT-01 · **Auth** owner, admin

Request:
```json
{
  "name": "Regular",
  "price": 350000,
  "quota": 500,
  "sale_starts_at": "2027-01-10T05:00:00Z",
  "sale_ends_at": "2027-03-20T10:00:00Z"
}
```
Rules: name 1 to 80; price greater than 0; quota 1 to 100000; `sale_starts_at` before `sale_ends_at`; `sale_ends_at` not later than the event start (BR-24), otherwise `VALIDATION_FAILED` on that field.
Success `201` with `Location`: **Category**. Errors: `VALIDATION_FAILED`, `CATEGORY_NAME_TAKEN`, `FORBIDDEN`, `NOT_FOUND`, `EVENT_TAKEN_DOWN`.

#### PATCH /api/v1/events/{event_id}/categories/{category_id}
**Feature** F-CAT-02 · **Auth** owner, admin. Partial update. Quota reduction is allowed only if the new quota is at least sold plus held (BR-07). Price changes apply to future reservations only (BR-08).
Success `200`: **Category**. Errors: `VALIDATION_FAILED`, `QUOTA_BELOW_COMMITTED`, `CATEGORY_NAME_TAKEN`, `FORBIDDEN`, `NOT_FOUND`.

```json
{ "error": { "code": "QUOTA_BELOW_COMMITTED", "message": "Quota cannot be lower than tickets already sold or held.",
  "details": [ { "committed": 340, "requested_quota": 300 } ], "request_id": "..." } }
```

#### DELETE /api/v1/events/{event_id}/categories/{category_id}
**Feature** F-CAT-03 · **Auth** owner, admin. Success `204`. Errors: `CATEGORY_HAS_BOOKINGS`, `LAST_CATEGORY_OF_PUBLISHED_EVENT`, `FORBIDDEN`, `NOT_FOUND`.

### 5.5 Bookings

#### POST /api/v1/bookings
**Features** F-BOOK-01, 02, 03, 04, 08 · **Auth** any · **Limit** 5 per 10 s per user

Headers: `Idempotency-Key` (optional).

Request:
```json
{
  "event_id": "0193b5c2-1111-7000-8000-000000000001",
  "items": [
    { "category_id": "0193b5c2-3333-7000-8000-000000000003", "quantity": 2 },
    { "category_id": "0193b5c2-4444-7000-8000-000000000004", "quantity": 1 }
  ]
}
```
Rules: 1 or more items; each quantity 1 to 4; total across items 1 to 4; no duplicate categories; every category must belong to `event_id`.

Success `201` with `Location` (`200` with `Idempotent-Replayed: true` on replay):
```json
{
  "data": {
    "id": "0193b5c9-aaaa-7000-8000-00000000000a",
    "event_id": "0193b5c2-1111-7000-8000-000000000001",
    "event_title": "Medan Rock Night",
    "status": "held",
    "items": [
      { "category_id": "...0003", "category_name": "Regular", "quantity": 2, "unit_price": 350000, "subtotal": 700000 },
      { "category_id": "...0004", "category_name": "VIP", "quantity": 1, "unit_price": 900000, "subtotal": 900000 }
    ],
    "total_quantity": 3,
    "total_amount": 1600000,
    "currency": "IDR",
    "expires_at": "2027-01-10T05:10:01Z",
    "seconds_remaining": 600,
    "server_time": "2027-01-10T05:00:01Z",
    "confirmed_at": null,
    "cancelled_at": null,
    "expired_at": null,
    "payment": null,
    "created_at": "2027-01-10T05:00:01Z"
  }
}
```

Errors:

| Code | HTTP | Notes |
|---|---|---|
| `VALIDATION_FAILED` | 422 | Quantity out of range, duplicate or foreign category, empty items |
| `NOT_FOUND` | 404 | Unknown event |
| `EVENT_NOT_AVAILABLE` | 409 | Not published, started or taken down |
| `SALES_NOT_OPEN` | 409 | Window closed or not yet open for a category |
| `TICKETS_SOLD_OUT` | 409 | Nothing is held (all or nothing, BR-12); `details` names the category and `available` |
| `TICKET_LIMIT_EXCEEDED` | 409 | `details`: `limit`, `already_active`, `remaining` |
| `STOCK_UNAVAILABLE` | 503 | With `Retry-After` |
| `IDEMPOTENCY_KEY_REUSED`, `IDEMPOTENT_REQUEST_IN_PROGRESS` | 409 | See 1.9 |
| `RATE_LIMITED` | 429 | |

#### GET /api/v1/bookings
**Feature** F-BOOK-07 · **Auth** any. Own bookings only (BR-22), newest first. Query: `status` (optional), `page`, `page_size`. Success `200`: paginated **Booking** list without `payment`.

#### GET /api/v1/bookings/{booking_id}
**Feature** F-BOOK-07 · **Auth** owner. Another user's booking returns `NOT_FOUND` (D22). Success `200`: **Booking** including `payment`.

#### POST /api/v1/bookings/{booking_id}/cancel
**Feature** F-BOOK-05 · **Auth** owner. No body. Only `held` bookings can be cancelled; stock returns immediately. Success `200`: **Booking** with status `cancelled`. Repeating returns the same result. Errors: `BOOKING_NOT_CANCELLABLE`, `NOT_FOUND`.

### 5.6 Payments

#### POST /api/v1/bookings/{booking_id}/payments
**Feature** F-PAY-01 · **Auth** owner. No body.

Order of operations (ARCHITECTURE 7.2, DATA_MODEL D18): validate booking, create payment at the gateway with idempotency key `{booking_id}:{attempt}`, then in one transaction move the booking to `payment_pending` and store the payment.

Success: `201` for a new payment, `200` when the existing open payment is returned.
```json
{
  "data": {
    "id": "0193b5d4-bbbb-7000-8000-00000000000b",
    "booking_id": "0193b5c9-aaaa-7000-8000-00000000000a",
    "attempt": 1,
    "status": "created",
    "amount": 1600000,
    "currency": "IDR",
    "gateway_ref": "gw_8f3a2c",
    "payment_url": "http://localhost:9090/pay/gw_8f3a2c",
    "failure_reason": null,
    "orphan_reason": null,
    "created_at": "2027-01-10T05:02:00Z",
    "succeeded_at": null
  }
}
```
Errors: `BOOKING_NOT_PAYABLE`, `PAYMENT_GATEWAY_UNAVAILABLE` (booking remains `held`, retry before the deadline), `NOT_FOUND`.

After a failed payment the booking returns to `held` and a new call creates attempt 2. The booking becomes `confirmed` only through the webhook path (section 6); clients poll `GET /bookings/{id}`.

#### GET /api/v1/admin/payments
**Feature** F-PAY-05 · **Auth** admin. Query: `status` (default `orphaned`), `page`, `page_size`. Newest first. Success `200`: paginated **Payment** list including `orphan_reason`, `booking_id` and the admin-only `customer_id` (UUID from bookings.user_id).

#### GET /api/v1/admin/payment-events
**Features** F-PAY-03 AC-3, F-PAY-05 · **Auth** admin. Query: `outcome` (default: both `rejected_amount_mismatch` and `invalid_state`), `page`, `page_size`. Each item: `id`, `provider`, `provider_event_id`, `event_type`, `payment_id`, `amount`, `outcome`, `received_at`. The raw payload is not returned here.

### 5.7 Reports and exports

All day boundaries are **UTC** (D27). `from` and `to` are dates, inclusive; the maximum range is 366 days; default range is the last 30 days. Queries are cancelled after 10 seconds with `REQUEST_TIMEOUT`.

#### GET /api/v1/organizer/events/{event_id}/sales-report
**Feature** F-RPT-01 · **Auth** owner, admin. Aggregates only, no customer data (BR-22).
```json
{
  "data": {
    "event_id": "...",
    "currency": "IDR",
    "from": "2027-01-10",
    "to": "2027-01-31",
    "categories": [
      { "category_id": "...", "name": "Regular", "price": 350000, "quota": 500,
        "sold": 340, "held": 12, "available": 148, "gross_revenue": 119000000 }
    ],
    "daily": [ { "date": "2027-01-10", "tickets_sold": 210, "revenue": 73500000 } ],
    "totals": { "tickets_sold": 340, "revenue": 119000000 }
  }
}
```
Errors: `VALIDATION_FAILED` (bad range), `FORBIDDEN` or `NOT_FOUND` per 1.8, `REQUEST_TIMEOUT`.

#### GET /api/v1/admin/reports/revenue
**Feature** F-RPT-02 · **Auth** admin.
```json
{
  "data": {
    "from": "2027-01-01", "to": "2027-01-31", "currency": "IDR",
    "daily": [ { "date": "2027-01-10", "revenue": 98000000, "tickets_sold": 280, "bookings_confirmed": 120 } ],
    "top_events": [ { "event_id": "...", "title": "Medan Rock Night", "revenue": 119000000, "tickets_sold": 340 } ],
    "bookings_by_status": { "held": 12, "payment_pending": 3, "confirmed": 410, "cancelled": 22, "expired": 95 }
  }
}
```
The aggregates are computed in parallel; if any fails the whole call fails (F-RPT-02 AC-3).

#### GET /api/v1/exports/bookings
**Feature** F-RPT-03 · **Auth** admin (all events) or organizer (own events only)

| Query | Type | Notes |
|---|---|---|
| `format` | string | `csv` (default) or `json` |
| `event_id` | uuid | Optional filter; organizers must own it |
| `from`, `to` | date | Optional range on `created_at` |

Streamed response, flat memory use, query cancelled if the client disconnects.
- `csv`: `text/csv`, header row, columns `booking_id, event_id, event_title, category_name, quantity, unit_price, total_amount, status, created_at, confirmed_at`.
- `json`: `application/json`, a streamed JSON array of objects with the same fields.
- Exports contain **no personal data** (no names, no emails) for any role (D26).

Errors: `VALIDATION_FAILED`, `FORBIDDEN` for an organizer asking for another organizer's event.

---

## 6. Internal API

### POST /internal/v1/payment-events
**Features** F-PAY-02, 03, 04, 05 · **Auth** `X-Service-Token` · not listed in public docs · reachable only on the private network

Called by the webhook receiver after it verified the signature.

Request:
```json
{
  "provider": "simgateway",
  "provider_event_id": "evt_01JH8Z2K3M",
  "type": "payment.succeeded",
  "gateway_ref": "gw_8f3a2c",
  "amount": 1600000,
  "currency": "IDR",
  "occurred_at": "2027-01-10T05:03:10Z",
  "raw_payload": "{\"event_id\":\"evt_01JH8Z2K3M\",\"type\":\"payment.succeeded\",\"gateway_ref\":\"gw_8f3a2c\",\"amount\":1600000,\"currency\":\"IDR\",\"occurred_at\":\"2027-01-10T05:03:10Z\"}"
}
```
`type` is `payment.succeeded` or `payment.failed`. `raw_payload` is a JSON string containing the exact verified UTF-8 body, including whitespace. Escape it once for transport. Store the decoded string bytes in payment_events.payload without reserializing the event. Map event_id to provider_event_id.

Success `200` always when the event was handled, including flagged cases:
```json
{ "data": { "outcome": "confirmed" } }
```
`outcome` is one of `confirmed`, `failure_recorded`, `orphaned`, `rejected_amount_mismatch`, `ignored_duplicate_state`, `invalid_state`, or `already_processed` (event ID seen before). The outcome matrix is in ARCHITECTURE 7.3.

Errors: `UNAUTHENTICATED` (bad service token), `VALIDATION_FAILED`, `INTERNAL_ERROR` (the receiver should treat non-2xx as "retry later").

---

## 7. Payment mini-service API (`:9090`)

A separate `net/http` + httprouter binary (ADR-01). Same error envelope. Listed here because testers and the main API call it.

### 7.1 Routes

| Method | Path | Caller | Purpose | Feature |
|---|---|---|---|---|
| POST | `/gateway/payments` | Main API | Create a payment | F-PAY-01, F-PAY-06 |
| POST | `/simulate/payments/:gateway_ref/:outcome` | Tester | Trigger a webhook | F-PAY-06 |
| POST | `/webhooks/:provider` | Gateway simulator | Receive, verify and forward | F-PAY-02 |
| GET | `/healthz` | Orchestrator | Liveness | F-PLT-01 |

### 7.2 Gateway and simulator

**POST /gateway/payments** (header `Idempotency-Key` required)
Request: `{ "reference": "<booking_id>:<attempt>", "amount": 1600000, "currency": "IDR", "callback_url": "http://payment-sim:9090/webhooks/simgateway" }`
Response `201` (or `200` for a repeated key): `{ "gateway_ref": "gw_8f3a2c", "status": "pending", "payment_url": "http://localhost:9090/pay/gw_8f3a2c" }`

**POST /simulate/payments/:gateway_ref/:outcome**
`outcome` is `succeed` or `fail`. Query options:

| Query | Meaning |
|---|---|
| `delay_seconds` | Send the webhook after N seconds (0 to 600) |
| `duplicate` | `true` sends the same event twice (tests idempotency) |
| `bad_signature` | `true` sends a wrongly signed event (tests rejection) |

Response `202`: `{ "data": { "scheduled": true, "event_id": "evt_01JH8Z2K3M" } }`. Disabled in production configuration (`404`), per F-PAY-06 AC-3.

### 7.3 Webhook receiver and signature

**POST /webhooks/:provider**

Request headers: `X-Webhook-Timestamp` (Unix seconds) and `X-Webhook-Signature` (`sha256=` followed by lowercase hex).

Signature = HMAC-SHA256, using the shared webhook secret, over the string `timestamp + "." + raw request body`. The receiver:

1. Rejects unknown providers: `404 UNKNOWN_PROVIDER`.
2. Rejects a timestamp more than 5 minutes from now: `401 STALE_TIMESTAMP` (replay protection).
3. Recomputes the signature over the **raw bytes** of the body (before any JSON parsing) and compares in constant time: `401 INVALID_SIGNATURE` on mismatch.
4. Forwards the event to the internal route (section 6) with the service token.
5. Returns `200 { "data": { "received": true } }` only if the forward returned success; otherwise a `5xx`.

Event body sent by the simulator:
```json
{
  "event_id": "evt_01JH8Z2K3M",
  "type": "payment.succeeded",
  "gateway_ref": "gw_8f3a2c",
  "amount": 1600000,
  "currency": "IDR",
  "occurred_at": "2027-01-10T05:03:10Z"
}
```
On a non-2xx response the simulator retries up to 3 times with growing delays, mimicking real gateways.

---

## 8. Documentation (Scalar) requirements

| Item | Requirement |
|---|---|
| Generation | swaggo annotations on every public handler; `swag init` output committed (F-DOC-03) |
| Tags | `Auth`, `Users`, `Events`, `Categories`, `Bookings`, `Payments`, `Reports`, `Admin`, `System` |
| Security | One `BearerAuth` scheme; public routes carry no security requirement |
| Per endpoint | Summary, description, request body or parameters with examples, every success status, **every error code from section 2 that the card lists**, tag, security |
| Examples | The JSON examples in this document are the source for annotation examples |
| Envelope types | Use the generic envelope types; if swaggo cannot render them readably, use concrete wrapper types for docs only (risk R5) |
| Excluded | `/internal/*` and the mini-service routes are not annotated in the public spec; they are documented here |
| Gating | Docs route enabled only when configured (F-DOC-02) |

---

## 9. End-to-end walkthrough (acceptance for "full flow from the docs page")

A tester using only Scalar and the simulator should be able to do all of this:

| Step | Call | Expected |
|---|---|---|
| 1 | `POST /auth/register` (customer A) | 201 |
| 2 | `POST /auth/login` (admin from seed) | token |
| 3 | Customer A: `POST /users/me/organizer-requests` | 201 pending |
| 4 | Admin: `POST /admin/organizer-requests/{id}/approve` | 200 |
| 5 | Customer A logs in again | token with role `organizer` |
| 6 | `POST /events` | 201 draft |
| 7 | `POST /events/{id}/categories` (twice) | 201 |
| 8 | `POST /events/{id}/publish` | 200 published |
| 9 | `GET /events` and `GET /events/{id}` | event visible with live availability |
| 10 | Register and log in as customer B; `POST /bookings` (3 tickets) | 201 `held`, `expires_at` in 10 minutes |
| 11 | `POST /bookings` again with 2 more tickets | 409 `TICKET_LIMIT_EXCEEDED` |
| 12 | `POST /bookings/{id}/payments` | 201 with `gateway_ref` |
| 13 | `POST :9090/simulate/payments/{gateway_ref}/succeed` | 202 |
| 14 | `GET /bookings/{id}` | `confirmed` |
| 15 | Organizer: `GET /organizer/events/{id}/sales-report` | sold = 3 |

---

## 10. Decisions introduced in this document

D1 to D21 remain locked. These were needed to finish the contract. Change them now if you disagree.

| ID | Decision | Default chosen | Why |
|---|---|---|---|
| D22 | 404 versus 403 | `404` when the caller cannot see the resource, `403` when visible but not allowed | No probing for private data |
| D23 | 409 versus 422 | `409` for any rejection due to current server state (including sold out and limit reached); `422` only for the request's own values | A clear test for every error |
| D24 | `GET /users/me` includes the latest `organizer_request` | Added field | The user needs feedback on their request; small addition to F-AUTH-03 AC-1 |
| D25 | Envelopes | `{ data, meta }` for success, `{ error }` for failures, snake_case | One predictable shape |
| D26 | Exports never contain personal data | No names or emails for any role | Matches F-RPT-03 AC-4 for organizers and keeps admin exports safe by default |
| D27 | Report day boundaries | UTC dates only | Simple and testable. A local-timezone option (Medan is UTC+7) is future work |
| D28 | Extra endpoint `GET /events/{id}/availability` | Lightweight live polling route | Gives F-CAT-04 a dedicated, never-cached read |

D24 and D28 are covered by F-AUTH-03 AC-1 and F-CAT-04 AC-4.

---

## 11. Traceability

### 11.1 Features to endpoints

| Feature | Endpoint # | Feature | Endpoint # |
|---|---|---|---|
| F-AUTH-01 | 4 | F-BOOK-01 to 04, 08 | 25 |
| F-AUTH-02 | 5 | F-BOOK-05 | 28 |
| F-AUTH-03 | 6, 7 | F-BOOK-06, 09 | background (no endpoint) |
| F-AUTH-04 | all protected routes | F-BOOK-07 | 26, 27 |
| F-AUTH-05 | 8 | F-PAY-01 | 29 and section 7.2 |
| F-AUTH-06 | 9, 10, 11 | F-PAY-02 | section 7.3, 35 |
| F-AUTH-07 | startup (no endpoint) | F-PAY-03, 04 | 35 for both, 31 for F-PAY-03 |
| F-EVT-01 | 15 | F-PAY-05 | 30, 31, 35 |
| F-EVT-02 | 16 | F-PAY-06 | section 7.2 |
| F-EVT-03 | 17, 18 | F-NOTIF-01 to 03 | background (no endpoint) |
| F-EVT-04 | 12 | F-RPT-01 | 32 |
| F-EVT-05 | 13 | F-RPT-02 | 33 |
| F-EVT-06 | 20 | F-RPT-03 | 34 |
| F-EVT-07 | 19 | F-PLT-01 | 1, 2 and section 7.1 |
| F-EVT-08 | 21 | F-PLT-02 to 08 | cross-cutting (sections 1 and 2) |
| F-CAT-01 | 22 | F-DOC-01 to 03 | 3 and section 8 |
| F-CAT-02 | 23 | | |
| F-CAT-03 | 24 | | |
| F-CAT-04 | 14, 13 | | |

Every feature maps to an endpoint, a background component, or a cross-cutting convention.

### 11.2 Repo topics to this document

| Repo folder | Where |
|---|---|
| `10-rest-api` | Conventions, status policy, pagination, versioning (section 1) |
| `9-json` | Money, timestamps, strict parsing, streamed exports, raw payload (sections 1.2, 5.7, 6) |
| `13-go-validation` | Field rules in every request card; `VALIDATION_FAILED` details |
| `12-generics` | `{ data, meta }` envelope and pagination types (1.3, 1.4, section 8) |
| `15-go-fiber` | Route groups, auth, rate limit, error middleware (sections 1.5 to 1.10) |
| `7-web`, `8-httprouter` | Mini-service routes and webhook receiver (section 7) |
| `4-context` | Timeouts and cancellation semantics (`REQUEST_TIMEOUT`, export cancel) |
| `17-redis` | Idempotency and rate limit behavior (1.9, 1.10) |

---

## 12. Downstream coverage

| Document | Responsibility |
|---|---|
| `TESTING.md` | One handler test per endpoint card (success plus each listed error); contract tests that the generated docs match this document; webhook signature tests (valid, bad, stale, replay, duplicate); the walkthrough in section 9 as an end-to-end test; load tests S1, S2 through `POST /bookings` |
| `TASKS.md` | One issue per endpoint group; annotation task for each handler; documentation drift check in CI |

[Feature traceability across the seven specs](TASKS.md#feature-traceability)
