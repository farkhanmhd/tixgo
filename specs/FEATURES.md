# TixGo: Features Specification

| | |
|---|---|
| **Project** | TixGo, a flash-sale event ticketing REST API |
| **Status** | Draft v0.1 (PRD decisions D1 to D10 locked) |
| **Date** | 2026-12-19 |
| **Inputs** | `PRD.md` |
| **Feeds** | `ARCHITECTURE.md`, `DATA_MODEL.md`, `API_SPEC.md`, `TESTING.md`, `TASKS.md` |

This document defines **what** each feature does and how to know it is done. It does not define table columns (`DATA_MODEL.md`), URL paths and payloads (`API_SPEC.md`) or internal design (`ARCHITECTURE.md`). HTTP status classes are mentioned only where they make a criterion testable; the final codes live in `API_SPEC.md`.

---

## 1. Conventions

### 1.1 IDs

| Prefix | Meaning | Example |
|---|---|---|
| `F-<MODULE>-NN` | Feature | `F-BOOK-01` |
| `AC-n` | Acceptance criterion inside a feature | `F-BOOK-01 AC-3` |
| `BR-NN` | Business rule (PRD defines BR-01 to BR-10, this doc adds BR-11 onward) | `BR-13` |
| `US-*` | User story from the PRD | `US-C-04` |

Modules: `AUTH`, `EVT` (events), `CAT` (ticket categories), `BOOK`, `PAY`, `NOTIF`, `RPT` (reports), `PLT` (platform), `DOC`.

### 1.2 Priority

**M** = Must (MVP is not done without it), **S** = Should (planned, can slip), **C** = Could (only if time remains).

### 1.3 Roles

| Role | Description |
|---|---|
| `anonymous` | No token |
| `customer` | Default role after registration |
| `organizer` | Customer upgraded by admin approval (D6) or seed |
| `admin` | Seeded from config |
| `system` | Background workers and the webhook service |

An `organizer` and an `admin` can also do everything a `customer` can, except where a rule says otherwise.

### 1.4 State models

**Event:** `draft` to `published` and back to `draft` (unpublish); `taken_down` is set by an admin and is terminal for the MVP.

**Booking** (refines the PRD diagram, see decision D11):

```
held ──initiate payment──▶ payment_pending ──gateway success──▶ confirmed
 │                              │
 │                              └──gateway failed──▶ held (retry allowed until deadline)
 ├──customer cancels──▶ cancelled
 └──deadline passes──▶ expired        (payment_pending expires after deadline + grace, D12)
```

**Payment:** `created` to `succeeded` or `failed`; `orphaned` when a success arrives for a booking that can no longer be confirmed (D13).

**Organizer request:** `pending` to `approved` or `rejected`.

### 1.5 Global validation limits

| Field | Rule |
|---|---|
| name | 2 to 100 characters, trimmed |
| email | valid format, max 254 characters, trimmed, compared case-insensitively |
| password | 8 to 72 bytes (72 is the bcrypt limit) |
| event title | 3 to 120 characters |
| event description | max 5,000 characters |
| ticket price | integer minor units, greater than 0 (free tickets are out of scope) |
| category quota | 1 to 100,000 |
| quantity per line item | 1 to 4 |
| pagination | `page` starts at 1; `page_size` default 20, max 100 |

---

### Feature ownership

