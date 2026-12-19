# TixGo: Architecture

| | |
|---|---|
| **Project** | TixGo, a flash-sale event ticketing REST API |
| **Status** | Draft v0.1 (PRD D1 to D10 and FEATURES D11 to D13 locked) |
| **Date** | 2026-12-19 |
| **Inputs** | `PRD.md`, `FEATURES.md` |
| **Feeds** | `DATA_MODEL.md`, `API_SPEC.md`, `TESTING.md`, `TASKS.md` |

This document explains **how** the system is built and why. It contains no application code. Diagrams use Mermaid, which GitHub renders.

---

## 1. Architectural drivers

The design is shaped by a small number of hard requirements. Everything else is secondary.

| Driver | Source | Consequence |
|---|---|---|
| Never oversell under concurrency | G1, NFR-01, BR-01 | One atomic gate for stock; no check-then-decrement across two calls |
| Unpaid holds must release automatically | G2, NFR-04, BR-05 | A durable sweeper driven by the source of truth, not by volatile signals |
| Exactly-once confirmation | BR-06, BR-19, US-S-02 | Database-enforced idempotency and conditional state transitions |
| Fast reads during a burst | G3, NFR-03 | Cache-aside for static data, live merge for availability |
| Survive restarts and duplicates | NFR-05, NFR-06, R1, R2 | Postgres is the source of truth; Redis is rebuildable |
| Runs on a laptop, multi-instance safe | NFR-12, A4 | No correctness-critical in-memory state |
| Learn the repo topics in one system | G7 | Each topic has a natural home (section 14) |

---

## 2. System context

```mermaid
flowchart LR
    Client["Client (browser, mobile, Scalar UI)"]
    subgraph TixGo
        API["API service (Fiber)"]
        subgraph "Background workers (inside API process)"
            SW["Expiry sweeper"]
            NW["Notification workers"]
            RC["Reconciler"]
        end
        SIM["Payment mini-service (net/http + httprouter)<br/>gateway simulator + webhook receiver"]
    end
    PG[("PostgreSQL<br/>source of truth")]
    RD[("Redis<br/>stock, limits, cache, idempotency, rate limit")]

    Client -->|HTTPS JSON| API
    API --> PG
    API --> RD
    API -->|create payment| SIM
    SIM -->|signed webhook, then forwarded call| API
    SW --> PG
    SW --> RD
    NW --> PG
    RC --> PG
    RC --> RD
```

### Deployable units

| Unit | Binary | Purpose |
|---|---|---|
| API | `cmd/api` | All public and internal HTTP routes, plus background workers |
| Payment mini-service | `cmd/payment-sim` | Mock gateway, signed webhook sender, webhook receiver and forwarder |
| Migrate and seed | `cmd/migrate` | Applies embedded migrations and seeds development data |
| PostgreSQL, Redis | containers | Data stores |

The workers run inside the API process (ADR-01) but are written as independent components with their own lifecycle, so they could be moved to a separate binary later without a rewrite.

---

## 3. Layering and dependency rules

One Go module and one API process contain six business modules. A business module owns its rules, persistence and workers. The simulator stands in for an external provider. The migration command is a deployment tool. Neither is a business module.

### 3.1 Ownership and public contracts

| Module | Features and API cards | Public client operations used by peers | Owned tables |
|---|---|---|---|
| `accounts` | AUTH 4–11 | VerifyToken, GetByIDs, SeedAdmin | users, organizer_requests |
| `events` | EVT and CAT 12–24 | GetByIDs, SaleTerms, CheckOwner, ListOwnedIDs, Quotas | events, ticket_categories |
| `bookings` | BOOK 25–28, expiry and reconciliation | Availability, AdjustStock, HasBookings, LockForPayment, SetPending, ApplyOutcome, GetByIDs, Sales, ExportPage | bookings, booking_items |
| `payments` | PAY 29–31 and 35 | LatestByBookingIDs, PaymentTotals | payments, payment_events |
| `notifications` | NOTIF, worker only | ScheduleReminder, CancelReminder, QueueConfirmation | notification_jobs |
| `reports` | RPT 32–34 | SalesSummary, Revenue, Export | None |

Cards 1–3, request middleware, docs and process lifecycle belong to the platform. The simulator owns API §7. Register cards 4–34 under `/api/v1` and mount card 35 separately under `/internal/v1` with its service-token guard. No HTTP route is needed for the notification worker.

### 3.2 Go boundaries

