# TixGo: Testing Strategy

| | |
|---|---|
| **Status** | Draft v0.2 |
| **Date** | 2026-12-19 |
| **Inputs** | `PRD.md`, `FEATURES.md`, `ARCHITECTURE.md`, `DATA_MODEL.md`, `API_SPEC.md` |
| **Feeds** | `TASKS.md` |

No test code is included. Each section says **what** to test and **what must be true**, so you write the tests yourself.

---

## 1. Goals and principles

| # | Principle |
|---|---|
| 1 | The oversell guarantee is proven by tests that run against **real Redis and real PostgreSQL**, never mocks |
| 2 | Business rules are proven fast at the **service layer** with fake ports and a fake clock |
| 3 | Every acceptance criterion (`F-XXX-NN AC-n`) has at least one test that names it |
| 4 | Every endpoint card in `API_SPEC.md` has a test for its success response and for **each** error it lists |
| 5 | Test names describe a **real-world case**, not a function: "customer double-clicks reserve and only one hold is created" |
| 6 | After every integration and load test, the **four audit queries** (DATA_MODEL 6.1) must return zero rows |
| 7 | Inject business time. Use elapsed real time for latency, shutdown and external store TTL checks |

---

## 2. Test levels

| Level | Scope | Dependencies | Speed | Where |
|---|---|---|---|---|
| **U** Unit | One service or helper | Fake ports, fake clock | Milliseconds | Next to the code |
| **H** Handler | Fiber handler plus middleware, via the app's in-process test call | Fake services | Fast | Next to the handler |
| **I** Integration | Service plus real adapters (GORM, `database/sql`, Redis scripts) | PostgreSQL and Redis containers | Seconds | `test/integration` |
| **E** End to end | Whole stack over HTTP, including the mini-service | Docker Compose test profile | Tens of seconds | `test/e2e` |
| **L** Load and concurrency | Many goroutines against a running stack | Compose or containers | Minutes | `test/load` |

Run order in CI: U and H on every push; I and E on every pull request; L on the main branch and before release (it can also be run manually).

---

## 3. Tooling and conventions

| Concern | Choice |
|---|---|
| Runner | Standard `testing` package, table-driven where inputs vary |
| Assertions | `testify` (assert and require) |
| Fakes | Hand-written in-memory fakes for repository, stock store, mailer, gateway client and clock. Prefer fakes to generated mocks for stateful ports (stock store, repositories) |
| Containers | `testcontainers-go` for PostgreSQL 16 and Redis 7, started once per package (`TestMain`) and cleaned between tests (truncate tables, flush the test prefix) |
| Leak detection | `goleak` in packages that start goroutines (workers, shutdown) |
| Race detector | `go test -race` on U, H and I in CI |
| Time | A `Clock` port with a controllable fake; the sweeper, reminders and deadlines are tested by advancing it |
| IDs | Fixed UUIDs in fixtures so failures are readable |
| Redis isolation | Each test uses a unique key prefix (matches the configurable prefix in DATA_MODEL 5) |
| Naming | `Test<Unit>_<RealWorldCase>`, for example `TestReserve_TwoParallelRequestsFromSameUserExceedLimit` |
| Build tags | Integration, e2e and load tests behind tags so `go test ./...` stays fast |

### Fixtures

A reusable builder for: admin, organizer, customers A to C; a published event with categories (Regular quota 500, VIP quota 50, sale window open); a draft event; a sold-out category; an expired booking. Builders take overrides so each test states only what matters.

---

## 4. Coverage targets

| Area | Target |
|---|---|
| Service layer (business rules) | At least 70% Go statement coverage, 100% of the rules BR-01 to BR-27 exercised |
| Atomic Redis scripts | Every branch (success, sold out, limit exceeded, not ready, release twice, quota reduce) |
| Handlers | Every endpoint card: success plus every listed error |
| Repositories | Every query used by a service, including conditional updates (rows-affected checks) |
| Migrations | Up, down, up round trip |

Coverage is a floor, not the goal. A branch that guards money or stock needs a test even if the percentage is already met.