Feature IDs describe capabilities. [Architecture §3](ARCHITECTURE.md#31-ownership-and-public-contracts) assigns AUTH to accounts, EVT and CAT to events, BOOK to bookings, PAY to payments, NOTIF to notifications and RPT to reports. PLT and DOC are platform responsibilities. F-PAY-06 runs in the simulator. F-PAY-02 spans the simulator receiver and the payments callback. Preserve the same acceptance criteria across these boundaries.

## 2. Business rules catalog

### 2.1 From the PRD

| ID | Rule |
|---|---|
| BR-01 | Available stock of a category is never negative and never exceeds its quota. |
| BR-02 | A reservation holds stock for 10 minutes (configurable). |
| BR-03 | A customer may hold or buy at most 4 tickets per event in total. |
| BR-04 | Only published events with an open sales window can be booked. |
| BR-05 | Expire and release unpaid holds at the sweep deadline. This is the original deadline for held bookings and includes the configurable two-minute grace for pending payment (D12, D17). |
| BR-06 | A booking is confirmed only by a verified payment callback, exactly once. |
| BR-07 | Quota cannot be reduced below (sold + currently held). |
| BR-08 | Prices are snapshotted at reservation time. |
| BR-09 | Money is stored as integer minor units, never floats. |
| BR-10 | Only the owning organizer (or an admin) can modify an event and its categories. |

### 2.2 Added in this document

| ID | Rule |
|---|---|
| BR-11 | A booking has 1 or more line items, all for categories of one event; total quantity across items is 1 to 4. |
| BR-12 | Reservation is all-or-nothing: if any line item cannot be satisfied, nothing is held. |
| BR-13 | Tickets counting toward the BR-03 limit are those in bookings with status `held`, `payment_pending` or `confirmed`. `cancelled` and `expired` do not count. |
| BR-14 | Booking requires the category's sale window to be open now and the event not to have started. |
| BR-15 | Unpublishing or taking down an event blocks new reservations but does not invalidate existing `held`, `payment_pending` or `confirmed` bookings (refunds are out of scope, D5). |
| BR-16 | An event that has ever had a booking cannot be deleted. A draft event with no bookings can be soft-deleted. |
| BR-17 | Hold deadline = reservation time + hold TTL. A booking in `payment_pending` gets an extra grace period before expiry (D12). |
| BR-18 | Payment amount must equal the booking total snapshot. A mismatch is rejected and flagged. |
| BR-19 | Webhook events are deduplicated by the provider event ID. Processing the same event twice has no extra effect. |
| BR-20 | A payment success that arrives after the booking expired never confirms it. It is recorded as `orphaned` and flagged for the admin (D13). |
| BR-21 | Emails are unique (case-insensitive). Passwords are stored only as bcrypt hashes. |
| BR-22 | Booking detail is owner-only. Organizers can report on and export their own events. Admins have cross-event reporting and export access. Reports are aggregate and exports exclude personal data (D26). |
| BR-23 | Sold-out categories stay visible with availability 0. |
| BR-24 | Sale windows are per category. `sale_ends_at` must not be later than the event start. |
| BR-25 | The organizer role is granted only by admin approval or the seed. A pending request leaves the user a customer. |
| BR-26 | Reserve limits apply per user. Auth and other route limits apply per IP (API §1.10). A limited response tells the client when to retry. |
| BR-27 | All timestamps are stored and transmitted in UTC. |

---

## 3. Feature specifications

Each feature lists priority, role, stories, rules, repo topics, a description, acceptance criteria (Given/When/Then) and edge cases.

---

### Module AUTH: Authentication and users

#### F-AUTH-01 Register account
**Priority:** M | **Role:** anonymous | **Stories:** US-C-01 | **Rules:** BR-21 | **Repo:** `13-go-validation`, `1-basic`, `16-gorm`

Create a customer account with name, email and password.

- **AC-1** Given valid, unused details, when the person registers, then an account with role `customer` is created and the response contains the user without any password data.
- **AC-2** Given an email that already exists in any letter case, when registering, then it is rejected as a conflict and no second account is created.
- **AC-3** Given invalid fields (bad email, short password, empty name), when registering, then a validation error lists every failing field in one response.
- **AC-4** Given a stored account, then only a bcrypt hash of the password exists in the database.

**Edge cases:** leading or trailing spaces in email; password over 72 bytes is rejected instead of silently truncated; two simultaneous registrations with the same email result in exactly one account (database uniqueness, not only an application check).

#### F-AUTH-02 Login
**Priority:** M | **Role:** anonymous | **Stories:** US-C-01 | **Rules:** BR-21, BR-26 | **Repo:** `15-go-fiber`, `14-go-viper`

Exchange email and password for a signed JWT access token (15 minutes, D7) that carries user ID and role.

- **AC-1** Given correct credentials, when logging in, then a token and its expiry time are returned.
- **AC-2** Given a wrong password or unknown email, when logging in, then the same generic unauthorized message is returned in both cases.
- **AC-3** Given repeated failed attempts above the limit, when logging in again, then the request is rejected as rate limited with retry information.

**Edge cases:** unknown-email requests should cost about the same time as wrong-password requests (always run a hash comparison) so response time does not reveal which emails exist; token secret and lifetime come from config.

#### F-AUTH-03 View and update own profile
**Priority:** S | **Role:** any authenticated | **Stories:** US-C-01 | **Repo:** `13-go-validation`

- **AC-1** Given a valid token, when requesting the profile, then the caller's own data includes the latest organizer_request or null (D24).
- **AC-2** Given a valid name, when updating, then the name changes and the updated profile is returned.
- **AC-3** Given an attempt to change email or role through this feature, then the fields are rejected, never applied.

#### F-AUTH-04 Role-based access control
**Priority:** M | **Role:** all | **Stories:** all protected stories | **Rules:** BR-10, BR-22 | **Repo:** `15-go-fiber`, `4-context`

A reusable guard that authenticates the token and checks the role.

- **AC-1** Given no, malformed, expired or wrongly signed token, when calling a protected feature, then the response is unauthorized.
- **AC-2** Given a valid token with an insufficient role, then the response is forbidden.
- **AC-3** Given a valid token, then the user ID and role are available to downstream handlers through the request context, never through client-supplied fields.

**Edge cases:** a role change takes effect only at the next login because there are no refresh tokens (D7); a maximum staleness of 15 minutes is accepted and documented.

#### F-AUTH-05 Request organizer role
**Priority:** S | **Role:** customer | **Stories:** US-O-01 (prerequisite) | **Rules:** BR-25

- **AC-1** Given a customer with no open request, when submitting an organizer name and short reason, then a `pending` request is created.
- **AC-2** Given a customer who already has a `pending` request, then a second request is rejected as a conflict.
- **AC-3** Given a user who is already an organizer, then the request is rejected as a conflict.

#### F-AUTH-06 Review organizer requests
**Priority:** S | **Role:** admin | **Stories:** US-O-01 (prerequisite) | **Rules:** BR-25

- **AC-1** Given pending requests, when an admin lists them, then they are returned with pagination and newest first.
- **AC-2** Given a pending request, when approved, then its status becomes `approved` and the user's role becomes `organizer`.
- **AC-3** Given a pending request, when rejected without a reason, then validation fails; with a reason, the status becomes `rejected` and the role is unchanged.
- **AC-4** Given a request that is not `pending`, when reviewed again, then it is rejected as a conflict.

#### F-AUTH-07 Seed admin account
**Priority:** M | **Role:** system | **Stories:** US-A-01 to US-A-03 (prerequisite) | **Repo:** `6-embed`, `14-go-viper`

- **AC-1** Given admin credentials in configuration and no such admin yet, when the app starts, then the admin account is created.
- **AC-2** Given the admin already exists, when the app starts again, then nothing is duplicated or overwritten.
- **AC-3** Given missing admin credentials in a production config, then startup fails with a clear message instead of using a default password.

---

### Module EVT: Events

#### F-EVT-01 Create event
**Priority:** M | **Role:** organizer, admin | **Stories:** US-O-01 | **Rules:** BR-10 | **Repo:** `13-go-validation`, `16-gorm`, `12-generics`

- **AC-1** Given valid title, description, venue, city, start and end time, when an organizer creates an event, then it is saved in `draft` status and owned by that organizer.
- **AC-2** Given a start time in the past or an end time not after the start, then validation fails with field-level errors.
- **AC-3** Given a customer token, then the request is forbidden.

#### F-EVT-02 Update event
**Priority:** M | **Role:** owning organizer, admin | **Stories:** US-O-01 | **Rules:** BR-10, BR-24

- **AC-1** Given the owner and valid changes, when updating, then the event is changed and its cached copies are invalidated.
- **AC-2** Given another organizer, then the response is forbidden (or not found, decided in `API_SPEC.md`).
- **AC-3** Given a new start time earlier than any category's `sale_ends_at`, then the update is rejected so BR-24 still holds.
- **AC-4** Given a published event with bookings, when changing the start time, then the change is allowed only if still in the future and is flagged in the log (customer notification is out of scope).

#### F-EVT-03 Publish and unpublish event
**Priority:** M | **Role:** owning organizer, admin | **Stories:** US-O-03 | **Rules:** BR-04, BR-15

- **AC-1** Given a draft event with at least one category, when published, then its status is `published` and it appears in public listings.
- **AC-2** Given a draft event with no categories, when published, then the request is rejected as invalid.
- **AC-3** Given a published event, when unpublished, then it disappears from public listings, new reservations are rejected, and existing bookings are unaffected (BR-15).
- **AC-4** Given a `taken_down` event, when an organizer tries to publish, then it is forbidden.

#### F-EVT-04 Public event listing
**Priority:** M | **Role:** anonymous | **Stories:** US-C-02 | **Rules:** BR-23 | **Repo:** `10-rest-api`, `12-generics`, `17-redis`

- **AC-1** Given published, not-yet-ended events, when listing, then only those are returned, 20 per page by default, with total count and page metadata.
- **AC-2** Given a text query, city or date range, then results are filtered accordingly; unknown sort values are rejected with a validation error.
- **AC-3** Given repeated identical requests, then the second and later responses are served from cache (observable in logs and a benchmark).
- **AC-4** Given an event or category write, then the affected cached lists are invalidated, and a safety TTL (about 60 seconds) bounds any staleness (D8).
- **AC-5** Each item shows a "from price" and a `sold_out` flag; list availability may be stale by up to the safety TTL.

**Edge cases:** page beyond the last page returns an empty list, not an error; `page_size` above 100 is capped or rejected consistently; ended events never appear.

#### F-EVT-05 Public event detail
**Priority:** M | **Role:** anonymous | **Stories:** US-C-03 | **Rules:** BR-23 | **Repo:** `17-redis`, `9-json`, `4-context`

- **AC-1** Given a published event, when requested, then event data and all categories with price, quota, sale window and live availability are returned.
- **AC-2** Given static event data, then it is cached; availability is always read live and merged in, so it is never staler than a few hundred milliseconds.
- **AC-3** Given a draft, unpublished or taken-down event, when requested by anyone other than its owner or an admin, then the response is not found.
- **AC-4** Given a sold-out category, then it is returned with availability 0 and a `sold_out` indicator (BR-23).

#### F-EVT-06 Organizer's event list
**Priority:** S | **Role:** organizer | **Stories:** US-O-01 | **Repo:** `16-gorm`, `12-generics`

- **AC-1** Given an organizer, when listing, then only their own events in any status (except soft-deleted) are returned with pagination.
- **AC-2** Given an admin, then all events are listed and can be filtered by status.

#### F-EVT-07 Delete draft event
**Priority:** S | **Role:** owning organizer, admin | **Rules:** BR-16 | **Repo:** `16-gorm`

- **AC-1** Given a draft event that never had bookings, when deleted, then it is soft-deleted and disappears from all lists.
- **AC-2** Given an event that ever had a booking, when deleting, then the request is rejected as a conflict.

#### F-EVT-08 Admin takedown
**Priority:** C | **Role:** admin | **Stories:** US-A-03 | **Rules:** BR-15

- **AC-1** Given a published event, when an admin takes it down with a reason, then status becomes `taken_down`, it leaves public listings, and new reservations are blocked.
- **AC-2** Given existing bookings, then they stay valid; no refunds are issued (D5) and the reason is recorded in the log.

---

### Module CAT: Ticket categories

#### F-CAT-01 Create category
**Priority:** M | **Role:** owning organizer, admin | **Stories:** US-O-02 | **Rules:** BR-09, BR-24 | **Repo:** `13-go-validation`, `16-gorm`, `17-redis`

- **AC-1** Given valid name, price, quota and sale window, when created, then the category is saved and its Redis stock counter is initialized to the quota.
- **AC-2** Given a duplicate name within the same event, then the request is rejected as a conflict.
- **AC-3** Given `sale_ends_at` after the event start, or `sale_starts_at` not before `sale_ends_at`, then validation fails.
- **AC-4** Given a price that is not a positive integer, then validation fails.

#### F-CAT-02 Update category
**Priority:** M | **Role:** owning organizer, admin | **Stories:** US-O-02, US-O-05 | **Rules:** BR-07, BR-08, BR-01 | **Repo:** `16-gorm`, `17-redis`, `3-goroutine`

- **AC-1** Given a quota reduction that is still at least (sold + held), when updated, then the quota changes and the live availability is adjusted atomically.
- **AC-2** Given a quota reduction below (sold + held), then it is rejected as a conflict and nothing changes (BR-07).
- **AC-3** Given a quota increase, then availability grows by the difference without disturbing concurrent reservations.
- **AC-4** Given a price change, then new reservations use the new price while existing bookings keep their snapshot (BR-08).
- **AC-5** Given a concurrent reservation during a quota change, then the invariant of BR-01 still holds.

#### F-CAT-03 Delete category
**Priority:** S | **Role:** owning organizer, admin | **Rules:** BR-16

- **AC-1** Given a category with no bookings, when deleted, then it is removed and its counter is cleaned up.
- **AC-2** Given a category referenced by any booking, then deletion is rejected as a conflict.
- **AC-3** Given the last category of a published event, then deletion is rejected (a published event must keep at least one category).

#### F-CAT-04 Live availability
**Priority:** M | **Role:** anonymous | **Stories:** US-C-03, US-C-05 | **Rules:** BR-01, BR-23 | **Repo:** `17-redis`, `12-generics`

Availability = quota minus sold minus currently held, read from the stock counter.

- **AC-1** Given any moment during a sale, then availability is never negative and never above quota.
- **AC-2** Given a hold that expired and was released, then availability increases accordingly within the NFR-04 window.
- **AC-3** Given a Redis counter that is missing (restart), then it is rebuilt from the database before serving, never reported as zero or as full quota by default (see F-BOOK-09).
- **AC-4** Given a public event, both detail and the dedicated availability route return live counts without caching counts (D28). Use PostgreSQL during Redis outages.

---

### Module BOOK: Booking

#### F-BOOK-01 Reserve tickets
**Priority:** M | **Role:** customer (any authenticated) | **Stories:** US-C-04, US-C-05 | **Rules:** BR-01 to BR-04, BR-08, BR-11 to BR-14, BR-17 | **Repo:** `16-gorm`, `17-redis`, `4-context`, `go-ecommerce-cart`

Create a booking with one or more line items and place a time-limited hold.

- **AC-1** Given an open sale and enough stock, when reserving, then a `held` booking is returned with line items, price snapshots, total, `expires_at` and the server time.
- **AC-2** Given stock for only some line items, when reserving, then nothing is held and the response names the unavailable category (BR-12).
- **AC-3** Given 1,000 concurrent reservations for 500 tickets of one category, then exactly 500 succeed and 500 are rejected as sold out, with zero oversell (BR-01).
- **AC-4** Given an event that is not published, a closed sale window, or an event that already started, then the reservation is rejected (BR-04, BR-14).
- **AC-5** Given a total of more than 4 tickets (including existing active bookings for that event), then it is rejected with a message stating how many the user can still book (BR-03, BR-13).
- **AC-6** Given a request cancelled by the client mid-way (context cancelled), then no stock stays held and no booking is left half-created.
- **AC-7** Given invalid input (quantity 0, unknown category, categories from different events), then a validation error is returned.

**Edge cases:** the same user sending two reservations at the same instant must not exceed 4 in total; a category deleted while a request is in flight; Redis available but database failure after the counter was decremented must release the counter; the response time and the deadline are given in UTC (BR-27).

#### F-BOOK-02 Per-user ticket limit
**Priority:** M | **Role:** system | **Stories:** US-C-04 | **Rules:** BR-03, BR-13 | **Repo:** `17-redis`, `2-unit-test`

- **AC-1** Given a user with 3 active tickets in an event, when reserving 2 more, then it is rejected; when reserving 1, it succeeds.
- **AC-2** Given a user whose earlier booking expired or was cancelled, then those tickets no longer count.
- **AC-3** Given two parallel requests from one user that together exceed 4, then at most one succeeds.

#### F-BOOK-03 Hold deadline information
**Priority:** M | **Role:** customer | **Stories:** US-C-04 | **Rules:** BR-02, BR-17, BR-27 | **Repo:** `9-json`, `4-context`

- **AC-1** Given a held booking, when fetched, then `expires_at` and remaining seconds are present.
- **AC-2** Given a configured TTL, then new holds use it without code changes (Viper).

#### F-BOOK-04 Sold-out response
**Priority:** M | **Role:** customer | **Stories:** US-C-05 | **Rules:** BR-01, BR-23 | **Repo:** `10-rest-api`, `1-basic`

- **AC-1** Given zero availability, when reserving, then a clear sold-out error with a stable error code is returned quickly, without touching the database transaction path where avoidable.
- **AC-2** Given the sold-out response, then it does not create any booking record.

#### F-BOOK-05 Cancel an unpaid booking
**Priority:** S | **Role:** booking owner | **Stories:** US-C-07 | **Rules:** BR-05, BR-13, D5 | **Repo:** `16-gorm`, `17-redis`

- **AC-1** Given a `held` booking, when the owner cancels, then it becomes `cancelled` and stock is returned immediately.
- **AC-2** Given a `payment_pending` or `confirmed` booking, then cancellation is rejected as a conflict (refunds out of scope).
- **AC-3** Given someone else's booking, then the response is forbidden or not found.
- **AC-4** Given a repeated cancel request, then the result is the same as the first and stock is not returned twice.

#### F-BOOK-06 Expire unpaid bookings
**Priority:** M | **Role:** system | **Stories:** US-S-01 | **Rules:** BR-05, BR-17 | **Repo:** `3-goroutine`, `4-context`, `16-gorm`, `17-redis`

A background sweeper finds overdue bookings and releases stock.

- **AC-1** Given a `held` booking past its deadline, then it becomes `expired` and its stock is released within 5 seconds (NFR-04).
- **AC-2** Given a `payment_pending` booking, then it is expired only after deadline plus grace (D12).
- **AC-3** Given several app instances or a sweeper that runs twice on the same booking, then stock is released exactly once.
- **AC-4** Given a shutdown signal, then the sweeper finishes its current batch and stops without goroutine leaks.
- **AC-5** Given a booking that is paid at the same moment it expires, then exactly one outcome wins and stock stays consistent (exact precedence defined in `ARCHITECTURE.md`).

#### F-BOOK-07 My bookings
**Priority:** M | **Role:** customer | **Stories:** US-C-08 | **Rules:** BR-22 | **Repo:** `10-rest-api`, `12-generics`, `16-gorm`

- **AC-1** Given a customer, when listing, then only their own bookings are returned, newest first, with pagination and optional status filter.
- **AC-2** Given a booking ID of another user, when fetching detail, then it is not returned.
- **AC-3** Given a booking detail, then line items, price snapshots, total, status history timestamps and, for `held`, the deadline are included.

#### F-BOOK-08 Idempotent reserve
**Priority:** S | **Role:** customer | **Stories:** US-C-04 | **Repo:** `17-redis`, `15-go-fiber`

- **AC-1** Given the same key and body, replay a completed reservation without a new hold. Reject an in-progress duplicate with IDEMPOTENT_REQUEST_IN_PROGRESS.
- **AC-2** Given the same key with a different body, then it is rejected as a conflict.
- **AC-3** Given a key older than its retention window (24 hours), then it is treated as new.

#### F-BOOK-09 Stock reconciliation and rebuild
**Priority:** S | **Role:** system | **Rules:** BR-01 | **Repo:** `3-goroutine`, `17-redis`, `5-database`

Addresses risks R1 and R2: Redis and Postgres can disagree.

- **AC-1** Given an empty Redis at startup, then counters are rebuilt from the database (quota minus confirmed, payment-pending and active held bookings) before the app accepts reservations.
- **AC-2** Given a periodic reconciliation run, then a mismatch for an open sale observed twice at least 30 seconds apart is corrected and logged with both values.
- **AC-3** Given a rebuild in progress, then reservations are rejected as temporarily unavailable rather than served from missing counters.

---

### Module PAY: Payment (simulated, D1)

The mock gateway and the webhook receiver live in the separate `net/http` + httprouter mini-service.

#### F-PAY-01 Initiate payment
**Priority:** M | **Role:** booking owner | **Stories:** US-C-06 | **Rules:** BR-06, BR-08, BR-17, BR-18 | **Repo:** `10-rest-api`, `7-web`, `4-context`

- **AC-1** Given a `held` booking before its deadline, when payment is initiated, then a payment record in `created` status is made with the booking total, the booking moves to `payment_pending`, and payment instructions are returned.
- **AC-2** Given an expired, cancelled or confirmed booking, then initiation is rejected as a conflict.
- **AC-3** Given a booking that already has a pending payment, then return the existing payment. Reuse the gateway key for retries of the same attempt. After a recorded failure increment the attempt number and use a new key (D18).
- **AC-4** Given the gateway call times out, then the booking remains `held` and the customer can retry; the timeout is bounded by the request context.

#### F-PAY-02 Receive and verify webhook
**Priority:** M | **Role:** system | **Stories:** US-S-02 | **Rules:** BR-19 | **Repo:** `7-web`, `8-httprouter`, `9-json`, `11-logging`

- **AC-1** Given a callback with a valid signature and a timestamp within 5 minutes, then it is accepted and forwarded to the main API with a service credential.
- **AC-2** Given an invalid or missing signature, then it is rejected as unauthorized and nothing is forwarded.
- **AC-3** Given an old timestamp (replay), then it is rejected.
- **AC-4** Given an unknown provider in the route, then it is rejected as not found.
- **AC-5** Given the original payload, then it is preserved unmodified for later inspection (raw JSON).

#### F-PAY-03 Idempotent payment confirmation
**Priority:** M | **Role:** system | **Stories:** US-S-02 | **Rules:** BR-06, BR-18, BR-19 | **Repo:** `16-gorm`, `5-database`, `4-context`

- **AC-1** Given a success callback for the current open attempt of a `payment_pending` booking with a matching amount, then within one database transaction the payment becomes `succeeded` and the booking becomes `confirmed`.
- **AC-2** Given the same callback delivered twice or concurrently, then the booking is confirmed once and the second call returns success with no side effects.
- **AC-3** Given an amount that differs from the booking total, then it is rejected, the booking is unchanged and the case is flagged (BR-18).
- **AC-4** Given a confirmation, then a notification job is queued only after the transaction commits.

#### F-PAY-04 Payment failure handling
**Priority:** S | **Role:** system | **Rules:** BR-17

- **AC-1** Given a failure callback for the current open attempt of a `payment_pending` booking, then the payment becomes `failed` and the booking returns to `held`.
- **AC-2** Given a booking back in `held`, then the customer can initiate payment again until the original deadline.
- **AC-3** Given a failure callback for a booking that is already confirmed, then it is ignored and logged.

#### F-PAY-05 Orphaned payment handling
**Priority:** S | **Role:** system, admin | **Rules:** BR-20 | **Repo:** `11-logging`, `16-gorm`

- **AC-1** Given a success callback for an `expired` or `cancelled` booking, then the booking is not confirmed and stock is not re-taken.
- **AC-2** Given such a case, then the payment is stored as `orphaned` with the reason and a warning-level log is written.
- **AC-3** Given orphaned payments, when an admin lists them, then they are returned with booking and customer reference (manual refund handling is outside the product, D5).

#### F-PAY-06 Mock gateway simulator
**Priority:** M | **Role:** developer / tester | **Rules:** D1 | **Repo:** `7-web`, `8-httprouter`, `3-goroutine`

- **AC-1** Given a created payment, when the simulator is told to succeed, fail, or delay N seconds then succeed, then a signed webhook is sent after the delay.
- **AC-2** Given the simulator is told to send the same event twice, then two identical deliveries are sent (to test idempotency).
- **AC-3** Given a production configuration, then the simulator endpoints are disabled.

---

### Module NOTIF: Notifications

#### F-NOTIF-01 Booking confirmed email
**Priority:** S | **Role:** system | **Stories:** US-C-09 | **Repo:** `3-goroutine`, `6-embed`, `11-logging`

- **AC-1** Given a confirmed booking, then an email job is queued and a worker renders an embedded template with event, tickets and total.
- **AC-2** Given the fake sender, then "sending" produces a structured log entry containing recipient, type and booking ID, and never the full email body.
- **AC-3** Given the queue is busy, then the booking API response time is not affected (fully asynchronous).

#### F-NOTIF-02 Hold expiring soon email
**Priority:** S | **Role:** system | **Stories:** US-C-09 | **Rules:** BR-02

- **AC-1** Given a `held` booking 2 minutes from its deadline, then one reminder is sent.
- **AC-2** Given a booking that was paid or cancelled before the reminder time, then no reminder is sent.
- **AC-3** Given the reminder was already sent, then it is never sent twice.

#### F-NOTIF-03 Retry and failure log
**Priority:** S | **Role:** system | **Repo:** `3-goroutine`, `4-context`, `11-logging`

- **AC-1** Given a failing send, then it is retried up to 3 times with growing delays.
- **AC-2** Given all retries fail, then the job is recorded as failed with the last error and no further attempts happen.
- **AC-3** Given shutdown, then queued jobs are drained or persisted within the shutdown window.

---

### Module RPT: Reports

#### F-RPT-01 Organizer sales summary
**Priority:** S | **Role:** owning organizer, admin | **Stories:** US-O-04 | **Rules:** BR-22 | **Repo:** `5-database`, `4-context`, `9-json`

- **AC-1** Given an event, when requested, then per category it shows quota, sold, currently held, available and gross revenue, plus a daily sold series for an optional date range.
- **AC-2** Given an organizer who does not own the event, then the response is forbidden or not found.
- **AC-3** Given the report, then no customer personal data appears (aggregates only, D26).
- **AC-4** Given a query exceeding the timeout (default 10 seconds), then it is cancelled and a timeout error is returned.

#### F-RPT-02 Platform revenue report
**Priority:** S | **Role:** admin | **Stories:** US-A-01 | **Repo:** `5-database`, `3-goroutine`, `12-generics`

- **AC-1** Given a date range, then revenue and ticket counts per day are returned, plus the top events by revenue and booking counts by status.
- **AC-2** Given several independent aggregates, then they are computed in parallel and the result is identical to computing them one by one.
- **AC-3** Given one aggregate failing, then the whole response fails clearly instead of returning partial data silently.

#### F-RPT-03 Streaming export
**Priority:** S | **Role:** admin, owning organizer (own events) | **Stories:** US-A-02 | **Repo:** `9-json`, `5-database`, `4-context`

- **AC-1** Given a large dataset, when exporting as CSV or JSON, then rows are streamed so memory use stays flat regardless of size.
- **AC-2** Given a client that disconnects mid-export, then the database query is cancelled.
- **AC-3** Given a date range and event filter, then only matching rows are exported.
- **AC-4** Given any role allowed to export, no personal data is returned. Organizers see only their events (D26).

---

### Module PLT: Platform

#### F-PLT-01 Health and readiness
**Priority:** M | **Role:** anonymous | **Stories:** US-S-03 | **Repo:** `15-go-fiber`, `4-context`

- **AC-1** Given a running process, then a liveness check answers without touching dependencies.
- **AC-2** Given a readiness check, then it reports success only if PostgreSQL and Redis both respond within a short timeout.
- **AC-3** Given shutdown has started, then readiness reports not ready so traffic stops before connections close.

#### F-PLT-02 Configuration
**Priority:** M | **Role:** system | **Repo:** `14-go-viper`

- **AC-1** Given a config file and environment variables, then environment variables win.
- **AC-2** Given a missing required value (database URL, JWT secret, webhook secret), then startup fails with a message naming the missing key.
- **AC-3** Given the hold TTL, grace period, rate limits, cache TTL and sweeper interval, then all are configurable without code changes.
- **AC-4** Given the log output, then secrets are never printed.

#### F-PLT-03 Structured logging with request ID
**Priority:** M | **Role:** system | **Repo:** `11-logging`, `4-context`

- **AC-1** Given any request, then a request ID is generated or accepted from a header, returned in the response and present on every log line produced for that request.
- **AC-2** Given the log format, then it is JSON with level, time, request ID, route, status and duration; level is configurable per environment.
- **AC-3** Given background jobs, then each job run carries its own correlation ID.
- **AC-4** Given sensitive fields (passwords, tokens, signatures), then they are never logged.

#### F-PLT-04 Graceful shutdown
**Priority:** M | **Role:** system | **Stories:** US-S-03 | **Rules:** NFR-05 | **Repo:** `4-context`, `3-goroutine`

- **AC-1** Given a termination signal, then the server stops accepting new connections, finishes in-flight requests and closes within 15 seconds.
- **AC-2** Given background workers, then they receive cancellation, finish current work and exit; a goroutine leak check passes in tests.
- **AC-3** Given the shutdown completes, then database and Redis connections are closed after workers finish, not before.

#### F-PLT-05 Rate limiting
**Priority:** S | **Role:** all | **Rules:** BR-26 | **Repo:** `15-go-fiber`, `17-redis`

Default limits (configurable): auth endpoints 10 per minute per IP; reserve 5 per 10 seconds per user; everything else 100 per minute per IP.

- **AC-1** Given a client over the limit, then it receives a rate-limited response with retry timing.
- **AC-2** Given multiple app instances, then limits are shared through Redis and not tracked in process memory.
- **AC-3** Given Redis is unavailable, then the system follows a documented fail-open or fail-closed policy per endpoint (decided in `ARCHITECTURE.md`; reserve should fail closed).

#### F-PLT-06 Consistent errors and validation output
**Priority:** M | **Role:** all | **Repo:** `1-basic`, `13-go-validation`, `10-rest-api`, `15-go-fiber`

- **AC-1** Given any failure, then the response has one consistent shape: a stable machine code, a human message, and field errors where relevant.
- **AC-2** Given an unexpected panic or internal error, then the client sees a generic message plus the request ID, and details appear only in logs.
- **AC-3** Given domain errors (sold out, limit exceeded, conflict), then each maps to exactly one documented code and status.

#### F-PLT-07 Embedded migrations and seed data
**Priority:** M | **Role:** system | **Repo:** `6-embed`, `16-gorm`, `5-database`

- **AC-1** Given a fresh database, when the app or migrate command runs, then all migrations apply in order from files embedded in the binary.
- **AC-2** Given migrations already applied, then re-running does nothing.
- **AC-3** Given the development seed command, then sample events, categories and users are created without duplicates.

#### F-PLT-08 Response envelope and pagination helpers
**Priority:** M | **Role:** all | **Repo:** `12-generics`, `9-json`, `10-rest-api`

- **AC-1** Given any successful response, then it uses one typed envelope; lists use one typed pagination structure with page, size, total and total pages.
- **AC-2** Given money and status values, then they serialize consistently (integer minor units, stable string enums) through custom JSON marshaling.
- **AC-3** Given the generic helpers, then the same code serves events, bookings and reports with different item types.

---

### Module DOC: API documentation

#### F-DOC-01 Interactive API reference
**Priority:** M | **Role:** developer | **Stories:** G4 | **Repo:** `15-go-fiber`

- **AC-1** Given the app running in a non-production environment, then the Scalar reference is reachable and lists every public route grouped by tag.
- **AC-2** Given each route, then at least one success response and all documented error responses are shown with examples.
- **AC-3** Given the JWT security scheme, then a tester can authorize once and call protected routes from the reference.
- **AC-4** Given the generic response envelope, then its schemas render readably (otherwise concrete wrapper types are used for docs only, risk R5).

#### F-DOC-02 Environment gating
**Priority:** S | **Role:** system | **Repo:** `14-go-viper`

- **AC-1** Given a production config, then the reference is disabled unless explicitly enabled.

#### F-DOC-03 Docs drift check
**Priority:** S | **Role:** developer | **Stories:** NFR-13

- **AC-1** Given a change to a handler annotation without regenerating docs, then a check in CI fails.
- **AC-2** Given regenerated docs, then the generated folder is committed so the reference matches the code at every commit.

---

## 4. Cross-feature scenarios (concurrency and failure)

These scenarios span several features and must each become a named test in `TESTING.md`.

| # | Scenario | Expected result | Features involved |
|---|---|---|---|
| S1 | 1,000 buyers, 500 tickets, same category | Exactly 500 succeed, 0 oversell | F-BOOK-01, F-CAT-04 |
| S2 | Same user double-clicks reserve (2 parallel requests, 3 tickets each) | With sufficient stock and distinct keys exactly one succeeds, limit 4 holds | F-BOOK-02, F-BOOK-08 |
| S3 | Hold expires at the same moment the success webhook arrives | Exactly one outcome; stock consistent | F-BOOK-06, F-PAY-03, F-PAY-05 |
| S4 | Duplicate webhook delivered twice, concurrently | Confirmed once | F-PAY-03 |
| S5 | Payment success arrives 20 minutes after expiry | Booking stays expired; payment `orphaned` | F-PAY-05 |
| S6 | Redis restarts mid-sale | Counters rebuilt from Postgres; no oversell; brief "temporarily unavailable" allowed | F-BOOK-09 |
| S7 | Organizer cuts quota while buyers reserve | Cut rejected if below sold+held; invariant holds | F-CAT-02 |
| S8 | Event unpublished while holds exist | Holds and bookings survive; new reservations rejected | F-EVT-03, BR-15 |
| S9 | Client disconnects during reserve | No dangling hold or half booking | F-BOOK-01 AC-6 |
| S10 | Shutdown during a load test | No in-flight request lost; workers drain; no goroutine leak | F-PLT-04, F-BOOK-06, F-NOTIF-03 |
| S11 | Sweeper runs on two instances | Stock released once | F-BOOK-06 AC-3 |
| S12 | Cached event page after price edit | Updated within the invalidation path; bounded by safety TTL | F-EVT-04, F-CAT-02 |

---

## 5. Decisions introduced in this document

D1 to D10 from the PRD are locked. The following were needed to make the features precise. Change them now if you disagree; later docs will inherit them.

| ID | Decision | Default chosen | Why |
|---|---|---|---|
| D11 | Booking status while waiting for gateway confirmation | `held`, `payment_pending`, `confirmed`, `cancelled`, `expired` | "Paid" before the gateway confirms is misleading; the PRD uses the pending state |
| D12 | Grace period for `payment_pending` bookings after the deadline | 2 minutes, configurable | Absorbs webhook latency so honest payers are not expired mid-payment |
| D13 | Payment success after expiry | Never confirms; stored as `orphaned` and flagged to admin | Re-taking stock after release is unsafe and refunds are out of scope |

PRD §17 resolves these questions. Reports show aggregates only (BR-22); sold-out categories stay visible (BR-23); sale windows are per category (BR-24).

---

## 6. Traceability

### 6.1 User stories to features

| Story | Features |
|---|---|
| US-C-01 | F-AUTH-01, F-AUTH-02, F-AUTH-03 |
| US-C-02 | F-EVT-04 |
| US-C-03 | F-EVT-05, F-CAT-04 |
| US-C-04 | F-BOOK-01, F-BOOK-02, F-BOOK-03, F-BOOK-08 |
| US-C-05 | F-BOOK-01, F-BOOK-04, F-CAT-04 |
| US-C-06 | F-PAY-01, F-PAY-03, F-PAY-04 |
| US-C-07 | F-BOOK-05 |
| US-C-08 | F-BOOK-07 |
| US-C-09 | F-NOTIF-01, F-NOTIF-02, F-NOTIF-03 |
| US-O-01 | F-AUTH-05, F-AUTH-06, F-EVT-01, F-EVT-02, F-EVT-06 |
| US-O-02 | F-CAT-01, F-CAT-02, F-CAT-03 |
| US-O-03 | F-EVT-03 |
| US-O-04 | F-RPT-01 |
| US-O-05 | F-CAT-02 |
| US-A-01 | F-RPT-02 |
| US-A-02 | F-RPT-03 |
| US-A-03 | F-EVT-08 |
| US-S-01 | F-BOOK-06, F-BOOK-09 |
| US-S-02 | F-PAY-02, F-PAY-03, F-PAY-05 |
| US-S-03 | F-PLT-01, F-PLT-04 |

Every PRD story maps to at least one feature.

### 6.2 Business rules to features

| Rule | Enforced or exercised by |
|---|---|
| BR-01 | F-BOOK-01, F-CAT-02, F-CAT-04, F-BOOK-09 |
| BR-02 | F-BOOK-03, F-NOTIF-02 |
| BR-03 | F-BOOK-01, F-BOOK-02 |
| BR-04 | F-BOOK-01, F-EVT-03 |
| BR-05 | F-BOOK-05, F-BOOK-06 |
| BR-06 | F-PAY-01, F-PAY-03 |
| BR-07 | F-CAT-02 |
| BR-08 | F-BOOK-01, F-CAT-02 |
| BR-09 | F-CAT-01, F-PLT-08 |
| BR-10 | F-AUTH-04, F-EVT-01, F-EVT-02, F-CAT-01 |
| BR-11 | F-BOOK-01 |
| BR-12 | F-BOOK-01 |
| BR-13 | F-BOOK-02, F-BOOK-05, F-BOOK-06 |
| BR-14 | F-BOOK-01, F-CAT-01 |
| BR-15 | F-EVT-03, F-EVT-08, F-BOOK-01 |
| BR-16 | F-EVT-07 |
| BR-17 | F-BOOK-03, F-BOOK-06, F-PAY-01 |
| BR-18 | F-PAY-03 |
| BR-19 | F-PAY-02, F-PAY-03 |
| BR-20 | F-PAY-05 |
| BR-21 | F-AUTH-01, F-AUTH-02 |
| BR-22 | F-BOOK-07, F-RPT-01, F-RPT-02, F-RPT-03 |
| BR-23 | F-CAT-04 |
| BR-24 | F-CAT-01, F-CAT-02, F-EVT-02 |
| BR-25 | F-AUTH-05, F-AUTH-06, F-AUTH-07 |
| BR-26 | F-PLT-05 |
| BR-27 | F-BOOK-03, F-RPT-02, F-PLT-08 |

### 6.3 Repo topics to features (coverage check)

| Repo folder | Features |
|---|---|
| `1-basic` | F-AUTH-01, F-BOOK-04, F-PLT-06 |
| `2-unit-test` | F-BOOK-02 (and every feature, via `TESTING.md`) |
| `3-goroutine` | F-BOOK-06, F-BOOK-09, F-NOTIF-01, F-NOTIF-03, F-RPT-02, F-PAY-06, F-PLT-04 |
| `4-context` | F-AUTH-04, F-BOOK-01, F-BOOK-06, F-RPT-01, F-RPT-03, F-PLT-01, F-PLT-03, F-PLT-04 |
| `5-database` | F-RPT-01, F-RPT-02, F-RPT-03, F-PAY-03, F-BOOK-09, F-PLT-07 |
| `6-embed` | F-AUTH-07, F-NOTIF-01, F-PLT-07 |
| `7-web` | F-PAY-01, F-PAY-02, F-PAY-06 |
| `8-httprouter` | F-PAY-02, F-PAY-06 |
| `9-json` | F-EVT-05, F-BOOK-03, F-PAY-02, F-RPT-01, F-RPT-03, F-PLT-08 |
| `10-rest-api` | F-EVT-04, F-BOOK-04, F-BOOK-07, F-PAY-01, F-PLT-06, F-PLT-08 |
| `11-logging` | F-PAY-02, F-PAY-05, F-NOTIF-01, F-NOTIF-03, F-PLT-03 |
| `12-generics` | F-EVT-01, F-EVT-04, F-EVT-06, F-CAT-04, F-BOOK-07, F-RPT-02, F-PLT-08 |
| `13-go-validation` | F-AUTH-01, F-AUTH-03, F-EVT-01, F-CAT-01, F-PLT-06 |
| `14-go-viper` | F-AUTH-02, F-AUTH-07, F-PLT-02, F-DOC-02 |
| `15-go-fiber` | F-AUTH-02, F-AUTH-04, F-BOOK-08, F-PLT-01, F-PLT-05, F-PLT-06, F-DOC-01 |
| `16-gorm` | F-AUTH-01, F-EVT-01, F-EVT-06, F-EVT-07, F-CAT-01, F-CAT-02, F-BOOK-01, F-BOOK-05, F-BOOK-06, F-BOOK-07, F-PAY-03, F-PAY-05, F-PLT-07 |
| `17-redis` | F-EVT-04, F-EVT-05, F-CAT-01, F-CAT-02, F-CAT-04, F-BOOK-01, F-BOOK-02, F-BOOK-05, F-BOOK-06, F-BOOK-08, F-BOOK-09, F-PLT-05 |
| `go-ecommerce-cart` | F-BOOK-01 (line items and price snapshot) |
| `go-goroutine-practice` | Scenarios S1, S2, S10, S11 (concurrent load-test harness) |

Every repo topic maps to at least one feature. Folder names are taken from the repository listing; if a folder covers more than its name suggests, add it here.

---

## 7. Feature count summary

| Module | Must | Should | Could | Total |
|---|---|---|---|---|
| AUTH | 4 | 3 | 0 | 7 |
| EVT | 5 | 2 | 1 | 8 |
| CAT | 3 | 1 | 0 | 4 |
| BOOK | 6 | 3 | 0 | 9 |
| PAY | 4 | 2 | 0 | 6 |
| NOTIF | 0 | 3 | 0 | 3 |
| RPT | 0 | 3 | 0 | 3 |
| PLT | 7 | 1 | 0 | 8 |
| DOC | 1 | 2 | 0 | 3 |
| **Total** | **30** | **20** | **1** | **51** |

The Must features alone give a working, correct ticketing core (milestones M1 to M3 plus the concurrency and webhook essentials). Should and Could features fill M4 to M6.

[Feature traceability across the seven specs](TASKS.md#feature-traceability)