- Only the composition roots import module roots. Each root constructs its private implementation, registers named route groups through `Register` and returns its public client. The root wires private worker callbacks into the platform lifecycle during construction. Business callers import only the provider's `client` package. Never call another module over loopback HTTP.
- Keep client interfaces and plain Go input and result types in the public client package. It imports neither its parent nor private code. Implement the client wrapper in the module root, delegating to the private service. Consumers can depend on a narrow subset of the contract. Never expose GORM models, repositories, Fiber contexts or SQL handles in client signatures.
- A named controller binds and validates path, query and body values, applies identity and role guards, sets safe span attributes and maps the result to the explicit API status and schema. Keep D25 envelopes and documented exceptions. Central middleware maps domain errors. Models define typed DTOs, status schemas and pure query normalization.
- Private services implement use cases against injected repository interfaces, clients and a clock. Wrap each public service method in an OpenTelemetry span named `<module>.service.<Method>`. Propagate the request or job context into clients and I/O. Keep request IDs in JSON logs and omit credentials and raw payloads from telemetry.
- Private repositories implement cohesive operations on owned data. Keep SQL, GORM mappings and soft-delete filters here. Joins within an owner and set-based reads are encouraged. Do not call another module from a repository.
- Clients return safe zero values on failure (nil item, empty list or false) **with a typed error**. Optional display fields may omit missing data. Required reads, authorization, inventory decisions, financial writes and reports must propagate failure. An unavailable lookup cannot authorize deletion or imply zero sales. Preserve cancellation and deadlines.

### 3.3 Composition without cycles

Build owner-local readers and command handlers first, then inject their client wrappers into workflow services. For example, build the events sale reader without a stock dependency. Build the bookings stock reader without an events dependency. Inject those clients into reservation and event presentation respectively. Apply the same split to payment summaries versus booking transitions, and notification queue writes versus worker reads. Use staged root wiring at startup, validate dependencies before listening and never use a global service locator. A client operation cannot call back into the same active workflow.

```mermaid
flowchart LR
    API[cmd/api] --> E[events routes]
    API --> B[bookings routes]
    API --> P[payments routes]
    API --> R[reports routes]
    E --> BS[bookings client: stock and history]
    B --> ES[events client: sale terms]
    B --> PS[payments client: summaries]
    B --> N[notifications client: queue]
    P --> BT[bookings client: transitions]
    P --> N
    R --> ES
    R --> BS
    R --> PS
```

### 3.4 Atomic workflows

The initiating service calls `WithinTx(ctx, func(txCtx context.Context) error)` once. The platform binds the transaction to the derived context. Every participating client forwards it, and every repository resolves the same handle through the platform. Joining an existing transaction never commits it. Only the outer owner commits, after every required operation succeeds. Return errors to roll back the entire unit. Run transaction-bound calls sequentially.

| Workflow owner | Coordination |
|---|---|
| events | Validate organizer through accounts. Use bookings for historical booking checks, live availability and quota adjustments. Invalidate event caches after commit. |
| bookings | Validate event and category hierarchy through events.SaleTerms. Run the Redis gate, then persist booking and items and call notifications.ScheduleReminder inside one transaction. Cancel reminders on cancellation or expiry. Release stock after commit per §6.7. |
| payments | Call the simulator outside SQL. On initiation lock and recheck through bookings, record the attempt, set pending and cancel the reminder together. On callback deduplicate the event, lock through bookings, update the attempt and booking, then enqueue confirmation only on first success. Roll back all changes if enqueue fails. |
| notifications | Claim jobs locally. Read current booking state through bookings before sending a reminder. Use accounts for recipient snapshots and batched events and bookings clients for template data. Send outside the claim transaction. |
| reports | Check owner scope through events. Ask owners for bounded projections and aggregates. Deduplicate IDs per page, batch independent reads, merge by ID and stream. Apply owner filters before pagination. Cancel siblings on failure (§8.4). |

Redis, gateway calls and email delivery cannot participate in a PostgreSQL commit. Keep compensation, recovery and deduplication in sections 6–8. Sequence diagrams below collapse in-process calls into a service lane. Each persistence operation still goes through its owner.

## 4. Project structure

```text
cmd/
  api/                    # composition root, routes and lifecycle
  migrate/                # embedded migrations and seed clients
  payment-sim/            # external simulator entry point
internal/
  config/                 # Viper
  domain/                 # shared money and errors only
  platform/               # pools, transaction scope, clock, tracing, HTTP helpers
  modules/
    accounts/
    events/
    bookings/             # representative module
      module.go           # construction, Register and lifecycle wiring
      client.go           # service wrapper
      client/contracts.go # public interfaces and plain DTOs
      internal/
        controller.go
        model.go
        service.go
        repository.go
        stock.go
        sweeper.go
    payments/
    notifications/
    reports/
  paymentsim/             # simulator implementation, no domain imports
migrations/               # one ordered stream of owner-reviewed SQL
templates/                # embedded email templates
test/integration/         # black-box module and workflow tests
docs/                     # generated API reference
specs/                    # design and implementation guide
```

Use this shape for all six modules, omitting unused adapters. Reports have no database repository. Notifications have no HTTP controller. Go's nested `internal` rule blocks private imports by siblings and top-level tests. Put white-box tests beside the private code. See [boundary checks](TESTING.md#13-module-boundaries).