---

## 5. Cross-feature scenario tests (the heart of the suite)

Each scenario S1 to S12 from `FEATURES.md` section 4 is one named test or small group. All run at level I or L unless noted, and all end with the **audit queries**.

| # | Real-world case | Setup | Action | Must be true afterwards | Level |
|---|---|---|---|---|---|
| S1 | Concert tickets go on sale at noon and 1,000 fans click at once | One category, quota 500 | 1,000 goroutines call reserve (1 ticket each, distinct users) released by one start signal | Exactly 500 `201`, exactly 500 `TICKETS_SOLD_OUT`, Redis stock 0, active sum in Postgres 500, audit clean | L |
| S2 | A fan double-clicks "Buy" with 3 tickets each time | User with 0 tickets, limit 4 | Two parallel reserve calls, 3 tickets each | Exactly one succeeds, the other is `TICKET_LIMIT_EXCEEDED`, user counter 3 | I L |
| S3 | A payment arrives at the exact moment the hold expires | `payment_pending` booking at its sweep time | Run sweeper and process success webhook concurrently, repeated 200 times with random ordering | Every run ends with exactly one outcome: `confirmed` **or** `expired` plus `orphaned` payment, never both, stock consistent each time | I |
| S4 | The gateway delivers the same success webhook twice, at the same time | `payment_pending` booking | Two concurrent identical deliveries | Booking confirmed once, one succeeded payment, one email job, second call `already_processed` | I |
| S5 | A customer pays 20 minutes after the booking expired | Expired and released booking | Success webhook | Booking stays `expired`, payment `orphaned` with reason, stock not re-taken, warning logged, appears in admin payments list | I |
| S6 | Redis is restarted in the middle of a sale | Mixed bookings (held, pending, confirmed, expired) | Flush Redis, then reserve | Reserve answers `STOCK_UNAVAILABLE` until rebuild finishes, then counters equal the Postgres-derived values (invariants I1 and I2), no oversell | I |
| S7 | The organizer cuts quota while fans are buying | Quota 100, 60 active | Concurrent reserves plus an edit to 50, then to 70 (cap concurrent additions at 10 tickets) | Edit to 50 rejected with `QUOTA_BELOW_COMMITTED` (committed 60 or more), edit to 70 accepted, invariant BR-01 holds throughout | I |
| S8 | The organizer unpublishes the event while people hold tickets | Held and confirmed bookings exist | Unpublish, then reserve | Existing bookings unchanged and still payable, new reserve `EVENT_NOT_AVAILABLE` | I |
| S9 | A fan's phone loses signal mid-purchase | Valid request | Cancel the request context at several points (before gate, after gate, before commit) | No booking row, stock and user counter restored (compensation ran with a detached context) | I |
| S10 | The server is stopped during a sale | Load running | Send the termination signal | In-flight requests finish, readiness fails first, workers exit within 15 s, `goleak` reports nothing, no half-created bookings | L |
| S11 | Two API instances run the sweeper at once | 500 overdue bookings | Two sweepers run in parallel | Every booking expired once, stock released exactly once (release marker), counts match | I L |
| S12 | An organizer lowers a price and customers still see the old one | Cached event page | Update the category price | Detail shows new price after invalidation; list page updates within the safety TTL; old bookings keep their snapshot | I |

**Load harness rules (S1, S2, S10, S11):** a start barrier so goroutines begin together, a bounded HTTP client, per-request result collection (no shared counters without synchronization), and a final reconciliation step that compares results with Postgres. Run the S1 shape 20 times in a row; zero failures is the bar.

---

## 6. Feature test matrix

Levels: **U** unit, **H** handler, **I** integration, **E** end to end, **L** load. "Key cases" lists the real-world cases that must exist; every `AC-n` of the feature is covered by one of them or by an additional test.

### AUTH

