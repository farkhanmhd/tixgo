# TixGo: Product Requirements Document (PRD)

| | |
|---|---|
| **Project** | TixGo, a flash-sale event ticketing REST API |
| **Author** | Farkhan Muhammad |
| **Status** | Draft v0.1 |
| **Date** | 2026-12-18 |
| **Type** | Portfolio / learning project (backend only, no frontend) |
| **Stack** | Go, Fiber, PostgreSQL, Redis, GORM, Viper, Scalar (API docs) |

**Architecture** — Deploy the business API and its workers together. Accounts, events, bookings, payments, notifications and reports communicate through in-process clients. PostgreSQL and Redis are shared infrastructure with explicit ownership. The separate payment simulator models an outside gateway. See [module boundaries](ARCHITECTURE.md#31-ownership-and-public-contracts).

Companion docs (written after this one): `FEATURES.md`, `ARCHITECTURE.md`, `DATA_MODEL.md`, `API_SPEC.md`, `TESTING.md`, `TASKS.md`.

---

## 1. Overview

### 1.1 Problem statement

When a popular concert goes on sale, thousands of people try to buy the same limited tickets at the same second. A naive API has three failure modes:

1. **Overselling:** two buyers get the same last ticket because stock is checked and decremented in separate steps.
2. **Stuck inventory:** a buyer reserves tickets, abandons checkout, and the tickets stay locked forever.
3. **Slow or crashing reads:** every visitor hits the database to view the same event page.

TixGo is a backend API that solves these three problems for event organizers and buyers.

### 1.2 Product vision

A correct, fast ticketing API where **stock is never oversold**, **unpaid reservations expire automatically**, and **popular event pages are served from cache**.

### 1.3 Why this project exists (learning intent)

Beyond the product, this project is a deliberate exercise to apply everything from the `golang-learning` repository in one realistic system: basics, unit tests, goroutines, context, database/sql, embed, net/http, httprouter, JSON, REST, logging, generics, validation, Viper, Fiber, GORM, Redis. Section 12 maps each topic to where it is used.

---

## 2. Goals

| ID | Goal | Measurable by |
|---|---|---|
| G1 | Never oversell tickets under concurrent load | Load test: 1,000 concurrent reserve requests on 500 tickets produce exactly 500 successes |
| G2 | Unpaid reservations release stock automatically | Expired holds return stock within 5 seconds of expiry |
| G3 | Serve read-heavy endpoints from cache | Cached event detail is at least 5x faster than uncached in a benchmark |
| G4 | Provide a clean, documented, versioned REST API | 100% of public routes appear in Scalar with success and error responses |
| G5 | Be production-shaped | Structured logs, config per environment, graceful shutdown, Docker Compose setup |
| G6 | Be well tested | At least 70% coverage on the service layer, plus integration and concurrency tests |
| G7 | Cover every topic in the learning repo | Coverage matrix (section 12) fully checked |

## 3. Non-goals

- Frontend or mobile app.
- Real payment gateway integration. Payment is simulated (see decision D1).
- Refunds, chargebacks and partial cancellations after payment.
- Numbered or seat-map selection. Tickets are quota-based per category (decision D3).
- Multi-currency. Single currency (IDR), stored as integer minor units.
- Resale or ticket transfer between users.
- QR code generation or venue check-in scanning.
- Real email delivery. Notifications use a fake sender that logs.

---

## 4. Personas

### P1: Customer (Rani, 24)
Buys concert tickets online. Wants a fast checkout, a clear deadline to pay, and certainty that a confirmed ticket is really hers. Frustrated by "sold out after I paid" and by pages that time out during a sale.

### P2: Organizer (Budi, 35)
Runs a small event company. Wants to publish events, define ticket categories with price and quota, and see how sales are going. Needs confidence that stock numbers are accurate.

### P3: Admin (Platform operator)
Oversees the platform. Wants to see sales reports across events, take down problematic events, and export data.

### P4: System (background actors)
Not a human, but a real actor: the expiry sweeper, the notification worker pool, and the payment gateway webhook. They have requirements too (idempotency, retries, safe shutdown).

---

## 5. Scope

### 5.1 In scope (MVP)

| Module | Summary |
|---|---|
| **Auth & users** | Register, login, JWT, roles (customer, organizer, admin) |
| **Events** | Organizers create and publish events; public browse, search, filter, detail |
| **Ticket categories** | Per-event categories with price, quota and sales window |
| **Booking** | Reserve tickets, 10-minute hold, pay, confirm, cancel before payment, expire |
| **Payment (simulated)** | Mock gateway creates a payment; signed webhook confirms it |
| **Notifications** | Async emails for confirmed and expiring bookings (fake sender) |
| **Reports** | Admin and organizer sales reports; streaming export |
| **Platform** | Rate limiting, health check, structured logging, config, graceful shutdown |
| **Docs** | Scalar API reference generated from handler annotations |

### 5.2 Stretch (post-MVP)

- Waiting-room queue using a Redis sorted set.
- Redis pub/sub notification when stock is released.
- OpenTelemetry tracing.
- Refresh tokens and token revocation.

---

## 6. User stories

Priority uses MoSCoW: **M**ust, **S**hould, **C**ould. Detailed acceptance criteria live in `FEATURES.md`.

### 6.1 Customer

| ID | Story | Priority |
|---|---|---|
| US-C-01 | As a customer, I want to register and log in, so that I can book tickets. | M |
| US-C-02 | As a customer, I want to browse and search published events, so that I can find one to attend. | M |
| US-C-03 | As a customer, I want to see ticket categories with price and remaining availability, so that I can decide what to buy. | M |
| US-C-04 | As a customer, I want to reserve tickets and see a clear payment deadline, so that I know how long I have to pay. | M |
| US-C-05 | As a customer, I want to be told immediately if tickets are sold out, so that I don't waste time. | M |
| US-C-06 | As a customer, I want to pay for my reservation, so that my tickets are confirmed. | M |
| US-C-07 | As a customer, I want to cancel an unpaid reservation, so that I can release tickets I no longer want. | S |
| US-C-08 | As a customer, I want to see my booking history and status, so that I can track what I bought. | M |
| US-C-09 | As a customer, I want an email when my booking is confirmed or about to expire, so that I don't miss it. | S |

### 6.2 Organizer

| ID | Story | Priority |
|---|---|---|
| US-O-01 | As an organizer, I want to create and edit events in draft, so that I can prepare before publishing. | M |
| US-O-02 | As an organizer, I want to define ticket categories with price, quota and sales window, so that I control what is sold. | M |
| US-O-03 | As an organizer, I want to publish or unpublish an event, so that I control when it is visible. | M |
| US-O-04 | As an organizer, I want to see sales per category for my events, so that I can monitor demand. | S |
| US-O-05 | As an organizer, I want to be blocked from reducing quota below tickets already sold, so that data stays consistent. | M |

### 6.3 Admin

| ID | Story | Priority |
|---|---|---|
| US-A-01 | As an admin, I want to see revenue and sales across all events, so that I can monitor the platform. | S |
| US-A-02 | As an admin, I want to export large sales data without timeouts, so that I can analyze it offline. | S |
| US-A-03 | As an admin, I want to take down an event, so that I can handle policy violations. | C |

### 6.4 System

| ID | Story | Priority |
|---|---|---|
| US-S-01 | As the system, I must release stock for expired unpaid reservations, so that tickets are not locked forever. | M |
| US-S-02 | As the system, I must process duplicate payment webhooks safely, so that an order is never confirmed twice. | M |
| US-S-03 | As the system, I must shut down gracefully, so that in-flight requests and background jobs are not lost. | M |

---

## 7. Core business rules (summary)

Full numbered rules with edge cases are in `FEATURES.md`. The rules that define the product:

| ID | Rule |
|---|---|
| BR-01 | Available stock of a category is never negative and never exceeds its quota. |
| BR-02 | A reservation holds stock for **10 minutes** (configurable). |
| BR-03 | A customer may hold or buy at most **4 tickets per event** in total. |
| BR-04 | Only **published** events with an **open sales window** can be booked. |
| BR-05 | Expire and release unpaid holds at the sweep deadline. This is the original deadline for held bookings and includes the configurable two-minute grace for pending payment (D12, D17). |
| BR-06 | A booking is confirmed only by a verified payment callback, exactly once. |
| BR-07 | Quota cannot be reduced below (sold + currently held). |
| BR-08 | Prices are snapshotted at reservation time; later price changes do not affect existing bookings. |
| BR-09 | Money is stored as integer minor units, never floats. |
| BR-10 | Only the owning organizer (or an admin) can modify an event and its categories. |

### Booking lifecycle (high level)

```
held → payment_pending → confirmed (verified success)
payment_pending → held (failure, original deadline unchanged)
held → cancelled (owner cancellation)
held or payment_pending → expired (sweeper wins the row lock when due)
```

---

## 8. Functional requirements overview

| Area | Requirement summary |
|---|---|
| FR-AUTH | Register, login, JWT access token, role-based access control |
| FR-EVENT | CRUD, publish state, public listing with pagination, filter and search |
| FR-CAT | Ticket categories with price, quota, sales window |
| FR-BOOK | Atomic reservation, hold with TTL, cancel, expire, history |
| FR-PAY | Create simulated payment, signed webhook, idempotent confirmation |
| FR-NOTIF | Asynchronous notification pipeline with retry |
| FR-REPORT | Aggregated sales queries, streaming export |
| FR-PLAT | Rate limiting, health/readiness, config, logging, graceful shutdown |
| FR-DOC | Auto-generated interactive API reference |

---

## 9. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Correctness | Zero oversells under concurrency (load-tested). |
| NFR-02 | Performance | Reserve endpoint p95 under 300 ms at 1,000 concurrent requests on a developer laptop with Docker Compose. |
| NFR-03 | Performance | Cached event list and detail p95 under 50 ms. |
| NFR-04 | Reliability | Release within 5 seconds of the applicable sweep deadline under normal operation. |
| NFR-05 | Reliability | Graceful shutdown completes in-flight requests and drains workers within 15 seconds. |
| NFR-06 | Consistency | Redis and PostgreSQL stay reconcilable: Postgres is the source of truth for orders, Redis for fast stock counters and holds. |
| NFR-07 | Security | Passwords hashed with bcrypt; JWT signed with a secret from config; webhook signature verified; no secrets in the repo. |
| NFR-08 | Security | Input validated on every endpoint; consistent error responses that leak no internals. |
| NFR-09 | Abuse protection | Rate limit on auth and reserve endpoints, backed by Redis. |
| NFR-10 | Observability | Structured JSON logs with request ID on every line; log level configurable per environment. |
| NFR-11 | Maintainability | Layered architecture; service layer testable without a real database. |
| NFR-12 | Portability | One command (`docker compose up`) starts the full stack locally. |
| NFR-13 | Documentation | API reference is generated from code annotations and cannot silently drift. |

---

## 10. Success metrics

Because this is a learning and portfolio project, success is measured by verifiable checks rather than business KPIs.

| Metric | Target |
|---|---|
| Oversell test (1,000 concurrent / 500 stock) | Exactly 500 successes, 500 clean "sold out" responses |
| Hold expiry | Stock restored within 5 s of the applicable sweep deadline |
| Duplicate webhook delivery | Order confirmed once, second call returns success without side effects |
| Service-layer test coverage | At least 70% Go statement coverage |
| Routes documented in Scalar | 100% |
| Graceful shutdown | No lost in-flight request in a kill-during-load test |
| Full flow from docs page only | Register → login → authorize → reserve → pay → confirmed, using Scalar alone |
| Repo-topic coverage | All items in section 12 checked |

---

## 11. Constraints and assumptions

### 11.1 Constraints

- Backend only; Go with Fiber for the main API.
- PostgreSQL is the system of record; Redis is used for caching, stock counters, holds, rate limiting and locks.
- Runs locally via Docker Compose; no cloud dependency required.
- Solo developer; scope must stay finishable in roughly 5 to 6 weeks of part-time work.
- API docs generated with swaggo annotations and the `gofiber-scalar` middleware. Match the middleware module version to the Fiber major version in `go.mod`.

### 11.2 Assumptions

- A1: Traffic is bursty (flash sale), read-heavy before the sale and write-heavy at the start.
- A2: One currency (IDR) and one time zone for sales windows (stored in UTC, displayed per client).
- A3: Email delivery is simulated; failure and retry behavior is still implemented.
- A4: A single instance of the API runs in development, but the design must not break if multiple instances run (no in-memory-only locks for correctness).
- A5: The webhook mini-service is internal and trusts only requests carrying a valid signature.

---

## 12. Learning coverage (repo topics to project)

| Repo folder | Where TixGo uses it |
|---|---|
| `1-basic` | Structs, interfaces, custom error types across layers |
| `2-unit-test` | Table-driven service tests, handler tests, benchmark |
| `3-goroutine` | Email worker pool, expiry sweeper, parallel dashboard aggregation |
| `4-context` | Timeouts, cancellation to DB and Redis, graceful shutdown |
| `5-database` | Owner-local aggregates via `database/sql` and batched reporting clients |
| `6-embed` | Embedded SQL migrations, email templates, seed data |
| `7-web` | Webhook mini-service on `net/http`, middleware, outbound client |
| `8-httprouter` | Routing in the webhook service |
| `9-json` | Custom marshaling for money and status, streaming export, raw payloads |
| `10-rest-api` | Resource design, status codes, pagination, versioning |
| `11-logging` | Structured logs, request ID via context |
| `12-generics` | Generic response, pagination, cache helper, base repository |
| `13-go-validation` | DTO validation and custom rules |
| `14-go-viper` | Environment-based configuration |
| `15-go-fiber` | Routing groups, middleware, JWT, rate limit, error handler |
| `16-gorm` | Relations, transactions, locking, scopes, hooks, soft delete |
| `17-redis` | Cache-aside, atomic counters, TTL holds, rate limit, locks |
| `go-ecommerce-cart` | Booking line items with price snapshot |
| `go-goroutine-practice` | Concurrent load-test harness |

---

## 13. Risks and mitigations

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Redis and Postgres drift (stock counter differs from real orders) | Medium | High | Postgres is the source of truth; add a reconciliation job and a startup rebuild of counters from Postgres |
| R2 | Redis restarts and loses counters or holds | Medium | High | Rebuild counters on boot; expiry sweeper also checks Postgres holds |
| R3 | Race condition between payment webhook and hold expiry | Medium | High | Define precedence in `ARCHITECTURE.md`; conditional state transitions in a transaction |
| R4 | Scope creep (refunds, seat maps, real gateway) | High | Medium | Non-goals are explicit; stretch items only after MVP milestones pass |
| R5 | Swaggo struggles with generic response types | Medium | Low | Test early in milestone 2; fall back to concrete wrapper types for docs if needed |
| R6 | Load test results differ between laptops | Medium | Low | Define correctness (oversell) as hard pass/fail; treat latency numbers as targets, not gates |
| R7 | Goroutine leaks from workers | Medium | Medium | Context-driven shutdown; leak check in tests |
| R8 | Project too large to finish | Medium | High | Milestones deliver working slices; MVP is usable after milestone 3 |

---

## 14. Decisions log

Defaults below were chosen to keep scope finishable. Change any of them before `FEATURES.md` is written.

| ID | Decision | Default chosen | Alternatives | Why this default |
|---|---|---|---|---|
| D1 | Payment | Simulated gateway plus signed webhook mini-service | Real gateway sandbox (e.g. Midtrans/Xendit) | Keeps focus on concurrency and `net/http`/httprouter practice |
| D2 | Hold duration | 10 minutes, configurable via Viper | 5, 15, 30 minutes | Typical for ticketing; configurable anyway |
| D3 | Inventory model | Quota per category (no seat numbers) | Numbered seats | Seat maps add a large amount of scope without new Go concepts |
| D4 | Ticket limit | 4 per user per event | Unlimited, 2, 6 | Realistic anti-scalping rule and a good business rule to test |
| D5 | Refunds | Out of scope; cancel allowed only before payment | Full or partial refunds | Refund flow is a separate state machine |
| D6 | Organizer onboarding | Customer can request organizer role; admin approves (or a seed script assigns it) | Self-serve organizer signup | Simple role model; seed script is enough for MVP |
| D7 | Auth tokens | Access JWT only (15 min) | Access + refresh tokens | Refresh tokens are a stretch goal |
| D8 | Cache strategy | Cache-aside with explicit invalidation on write, short TTL as a safety net | Write-through | Easiest to reason about and test |
| D9 | Stock source of truth | Redis atomic counter for speed; Postgres transaction for order truth | DB row locks only | Demonstrates Redis in a meaningful way; reconcilable |
| D10 | Docs location | `specs/` for markdown; swag output in `docs/` | Single folder | Avoids swag overwriting markdown files |

---

## 15. Milestone outline

Detailed issues are written in `TASKS.md`.

| Milestone | Outcome |
|---|---|
| M1 Foundation | Config, logging, DB and Redis connections, embedded migrations, health check, graceful shutdown |
| M2 Auth and events | JWT, validation, event and category CRUD, pagination, generic responses, Redis cache, Scalar docs |
| M3 Booking core | Atomic reservation, holds, transactional confirmation |
| M4 Concurrency | Expiry sweeper, notification worker pool, oversell load test |
| M5 Webhook and reports | `net/http` + httprouter webhook service, raw SQL reports, streaming export |
| M6 Hardening | Test coverage, rate limiting, Dockerfile and Compose, docs consistency check |

---

## 16. Glossary

| Term | Meaning |
|---|---|
| **Event** | A concert or show with a date, venue and one or more ticket categories |
| **Ticket category** | A priced group of tickets within an event (e.g. VIP, Regular) with its own quota |
| **Quota** | Total number of tickets available in a category |
| **Hold / reservation** | Temporary claim on tickets until payment deadline |
| **Booking** | A customer's order for one or more tickets in one event |
| **Sweeper** | Background job that expires unpaid holds and restores stock |
| **Idempotency** | Repeating the same request has the same effect as doing it once |
| **Oversell** | Selling more tickets than the quota allows |
| **Source of truth** | The store whose data wins when two stores disagree (Postgres here) |

---

## 17. Resolved product questions

1. Reports contain aggregates only. Exports exclude personal data for every role (D26).
2. Sold-out categories remain visible with zero availability (BR-23).
3. Each category has its own sale window (BR-24).

[Feature traceability across the seven specs](TASKS.md#feature-traceability)