## 5. Request lifecycle

### 5.1 Middleware order (main API)

| Order | Middleware | Why here |
|---|---|---|
| 1 | Panic recovery | Outermost, so nothing escapes (F-PLT-06) |
| 2 | Request ID | Everything after can log with it (F-PLT-03) |
| 3 | Access log | Logs status and duration after the response |
| 4 | Security headers, CORS, body size limit (1 MB) | Cheap rejection of bad traffic |
| 5 | IP limit for non-reserve routes | Protects everything below |
| 6 | Request timeout (10 s default) | Bounds work; derives the request context |
| 7 | Route group middleware | Auth, RBAC and the user limit for reserve. Apply only one limit per route (§11.4) |
| 8 | Handler | Validate, call service, respond |

### 5.2 Context rules

- Every service and adapter method takes a `context.Context` as its first parameter.
- The request context carries the request ID, the authenticated user and a request-scoped logger.
- Database queries, Redis calls and outbound HTTP calls all use the request context, so a client disconnect or timeout cancels them (F-BOOK-01 AC-6, F-RPT-03 AC-2).
- **Compensating actions** (releasing stock after a failed insert) must still run when the request context is already cancelled. They use a context detached from cancellation with its own short timeout (2 s).

### 5.3 Error handling

One error middleware converts domain errors into the standard envelope (stable code, message, field errors). Unknown errors return a generic message plus the request ID; details go only to the log (F-PLT-06).

---

## 6. Core design: stock, holds and the booking flow

### 6.1 The central problem

"Check availability, then decrement" is a race. The design removes the gap by using **one atomic operation** as the gate, and by letting **PostgreSQL decide the final truth**.

### 6.2 Responsibilities of each store

| Concern | Redis | PostgreSQL |
|---|---|---|
| Available stock per category | **Counter, the fast gate** (atomic) | Derived: quota minus active bookings (used to rebuild and reconcile) |
| Tickets per user per event (BR-03) | **Counter, checked in the same atomic step as stock** | Derived from active bookings (rebuild) |
| Booking, line items, price snapshot, status, deadline | not stored | **Source of truth** |
| Payment, payment events, orphaned payments | not stored | **Source of truth** |
| Release markers (exactly-once release) | Short-lived marker keys | Release timestamp on the booking |
| Idempotency keys for reserve | Key with 24 h TTL | not stored |
| Cache, rate limit counters, locks | Yes | not stored |

A "hold" is therefore **a decremented counter plus a `held` booking row with a deadline**. The Postgres row is the arbiter of whether the hold exists (ADR-03); Redis is the speed layer in front of it.

### 6.3 Redis key catalog (design level)

Exact TTLs and value formats are finalized in `DATA_MODEL.md`.

| Purpose | Key shape | Notes |
|---|---|---|
| Stock | `stock:{categoryId}` | Integer, available tickets |
| User limit | `userlimit:{eventId}:{userId}` | Integer, active tickets (held, pending, confirmed) |
| Ready marker | `stock:ready` | Absent after a Redis restart; triggers rebuild |
| Release marker | `released:{bookingId}` | Set once; makes release idempotent |
| Idempotency | `idem:{userId}:{key}` | In progress for 60 s, completed for 24 h |
| Event cache | `cache:event:{eventId}` | Static data only |
| List cache | `cache:events:{version}:{paramsHash}` | Version bumped on writes |
| List version | `cache:events:version` | Incremented to invalidate every list at once |
| Rate limit | managed by the limiter | Shared across instances |
| Locks | `lock:{name}` | Token-checked, with TTL |

### 6.4 The atomic gate

A single Redis server-side script (Lua) performs these steps as one indivisible operation:

1. Confirm the stock-ready marker exists, otherwise answer "not ready".
2. For every line item, confirm available stock is at least the requested quantity.
3. Confirm the user's active ticket count plus the request total is at most 4.
4. Only if **all** checks pass: decrement every stock counter and increase the user counter.
5. Return a result code: success, sold out (with which category), limit exceeded (with how many remain), or not ready.

Because it is one script, there is no interleaving between check and decrement, which gives BR-01, BR-03 and BR-12 (all or nothing) without locks.

All keys used by one script must live on the same Redis node. With a single Redis instance (the MVP) this is automatic. A cluster would need hash tags in the key names; this is recorded as a known constraint.