| Feature | Levels | Key cases |
|---|---|---|
| F-AUTH-01 | U H I | Valid registration; email in different letter case rejected; two simultaneous signups with one email produce one account (unique constraint); 73-byte password rejected; stored value is a bcrypt hash |
| F-AUTH-02 | U H I | Correct login returns a 15-minute token; wrong password and unknown email give identical responses; response time comparable; repeated failures hit the limit |
| F-AUTH-03 | H I | Latest organizer request or null on profile read; name update; role and email in the body are rejected |
| F-AUTH-04 | U H | Missing, malformed, expired and wrongly signed tokens (`UNAUTHENTICATED`); customer on organizer route (`FORBIDDEN`); algorithm-substitution token rejected; identity taken only from token |
| F-AUTH-05 | U H I | First request pending; second pending `ORGANIZER_REQUEST_PENDING` (also under concurrency); existing organizer `ALREADY_ORGANIZER` |
| F-AUTH-06 | U H I | List newest first; approve changes role; reject needs reason; second review `REQUEST_ALREADY_REVIEWED`; role takes effect at next login |
| F-AUTH-07 | I | Seed creates admin; second start creates nothing; production config without admin password fails startup |

### EVT and CAT

| Feature | Levels | Key cases |
|---|---|---|
| F-EVT-01 | U H I | Draft created for owner; past start and end-before-start rejected; customer forbidden |
| F-EVT-02 | U H I | Owner edits and cache invalidated; other organizer `FORBIDDEN`; start earlier than a category's sale end rejected |
| F-EVT-03 | U H I | Publish needs a category; unpublish hides event and blocks reserve; taken-down event cannot be published |
| F-EVT-04 | H I E | Only published, not-ended events; filters, sort and page size limits; second identical call served from cache; write invalidates lists (version bump); safety TTL bounds staleness; page past the end is empty |
| F-EVT-05 | H I | Static data cached, availability live; draft hidden from strangers (`NOT_FOUND`), visible to owner; sold-out category shows 0 |
| F-EVT-06 | H I | Organizer sees only own events; admin sees all with status filter |
| F-EVT-07 | U H I | Draft without bookings soft-deleted; event with any booking `EVENT_HAS_BOOKINGS`; published event `EVENT_NOT_DRAFT` |
| F-EVT-08 | H I | Takedown hides event, blocks reserve, keeps bookings, records reason |
| F-CAT-01 | U H I | Counter initialized to quota; duplicate name conflict; sale end after event start rejected |
| F-CAT-02 | U I | Reduce below committed rejected; increase adds stock; price change affects only new bookings; concurrent edit and reserve keep BR-01 |
| F-CAT-03 | H I | Delete without bookings; with bookings `CATEGORY_HAS_BOOKINGS`; last category of published event refused |
| F-CAT-04 | I | Detail and availability agree after a stock change without cache eviction. Availability never negative or above quota; recovers after expiry; missing counter triggers rebuild, never reports zero or full by default; Redis down falls back to database-derived value |

### BOOK

| Feature | Levels | Key cases |
|---|---|---|
| F-BOOK-01 | U H I L | Happy path with two line items; partial stock holds nothing; closed window, unpublished and started event rejected; over 4 tickets; invalid items; S1 and S9 |
| F-BOOK-02 | U I L | 3 held plus 2 rejected, plus 1 accepted; expired and cancelled tickets stop counting; S2 |
| F-BOOK-03 | U H | `expires_at` and `seconds_remaining` correct with the fake clock; TTL from config |
| F-BOOK-04 | H I | Sold-out answer is fast, creates no row, and does not open a database transaction |
| F-BOOK-05 | U H I | Cancel returns stock at once; cancel of `payment_pending` or `confirmed` refused; foreign booking `NOT_FOUND`; repeated cancel returns stock once |
| F-BOOK-06 | U I L | Held expires at deadline; `payment_pending` only after deadline plus grace; sweeper twice and with two instances (S11); shutdown stops it cleanly; crash recovery finishes unreleased bookings |
| F-BOOK-07 | H I | Own bookings only, newest first, filter by status; foreign booking `NOT_FOUND`; detail includes snapshot and payment |
| F-BOOK-08 | U H I | Same key and body replays (`200`, replay header); same key different body rejected; in-progress duplicate rejected; key older than 24 hours treated as new |
| F-BOOK-09 | I | Empty Redis rebuilt before accepting reserves; reconciler corrects drift only after two consistent observations at least 30 seconds apart; reserve refused while rebuilding |

### PAY

| Feature | Levels | Key cases |
|---|---|---|
| F-PAY-01 | U H I E | Initiate moves booking to `payment_pending` with grace sweep time; expired booking refused; existing open payment returned; gateway timeout leaves booking `held`; same gateway key on timeout, new key on attempt 2 after failure, same URL on open replay |
| F-PAY-02 | U H E | Valid signature accepted; wrong signature, stale timestamp (replay), unknown provider rejected; signature checked on raw bytes; stored bytes match original whitespace, key order and escapes through the internal forward |
| F-PAY-03 | I | Success confirms in one transaction; amount mismatch rejected, flagged, booking unchanged; duplicates (S4); email job created in the same transaction |
| F-PAY-04 | I | Delayed callbacks from attempt 1 cannot settle attempt 2. Failure returns booking to `held`; retry allowed until deadline; failure after confirmation ignored |
| F-PAY-05 | I | Late success orphaned (S5); admin lists orphaned payments with booking and customer IDs |
| F-PAY-06 | E | Succeed, fail, delayed, duplicate and bad-signature simulations behave as documented; disabled in production config |

### NOTIF, RPT, PLT, DOC

| Feature | Levels | Key cases |
|---|---|---|
| F-NOTIF-01 | U I | Confirmation job rendered from embedded template, log has no body; booking response time unaffected |
| F-NOTIF-02 | U I | Reminder two minutes before deadline via fake clock; none after pay or cancel; never twice (unique key) |
| F-NOTIF-03 | U I | Initial send and three retries with growing delay then `failed`; in-progress jobs released on shutdown |
| F-RPT-01 | I | Numbers match seeded bookings; non-owner forbidden; no personal data; 10-second timeout |
| F-RPT-02 | I | Parallel aggregates equal sequential results; one failing aggregate fails the call |
| F-RPT-03 | I L | CSV and JSON stream with flat memory on a large dataset; client disconnect cancels the query; organizer limited to own events; no personal data |
| F-PLT-01 | H I | Liveness independent of dependencies; readiness fails when either store is down, while rebuilding and during shutdown |
| F-PLT-02 | U | Environment overrides file; missing required key fails with its name; no secrets in logs |
| F-PLT-03 | H | Request ID generated or reused, returned and present on every log line; job runs get their own ID; secrets never logged |
| F-PLT-04 | I L | S10; ordered shutdown; goroutine leak check |
| F-PLT-05 | H I | Each limit window; shared across two app instances via Redis; Redis-down policy per ADR-09 |
| F-PLT-06 | H | One error shape; panic returns generic message plus request ID; every domain error maps to its catalog code and status |
| F-PLT-07 | I | Fresh database migrates; rerun does nothing; seed is idempotent |
| F-PLT-08 | U | Envelope and pagination generics with several item types; money and status serialization |
| F-DOC-01 | H E | Open Scalar, check tags, examples and concrete schemas, authorize once and call a protected route |
| F-DOC-02 | H E | UI and schema default to unavailable in production. Explicit enablement exposes both |
| F-DOC-03 | CI | A stale generated file fails CI. Regenerating restores a clean diff |

---

## 7. Endpoint test rule

For each card in `API_SPEC.md` section 5 and 6:

1. One test for the documented success status and body shape.
2. One test for **every** error code the card lists, asserting HTTP status, `code` and presence of `request_id`.
3. Role tests: each role not allowed gets `FORBIDDEN` or `NOT_FOUND` as D22 says.
4. Authentication test for protected routes.

Record endpoint numbers (1 to 35) and corresponding test names in the handler PR checklist (§12); the endpoint count is the completion measure.

---

## 8. Specialised test groups

### 8.1 Atomic Redis script tests (level I, real Redis)