### 6.5 Reserve: order of operations

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant H as Handler
    participant S as Booking service
    participant R as Redis
    participant P as PostgreSQL

    C->>H: Reserve (JWT, items, optional Idempotency-Key)
    H->>H: Auth, rate limit, validate
    H->>S: Reserve(ctx, user, items)
    S->>R: Idempotency check (set if absent)
    S->>S: Read event and categories from cache, check published, window, not started
    S->>R: Atomic gate (stock + user limit)
    alt sold out, limit exceeded or not ready
        R-->>S: Rejection code
        S-->>C: Error, no database work
    else gate passed
        S->>P: BEGIN
        S->>P: Insert booking and items (price snapshot, deadline)
        S->>P: Insert reminder job (run 2 min before deadline)
        S->>P: COMMIT
        alt database error or context cancelled
            S->>R: Compensate with detached context (return stock and user counter)
        end
        S-->>C: Held booking with expires_at
    end
```

Why this order:

- **Sold-out requests never reach Postgres.** In the 1,000-for-500 scenario, 500 requests are turned away by Redis in about a millisecond each; only the successful ones go through a database transaction. This protects the connection pool.
- **Redis first, then Postgres.** A rejection is cheap and final. If Postgres then fails, the compensation returns the stock. If the compensation itself fails (Redis down at that instant), the reconciler corrects the counter (section 8.3).
- **Static checks use the cache** (published, sale window). The transaction re-checks the event status with a cheap read so an unpublish that raced with the cache cannot slip through for long (S8 allows existing holds to survive, but new ones must stop).

### 6.6 Booking state machine

```mermaid
stateDiagram-v2
    [*] --> held: reserve
    held --> payment_pending: initiate payment
    payment_pending --> confirmed: success webhook
    payment_pending --> held: failure webhook
    held --> cancelled: owner cancels
    held --> expired: deadline passed
    payment_pending --> expired: deadline + grace passed
    confirmed --> [*]
    cancelled --> [*]
    expired --> [*]
```

**Every transition is a conditional update**: "set status to Y where the id matches **and status is still X**". The number of rows affected says whether this caller won. Two competing actors can never both succeed (ADR-03).

### 6.7 Stock release (cancel and expiry)

Release means: add the quantities back to stock, subtract them from the user counter. It happens **after** the status change commits, through a script that first checks a release marker for that booking, so running it twice changes nothing (F-BOOK-05 AC-4, F-BOOK-06 AC-3).

If the process crashes between the commit and the release, the booking is `expired` or `cancelled` with no release timestamp. The sweeper also looks for those and finishes the release. Result: **at-least-once attempts, exactly-once effect**.

### 6.8 Changing quota while selling (F-CAT-02)

Reducing quota by N is allowed only if available stock is at least N (BR-07).

| Change | Order | Reason |
|---|---|---|
| Reduce | Redis script first (reserve the reduction, rejects if stock is insufficient), then Postgres commit; on database failure, give the reduction back | Redis can say "no" atomically |
| Increase | Postgres commit first, then Redis increment | A failed commit must not leave extra phantom stock |

Concurrent edits to the same category are serialized by locking the category row in Postgres for the duration of the edit.

---

## 7. Payment and confirmation

### 7.1 Components

The mini-service has two logical halves in one binary, talking over real HTTP so the outbound client and the receiver are both exercised:

- **Gateway simulator:** creates payments, and on instruction (succeed, fail, delay, duplicate) sends a **signed** webhook to the receiver URL given at creation.
- **Webhook receiver:** routed with httprouter (`/webhooks/:provider`), verifies signature and timestamp, then forwards the event to an **internal** route of the main API with a service token.

### 7.2 Initiate payment (order of operations)

1. Check ownership. Return the open payment for a pending booking. Otherwise require an unexpired hold and choose the next attempt number (first is 1).
2. Ask the gateway to create the payment, using the **`{booking_id}:{attempt}` as the gateway idempotency key** (D18). A retry or a second click gets the same payment back (F-PAY-01 AC-3). The call uses the request context, so a timeout fails the request with the booking still `held` (AC-4).
3. In one transaction lock the booking and recheck the deadline and attempt. Return the existing payment if another request already opened that attempt. Otherwise conditionally move `held` to `payment_pending` and insert the payment row with the gateway reference. If the conditional update affects no row (the booking expired in the meantime), the transaction does nothing and the abandoned gateway payment can never be confirmed.

Gateway first, database second, on purpose: the reverse order could leave a `payment_pending` booking with no real payment behind it.

### 7.3 Webhook processing

```mermaid
sequenceDiagram
    autonumber
    participant G as Gateway simulator
    participant W as Webhook receiver
    participant A as API internal route
    participant P as PostgreSQL

    G->>W: Signed event (id, payment, status, amount, timestamp)
    W->>W: Verify signature and timestamp window
    W->>A: Forward event with service token
    A->>P: BEGIN
    A->>P: Insert event record (unique provider event id)
    alt event id already exists
        A->>P: ROLLBACK
        A-->>W: 200 already processed
    else new event
        A->>P: Lock booking row
        A->>P: Conditional transition + payment update
        A->>P: Insert email job only on first confirmation
        A->>P: COMMIT
        A-->>W: 200 processed
    end