Cases: all items available; one item short (nothing changes); user limit exceeded with remaining count returned; ready marker missing returns not-ready; release twice changes counters once; quota reduction rejected when stock is lower than the reduction; script is safe under 1,000 concurrent callers.

### 8.2 Constraint tests (level I)

Prove the database enforces what the data model claims:

| Case | Expectation |
|---|---|
| Second open payment for the same booking | Rejected (`uq_payments_booking_open`) |
| Second succeeded payment for a booking | Rejected |
| Same provider event ID twice | Second insert rejected |
| Booking item whose category belongs to another event | Rejected by the composite foreign key (BR-11) |
| Booking with 5 tickets or 0 tickets | Rejected by CHECK |
| `sweep_at` set on a confirmed booking | Rejected by consistency CHECK |
| Two pending organizer requests for one user | Rejected |
| Delete of a category referenced by a booking | Rejected (restrict) |

### 8.3 Migration tests (CI)

Apply all up migrations to an empty database, run all down migrations, apply up again; the resulting schema must equal the first. Also: the seed command twice produces no duplicates.

### 8.4 Audit queries (run after every I and L test)

| Audit | Must return |
|---|---|
| A1 Active tickets per category above quota | Zero rows |
| A2 Confirmed bookings without exactly one succeeded payment of equal amount | Zero rows |
| A3 Cancelled or expired bookings with no release timestamp older than a few minutes | Zero rows |
| A4 `payment_pending` bookings without exactly one open payment | Zero rows |

Plus a Redis-versus-Postgres comparison for invariants I1 and I2 on all touched categories and users.

### 8.5 Webhook security tests

Valid; wrong secret; body altered after signing; timestamp 6 minutes old; timestamp in the far future; missing headers; replay of a valid delivery (accepted once, then `already_processed`); constant-time comparison is used (reviewed, not timed).

### 8.6 Performance checks (targets, not gates)

| Check | Target (NFR) |
|---|---|
| Reserve p95 at 1,000 concurrent | Under 300 ms |
| Cached event list and detail p95 | Under 50 ms |
| Cached versus uncached read | At least 5 times faster (benchmark) |
| Sweeper release latency | Under 5 seconds |
| Shutdown | Under 15 seconds |

Correctness results (oversell, duplicates) are **hard pass or fail**. Latency numbers are recorded per run and trend-checked, because laptops differ (risk R6).

---

## 9. CI pipeline

| Stage | Runs | Blocks merge |
|---|---|---|
| Lint and format, vet | Every push | Yes |
| Unit and handler tests with race detector | Every push | Yes |
| Docs drift check (regenerate docs, fail on diff) | Every push | Yes |
| Migration round trip | Every pull request | Yes |
| Integration tests (containers) with audits | Every pull request | Yes |
| End-to-end walkthrough (API_SPEC section 9) | Every pull request | Yes |
| Load scenarios S1, S2, S10, S11 (S1 repeated 20 times) | Main branch and release | Yes for main |
| Coverage report (service layer at least 70%) | Every pull request | Yes |

---

## 10. Definition of done for a feature

A feature is done when: its acceptance criteria each have a named test; its endpoint tests exist; audits are clean where state changes; the race detector is clean; docs annotations match `API_SPEC.md`; and the feature's issue checklist (`TASKS.md`) is fully ticked.

---

## 11. Traceability

| Source | Covered by |
|---|---|
| Scenarios S1 to S12 | Section 5 |
| Features F-AUTH to F-DOC (51) | Section 6 |
| Endpoints 1 to 35 | Section 7 |
| Invariants I1 to I7 | Sections 8.2, 8.4 |
| NFR-01 to NFR-13 | Sections 5, 8.6, 9 |
| Repo topics | `2-unit-test` (U, H, fakes, table tests, benchmark), `3-goroutine` and `go-goroutine-practice` (L harness, goleak), `4-context` (S9, S10, cancellations), `16-gorm` and `5-database` (I), `17-redis` (8.1) |


## 12. Running and reviewing the suite