```

Deduplicate on (provider, provider_event_id). For a new event, resolve gateway_ref and lock the booking. Unknown references yield `invalid_state`. A callback for a closed attempt cannot settle a newer one. Record a conflicting success for a failed attempt as `invalid_state` for review and ignore repeated terminal outcomes. Check success amounts before any transition. For an open attempt use this matrix:

| Event | Booking is | Result |
|---|---|---|
| success, amount matches | `payment_pending` | Payment `succeeded`, booking `confirmed`, email job queued |
| success, amount differs | any | Rejected and flagged; booking unchanged (BR-18) |
| success | `expired` or `cancelled` | Payment `orphaned`, warning logged, no stock taken (BR-20, D13) |
| success | `confirmed` | Ignored (duplicate semantics), logged |
| success | `held` (payment never initiated here) | Treated as invalid, flagged |
| failure | `payment_pending` | Payment `failed`, booking back to `held` (F-PAY-04) |
| failure | `confirmed` | Ignored, logged |

### 7.4 Resolving the expiry versus payment race (FEATURES S3, R3)

Both the sweeper and the webhook handler lock the **same booking row** and use **conditional transitions**:

- If the webhook commits first, the booking is `confirmed`. The sweeper's later conditional update affects zero rows and it skips the booking.
- If the sweeper commits first, the booking is `expired`. The webhook then sees `expired` and takes the orphaned path.

The grace period (D12) makes this collision rare for real payers: a `payment_pending` booking is not expired until the deadline plus 2 minutes, so normal webhook delay does not lose the payment. Exactly one outcome always wins, and stock stays consistent because release only follows a successful `expired` or `cancelled` transition.

---

## 8. Background workers

All workers share one root context and one lifecycle manager. Each exposes start, stop and "wait until done".

### 8.1 Expiry sweeper (F-BOOK-06)

```mermaid
flowchart TD
    T["Tick every 1 s (configurable)"] --> Q["Select overdue bookings in a batch<br/>held past deadline, or payment_pending past deadline + grace<br/>lock rows, skip rows locked by others"]
    Q -->|none| T
    Q -->|batch| U["Conditional update to expired<br/>(commit)"]
    U --> L["Release stock and user counter<br/>idempotent via release marker"]
    L --> M["Record release timestamp"]
    M --> Q2["Also pick up expired/cancelled rows<br/>with no release timestamp (crash recovery)"]
    Q2 --> T
```

- Polls **Postgres**, not Redis, because Postgres is the truth and survives Redis restarts (ADR-04).
- Row locking that skips rows locked by another transaction lets two API instances sweep in parallel without ever handling the same booking (S11).
- Batch size is bounded (for example 200) so a huge backlog cannot hold a transaction open.
- Worst-case latency to release = interval (1 s) + batch processing, comfortably inside NFR-04's 5 s.

### 8.2 Notification queue and workers (F-NOTIF-01 to 03)

The queue is a **table in PostgreSQL** (ADR-05).

- **Confirmation email:** inserted in the same transaction that confirms the booking, so a job exists if and only if the confirmation committed (F-PAY-03 AC-4).
- **Reminder email:** inserted at reserve time with a "run at" two minutes before the deadline. When the booking leaves `held` (paid, cancelled, expired), the pending reminder is cancelled in the same transaction (F-NOTIF-02 AC-2).
- **Dispatcher:** polls for due jobs with row locking, marks them in-progress and pushes them into a bounded channel.
- **Worker pool:** N goroutines read the channel, render an embedded template, call the mailer port (the fake sender logs recipient, type and booking ID only).
- **Retry:** on failure, increase the attempt count and set the next attempt time with exponential backoff; after the initial send and 3 retries mark `failed` with the last error.
- **Shutdown:** stop the dispatcher, let workers finish the current job, release jobs still marked in-progress back to pending (F-NOTIF-03 AC-3).

### 8.3 Redis rebuild and reconciler (F-BOOK-09)

**Rebuild at startup (and whenever the ready marker is missing):**

1. Readiness reports not ready; reserve answers "temporarily unavailable".
2. Take a distributed lock (token-checked, with TTL) so only one instance rebuilds.
3. For each category, set stock to quota minus the sum of quantities in active bookings. For each event with active bookings, set the per-user counters.
4. Set the ready marker, release the lock, report ready.

**Periodic reconciliation:** compare Redis counters with the values derived from Postgres for categories whose sale window is open. A mismatch is corrected only if it is seen on two consecutive runs at least 30 seconds apart, so the reconciler never fights with in-flight reservations. Every correction is logged with both values.

### 8.4 Parallel report aggregation (F-RPT-02)

The platform report runs independent aggregate queries in parallel under a shared cancellation scope: the first failure cancels the rest and the whole request fails (F-RPT-02 AC-3).

---

## 9. Caching strategy (D8)

| Data | Cached? | Invalidation | Safety net |
|---|---|---|---|
| Event static data and category static fields | Yes | Deleted on any write to the event or its categories | TTL 5 minutes |
| Public event lists | Yes, key includes a version number | Any event or category write increments the version, so every old list key is orphaned at once | TTL 60 seconds |
| **Availability** | **No, always live** | n/a | n/a |
| Reports | No | n/a | n/a |

- **Detail endpoint:** read static data from cache, then read the stock counters live in one batched Redis call and merge.
- **List endpoint:** "sold out" flags may lag by up to 60 seconds (F-EVT-04 AC-5). The detail and reserve paths are always exact.
- **Stampede protection:** concurrent cache misses for the same key in one process are collapsed into a single database load; a short lock covers the multi-instance case.
- **Why version keys:** deleting list entries by pattern means scanning Redis. Incrementing one number is atomic and constant time.

---

## 10. Failure modes and degraded behavior

| Failure | Behavior | Rationale |
|---|---|---|
| Redis down | Reserve and cancel return "temporarily unavailable" (the stock gate is gone, selling blind would risk overselling). Public reads fall back to Postgres, with availability computed from the database. Login uses a per-instance in-memory limiter; other limiters fail open | Correctness over availability for stock, availability for reads (ADR-09) |
| Redis restarted (data lost) | Ready marker missing, so rebuild runs automatically | R2 |
| Postgres down | Readiness fails; all writes fail clearly; cached public reads may keep serving until TTL | Source of truth unavailable |
| Postgres slow | Request timeouts cancel queries; sold-out requests are unaffected because they never reach it | Protects the pool |
| Gateway simulator down | Initiate payment fails fast with the booking still `held`; customer can retry before the deadline | F-PAY-01 AC-4 |
| Webhook delivered late | Grace delays the sweep. Success after committed expiry is orphaned and flagged | D12, D13 |
| Webhook delivered twice | Unique event ID makes the second call a no-op | BR-19 |
| API crash mid-reserve | Between gate and commit: counter stays decremented with no booking; reconciler corrects it | R1 |
| API crash after expiry commit | Release marker absent; sweeper finishes the release on restart | Section 6.7 |
| Email provider failing | Retries with backoff, then marked failed; booking unaffected | F-NOTIF-03 |

---

## 11. Cross-cutting concerns

### 11.1 Configuration

Layered: defaults, then config file, then environment variables (environment wins). Required values (database URL, Redis URL, JWT secret of at least 32 characters, webhook secret, internal service token) cause startup to fail with the missing key named. Tunables: hold TTL, grace period, sweeper interval, reconciler interval, rate limits, cache TTLs, worker count, queue size, timeouts, docs enabled, simulator enabled.

### 11.2 Logging

- Structured JSON, one logger per request enriched with request ID, user ID and route.
- Background jobs create a fresh correlation ID per run (F-PLT-03 AC-3).
- Never logged: passwords, tokens, signatures, full email bodies.
- Levels: debug in local, info in staging and production, configurable per environment.
- Decision: use the standard library structured logger unless your `11-logging` folder committed to another library; either way the logger sits behind one small port so modules do not depend on it directly.

### 11.3 Security

| Area | Design |
|---|---|
| Passwords | bcrypt, cost 10 to 12, inputs limited to 72 bytes |
| JWT | HS256 with a 32+ character secret, algorithm pinned on verify, 15-minute lifetime, claims: user ID, role |
| Roles | Checked in middleware per route group, never trusted from request bodies |
| Internal routes | Separate route group requiring the service token and not listed in public docs; bound to the private network in Compose |
| Webhooks | HMAC signature over the raw body plus a timestamp window of 5 minutes (replay protection) |
| Input | Validation on every DTO; body size limit; strict JSON parsing |
| Errors | No internals in responses; request ID for support |
| Secrets | Environment only; never committed; never logged |
| Transport | TLS is expected at a reverse proxy in real deployments (out of scope locally) |

### 11.4 Rate limiting (F-PLT-05)

| Scope | Default | Key |
|---|---|---|
| Auth endpoints | 10 per minute | IP |
| Reserve | 5 per 10 seconds | User |
| Everything else | 100 per minute | IP |

Counters live in Redis so multiple instances share them.

### 11.5 Graceful shutdown (F-PLT-04)

Budget: 15 seconds total.

| Step | Action | Budget |
|---|---|---|
| 1 | Receive signal; readiness starts failing | immediate |
| 2 | Short pause so a load balancer stops routing | 2 s |
| 3 | Stop accepting connections; wait for in-flight requests | up to 7 s |
| 4 | Cancel the worker context; wait for sweeper, dispatcher, workers and reconciler | up to 4 s |
| 5 | Close Redis and PostgreSQL connections (only after step 4) | 1 s |
| 6 | Flush logs and exit | remaining |

A goroutine-leak check in tests asserts nothing survives step 6.

### 11.6 Database access (ADR-07)

| Use | Tool | Why |
|---|---|---|
| CRUD, relations, transactions, row locking | GORM | Productivity; practice with preload, scopes, hooks, soft delete |
| Reports and exports | `database/sql` | Hand-written aggregates, streaming rows, closer to the metal |
| Migrations | Embedded SQL files | Reviewable, versioned, runnable from the binary |

Connection pool is sized deliberately (for example, 25 open connections). Requests wait for a connection only as long as their context allows, so overload turns into fast timeouts instead of a pile-up.

### 11.7 Transactions and isolation

The default isolation level is enough. Correctness comes from three things, not from stronger isolation: conditional updates, row locks on the booking when two actors compete, and unique constraints for deduplication (provider event ID, one active payment per booking, category name per event).

---

## 12. Deployment topology (local)

```mermaid
flowchart LR
    subgraph compose["docker compose"]
        migrate["migrate (one-shot)"]
        api["api :8080"]
        sim["payment-sim :9090"]
        pg[("postgres :5432")]
        rd[("redis :6379")]
    end
    migrate --> pg
    api --> pg
    api --> rd
    api --> sim
    sim --> api