These commands define the planned test layout. They require the packages and fixtures in [TASKS.md](TASKS.md). Run from the repository root with Docker available for I, E and L. Start the isolated Compose test stack before E and L and tear it down even after failure.

| Suite | Command |
|---|---|
| U and H | `go test -race -count=1 ./...` |
| I | `go test -race -count=1 -tags=integration ./test/integration/...` |
| E | `go test -count=1 -tags=e2e ./test/e2e/...` |
| L | `go test -count=1 -timeout=30m -tags=load ./test/load/...` |

Use one S1 test with 20 independent subtests. Do not multiply the repeat count in CI. For coverage, instrument all service packages with `-coverpkg` and write a profile with `-coverprofile` during U and H. Check the statement-weighted total with `go tool cover -func`. Fail on an empty profile. Track business rules separately by BR ID.

### Sale rehearsal

1. For each round create a fresh event, category and users in disposable storage. Verify 500 available, no active tickets and readiness on every instance. Prepare tokens before timing so login limits cannot affect results.
2. Wait until all callers are ready. Release the barrier and send one authenticated `POST /api/v1/bookings` per caller with a unique idempotency key. Disable retries. For S2 reuse one identity with two distinct keys. Keep the normal booking limit enabled.
3. Record elapsed time from release through body read per caller. Count only valid success bodies and the expected 409 code. Fail on timeouts, 429s, malformed responses, missing results or duplicate booking IDs. Report p95 as sorted sample 950 of 1,000 for S1.
4. Before any hold expires, compare returned IDs with committed rows, sum item quantities and read Redis counters **before repair**. Run section 8.4. A repair cannot turn a failed round green. Save the round, seed, request IDs, status histogram, p95 and audit differences without tokens or personal data.

### Contract evidence

Use the issue ranges in [TASKS.md](TASKS.md) as the endpoint checklist index. In each handler PR record the card number, method, path, success test and named error subtests. Number cards in document order, counting the internal callback as 35. Exercise all four mini-service routes separately, including its liveness probe. Compare generated public methods, paths, auth requirements, response statuses and schemas against the cards as well as checking for a clean regeneration diff. A clean diff alone cannot detect incorrect annotations.

## 13. Module boundaries

Run these checks alongside the feature matrix. Use a disposable database for rollback cases. Test fixtures and audits may inspect all nine tables. Runtime modules only access their own stores.

| Check | How to prove it | Gate |
|---|---|---|
| Imports | Run `go test ./...` and inspect `go list -json ./...` imports including test imports in CI. Reject sibling module imports except `internal/modules/<owner>/client`, module dependencies in shared infrastructure, and direct database or Redis imports in reports. Go also enforces nested internal visibility. Review SQL against the ownership map. | Push |
| Composition | Construct all modules with test dependencies, register routes once, verify each indexed method and path and assert the callback requires the service token. Notifications register no HTTP routes. | PR |
| Clients | Inject a failing service. Assert nil, empty slice or false plus the error. Ensure missing authorization, stock and financial data fail closed. Verify a child span named `<module>.service.<Method>` retains the parent trace. | Push |
| Atomicity | Fail reminder insertion after booking insert. Expect no booking or items and compensated stock. Fail confirmation enqueue after updating payment and booking. Expect the pending booking and open attempt unchanged, no committed event or job. Replay the delivery and expect one confirmation. | PR |
| Reporting | Use counting clients with repeated event IDs. One page of 100 rows must use one batch per enrichment source. Verify organizer filtering before pagination, sibling cancellation on aggregate error and no partial success. | PR |

Keep private unit and repository tests next to each module. Put public integration tests in `test/integration/<module>` and multi-module tests in `test/integration/workflows`. Build through public constructors with test identities and a shared test harness. Run `go fmt ./...`, `go vet ./...` and the applicable §12 suites. For tagged private repository tests also run `go test -race -count=1 -tags=integration ./internal/modules/...` once those packages exist.

[Feature traceability across the seven specs](TASKS.md#feature-traceability)