```

| Service | Notes |
|---|---|
| `postgres` | Named volume, health check |
| `redis` | Health check; persistence optional because everything is rebuildable |
| `migrate` | Runs once, api waits for it to finish |
| `api` | Waits for healthy dependencies; exposes docs when enabled, off by default in production |
| `payment-sim` | Internal port; reaches the API's internal route group over the Compose network |

Build with a multi-stage Dockerfile (compile stage, minimal runtime image, non-root user). `docker compose up` must bring up the whole stack (NFR-12).

---

## 13. Traceability

### 13.1 Scenarios to mechanisms

| Scenario | What guarantees it |
|---|---|
| S1 1,000 buyers, 500 tickets | Atomic gate (6.4); sold-out never reaches Postgres |
| S2 Same user double-click | User counter inside the same atomic step; idempotency key |
| S3 Expiry versus payment | Row lock plus conditional transitions (7.4) |
| S4 Duplicate webhook | Unique provider event ID (7.3) |
| S5 Late payment | Outcome matrix, orphaned path (7.3) |
| S6 Redis restart | Ready marker, rebuild, reconciler (8.3) |
| S7 Quota cut during sale | Redis-first reduction and category row lock (6.8) |
| S8 Unpublish with holds | Existing bookings untouched; new reserve checks status |
| S9 Client disconnect | Request context plus detached compensation (5.2, 6.5) |
| S10 Shutdown under load | Ordered shutdown (11.5) |
| S11 Two sweepers | Row locking that skips locked rows; idempotent release (8.1, 6.7) |
| S12 Cached page after price edit | Delete on write, version bump, TTL safety net (9) |

### 13.2 Non-functional requirements to mechanisms

| NFR | Mechanism |
|---|---|
| NFR-01 zero oversell | 6.4 atomic gate; 6.7 idempotent release; 8.3 reconciliation |
| NFR-02 reserve p95 under 300 ms | Redis rejects early; only winners use a short transaction; bounded pool |
| NFR-03 cached read p95 under 50 ms | Section 9 |
| NFR-04 release within 5 s | 1 s sweeper tick (8.1) |
| NFR-05 shutdown within 15 s | 11.5 |
| NFR-06 reconcilable stores | Postgres truth, rebuild and reconcile (8.3) |
| NFR-07, NFR-08 security and input | 11.3 |
| NFR-09 abuse protection | 11.4 |
| NFR-10 observability | 11.2 |
| NFR-11 testable services | Ports and injected clock (section 3) |
| NFR-12 one-command start | Section 12 |
| NFR-13 docs cannot drift | Generated docs plus CI drift check (F-DOC-03) |

### 13.3 Repo topics to components

| Repo folder | Where it lives in this architecture |
|---|---|
| `1-basic` | Domain types, domain errors, interfaces and ports |
| `2-unit-test` | Service tests with fake ports and injected clock |
| `3-goroutine` | Sweeper, dispatcher, worker pool, reconciler, parallel reports |
| `4-context` | Request context, detached compensation, cancellation, shutdown |
| `5-database` | Reports and export through `database/sql` |
| `6-embed` | Migrations and email templates |
| `7-web` | Payment mini-service HTTP server and outbound client |
| `8-httprouter` | Webhook receiver routes |
| `9-json` | Money and status marshaling, streaming export, raw webhook payload |
| `10-rest-api` | Handler conventions, envelope, status mapping |
| `11-logging` | Logger port, request and job correlation |
| `12-generics` | Envelope, pagination, typed cache helper, base repository |
| `13-go-validation` | DTO validation in handlers |
| `14-go-viper` | Config layer |
| `15-go-fiber` | Middleware chain, route groups, error middleware |
| `16-gorm` | Repositories, transactions, locking, soft delete |
| `17-redis` | Atomic gate, cache, idempotency, rate limit, locks |
| `go-ecommerce-cart` | Booking line items and price snapshot |
| `go-goroutine-practice` | Load-test harness for S1, S2, S10, S11 |

---

## 14. Architecture decision records

### ADR-01 Modular monolith plus one small service
- **Context:** One developer, learning goals, a tight consistency requirement around stock.
- **Decision:** One API binary composed of six encapsulated business modules, with workers inside it, plus the payment mini-service as a separate binary.
- **Alternatives:** Microservices per domain; everything in one binary including the simulator.
- **Consequences:** No distributed transactions to solve. The separate simulator keeps `net/http` and httprouter practice honest and mimics a real third-party gateway.

### ADR-02 Redis atomic script as the stock gate
- **Context:** Thousands of simultaneous buyers for a few hundred tickets.
- **Decision:** One server-side script checks and decrements stock and user limits atomically.
- **Alternatives:** Row lock on the category in Postgres; optimistic version column with retries.
- **Consequences:** Fast rejection and a protected database. Cost: two stores must be kept consistent, handled by Postgres-as-truth, compensation, rebuild and reconciliation. Redis Cluster would need hash-tagged keys.

### ADR-03 Postgres arbitrates every state change
- **Context:** Webhook, sweeper and customer actions can collide.
- **Decision:** Conditional updates (expected current status) plus a lock on the booking row when two actors may compete; rows affected decides the winner.
- **Alternatives:** Distributed locks; serializable isolation.
- **Consequences:** Simple, testable, no lock-expiry hazards.

### ADR-04 Sweeper polls Postgres
- **Context:** Holds need timely expiry.
- **Decision:** A 1-second poll over an indexed deadline query with row-skipping locks.
- **Alternatives:** Redis key-expiry notifications; delayed jobs in Redis.
- **Consequences:** Expiry notifications are fire-and-forget and are lost if the listener is down. Polling survives restarts and needs no extra infrastructure. The cost is a small, indexed query per second.

### ADR-05 Notification queue in PostgreSQL
- **Context:** Emails must not be lost on a crash, and must exist only if the confirmation committed.
- **Decision:** A jobs table written in the same transaction as the business change, drained by a dispatcher and a worker pool.
- **Alternatives:** In-memory channel only; Redis list.
- **Consequences:** Atomic with the booking change and durable. Slightly slower than memory, which is irrelevant for emails.

### ADR-06 Cache static data, read availability live
- **Context:** Read-heavy, but stock changes by the millisecond during a sale.
- **Decision:** Cache event and category static data; merge live counters on every detail read; list pages may lag by 60 s.
- **Alternatives:** Cache everything with short TTL; no cache.
- **Consequences:** Exact availability where it matters, cheap reads elsewhere.

### ADR-07 GORM for transactional code, `database/sql` for reports
- **Context:** The repo covers both; the two jobs differ.
- **Decision:** Use GORM for writes and database/sql for reporting projections inside the owning repositories. Reports consume clients only.
- **Consequences:** Two access styles to maintain, but each is used where it fits and both are learned.

### ADR-08 Idempotency scopes
- **Decision:** A client-supplied idempotency key (Redis, 24 h) for reserve; a unique provider event ID (Postgres) for webhooks; booking ID plus attempt toward the gateway.
- **Consequences:** Retries are safe at every boundary that can repeat.

### ADR-09 Redis-down policy
- **Decision:** Stock-changing operations fail closed; reads degrade to Postgres; login falls back to an in-memory limiter; other limiters fail open.
- **Consequences:** Overselling is impossible during a Redis outage at the cost of temporary inability to book.

### ADR-10 Internal routes for webhook forwarding
- **Decision:** The receiver forwards to a separate route group guarded by a service token, hidden from public docs and reachable only on the private network.
- **Consequences:** The public API never exposes payment confirmation to customers.

---

## 15. Downstream coverage

| Document | Responsibility |
|---|---|
| `DATA_MODEL.md` | Table definitions and indexes (deadline index for the sweeper, unique keys listed in 11.7); ID type; release timestamp on bookings; notification job table with status, attempts and run-at; payment event table; Redis TTLs and value formats; soft delete columns |
| `API_SPEC.md` | Final status codes; 403 versus 404 for foreign resources; internal route contracts; error code catalog; idempotency header name; export formats |
| `TESTING.md` | One named test per scenario S1 to S12; Redis script tests against a real Redis container; clock-driven expiry tests; shutdown and leak tests |
| `TASKS.md` | Order work so milestone M3 delivers the atomic gate and state machine before workers |

[Feature traceability across the seven specs](TASKS.md#feature-traceability)
