# TixGo GitHub issues

Draft v0.1 · 2026-12-19

## Create GitHub issues

Check `gh auth status` and use `gh auth login` if needed. The commands target **farkhanmhd/tixgo** and work in Bash and Zsh.

**Once per repository**, run this setup block to add missing labels and milestones. It leaves existing entries unchanged and requires permission to manage them.

```sh
(
  set -e
  repo=farkhanmhd/tixgo
  labels=$(gh api --paginate "repos/$repo/labels?per_page=100" --jq '.[].name')
  for label in auth booking ci db docs events payments platform reports testing workers size/S size/M size/L; do
    if ! printf '%s\n' "$labels" | grep -Fxq -- "$label"; then
      gh label create "$label" --repo "$repo"
    fi
  done
  milestones=$(gh api --paginate "repos/$repo/milestones?state=all&per_page=100" --jq '.[].title')
  for title in 'M1 Foundation' 'M2 Auth and events' 'M3 Booking core' 'M4 Concurrency' 'M5 Webhook and reports' 'M6 Hardening'; do
    if ! printf '%s\n' "$milestones" | grep -Fxq -- "$title"; then
      gh api --method POST "repos/$repo/milestones" -f title="$title" --silent
    fi
  done
)
```

**For each issue**, copy the whole command block under its heading, including the final delimiter (for example, `TG_01`). Paste into your terminal and press Enter. The quoted delimiter preserves the Markdown and code samples. GitHub CLI prints the issue URL. Running the same command twice creates duplicates.

Start with [TG-01](#tg-01-build-the-application-and-test-foundation). Keep TG IDs because GitHub assigns its own numbers. Blockers are listed in the body. Link them manually if you want native GitHub dependencies. Spec links assume the files are published on main. Suggested board columns are Backlog → Ready → In progress → Review → Done.

Sizes estimate one developer's time including tests and review fixes. S is half a day, M one day and L two days. Dependencies determine scheduling within the [PRD](PRD.md) milestones. The settlement service uses fixtures in M3 until the gateway arrives in M5. M4 uses a test stack before M6 packaging.

## Start here

Work through one numbered step at a time. The checkboxes under each issue describe the finished result. The steps above them explain how to get there. Follow TG-01 through TG-30 in order if working alone. The size labels are planning estimates, not a learning deadline.

**Your first session ends after TG-01 step 1.** You will have a Go test proving that a missing database address produces a helpful error. You won't need a database, Docker, GitHub or a running web server yet.

### How to work on an issue

1. Find its TG number below. Read just the linked sections and search FEATURES for the listed IDs. AC means a condition your code must satisfy. Card numbers refer to the [API index](API_SPEC.md#4-endpoint-index). S numbers refer to [test scenarios](TESTING.md#5-cross-feature-scenario-tests-the-heart-of-the-suite).
2. Use one branch and one pull request per task. Before TG-01, commit the starting files on `main` and push it to `origin`. Run the task’s **Start branch** block from a clean working tree only when its blockers are merged. To resume an existing branch, use `git switch <branch-name>` without `-c` or the angle brackets.
3. Write a test for one behavior. Run it, see why it fails, implement only that behavior and rerun it. Use `go test ./internal/config -v` for a single package or `go test -race ./...` for the fast suite. A line saying `[no test files]` means you haven't exercised that package.
4. For HTTP work, start with the example request and expected response in the card. The handler translates HTTP into Go values. The service decides what is allowed. The repository reads or writes data. Test the service with a small fake, the handler with an in-process request, then the database behavior with real test containers.
5. Run the checks for the issue. Push the task branch with `git push -u origin HEAD` and open a pull request targeting `main`. In your pull request record the AC, test name, command and result. For example, `F-PLT-02 AC-2 → TestValidate_MissingDatabaseURL → go test ./internal/config -v`. Mark only observed passes. Finish the shared checklist before moving on.

**Module layout** — Read [Architecture §3–4](ARCHITECTURE.md#31-ownership-and-public-contracts) before your first domain task. Start with private models and repositories, then add the service, controller where needed, client wrapper and registration. Keep migrations in the shared sequence. Never import another module’s private package.

**When a check fails**, keep the failing test, read the first error and rerun that case with `go test ./internal/config -run TestValidate_MissingDatabaseURL -v` or the equivalent package and name. To ask for help, share the TG number, step, relevant code and first error with secrets removed.

## Shared completion criteria

- [ ] Follow [ARCHITECTURE](ARCHITECTURE.md) boundaries and [DATA_MODEL](DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.

## M1 Foundation

### TG-01 Build the application and test foundation

**Start branch** · `tg-01/bootstrap`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-01/bootstrap
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-01 Build the application and test foundation' \
  --milestone 'M1 Foundation' \
  --label 'platform,size/L' \
  --body-file - <<'TG_01'
M1 · L · Labels `platform`, `size/L` · Branch `tg-01/bootstrap`  
Blocked by none · F-PLT-02, F-PLT-03, F-PLT-06, F-PLT-08 · API cards —

**Goal** — Build the reusable pieces needed before the first real endpoint. Read [configuration and logging](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md#111-configuration) and F-PLT-02 first.

#### 1. Reject a missing database address

From the folder containing `go.mod`, run `mkdir -p internal/config`. Create `internal/config/config.go` with this intentionally incomplete starter.

```go
package config

type Config struct {
    DatabaseURL string
}

func (c Config) Validate() error {
    return nil
}
```

Create `internal/config/config_test.go` beside it.

```go
package config

import (
    "strings"
    "testing"
)

func TestValidate_MissingDatabaseURL(t *testing.T) {
    err := (Config{}).Validate()
    if err == nil || !strings.Contains(err.Error(), "DATABASE_URL") {
        t.Fatalf("expected an error naming DATABASE_URL, got %v", err)
    }
}
```

Run `go test ./internal/config -v`. Expect `FAIL` with `got <nil>`. The empty configuration passed because the starter always returns nil. Make the test pass by importing `errors` in config.go and returning `errors.New("DATABASE_URL is required")` when `c.DatabaseURL == ""`. Leave the final `return nil` for success. Run `go fmt ./internal/config` and repeat the test.

**Checkpoint** — Add a second test with `Config{DatabaseURL: "postgres://example/test"}` and expect no error. Both tests must pass. This catches a validator that always fails. Stop here for your first session.

#### 2. Finish configuration

1. Add Redis URL, JWT secret, webhook secret and internal service token. Update the successful test to supply all required fields. Make a fresh valid config for each negative test, then clear just one field. Check JWT secret lengths 31 and 32.
2. Run `go get github.com/spf13/viper`. Add `Load` in `internal/config/load.go`. Use a fresh Viper instance per load. Set defaults, read a configuration file, bind environment variables, decode and validate. Keep names such as DATABASE_URL consistent between bindings and errors.
3. Start with a ten-minute hold and two-minute grace. Cover the remaining settings in ARCHITECTURE §11.1. Use a temporary file with an eight-minute hold and `t.Setenv` with a six-minute override. Expect six minutes. Keep real credentials outside Git.

#### 3. Assemble the process

1. Add `cmd/api/main.go` to call Load and exit on invalid config. Add a JSON logger in `internal/platform`. Capture output in a test and assert that a dummy secret never appears.
2. In `internal/domain` define money in integer minor units and domain errors. In `internal/platform` implement the API §1 envelopes, pagination and §2 error mapping. Test two item types, a known error and an unexpected error.
3. Construct the Fiber app separately from opening a network port. Follow ARCHITECTURE §5 middleware order. Register a test-only route and check that supplied and generated request IDs reach both logs and responses. Force a panic and verify a generic 500 with the same ID.
4. Give code that needs the time a small clock interface with a Now method. In tests advance a fake by ten minutes without sleeping. Give each background run a new correlation ID.

#### 4. Connect the stores and automate checks

1. Start Docker Desktop. Run `docker info` and check for a Server section. If the socket is missing, wait for the engine before debugging Go.
2. Write PostgreSQL and Redis constructors in `internal/platform`. Ping with a timeout and close resources on exit. Use GORM for PostgreSQL and keep access to the underlying SQL connection pool.
3. Create `test/integration/stores_test.go` with `//go:build integration` above a blank line and the package declaration. Use testcontainers-go with PostgreSQL 16 and Redis 7. Pass their temporary addresses to the constructors. Check `SELECT 1` and a Redis set/get. Clean up both containers.
4. Run `go mod tidy`, `go test -race ./...` and `go test -race -count=1 -tags=integration ./test/integration/...`. Put the fast suite on push and container tests on pull requests in `.github/workflows/ci.yml`.

**Finish** — Confirm both suites actually run tests. Leave tables for TG-02 onward and public health routes for TG-12.

**Module boundary** — Keep the configuration exercise first. In step 3 wire a platform transaction runner, a tracer and a composition root in cmd/api. Add the TESTING §13 import check to CI. Create modules as their tasks arrive.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Load validated config, connect both stores and wire Fiber error mapping, request IDs and generic responses. Run fake-clock tests and isolated container smoke tests in push and PR jobs respectively.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_01
````

### TG-02 Apply migration 0001 for extensions

**Start branch** · `tg-02/extensions`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-02/extensions
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-02 Apply migration 0001 for extensions' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_02'
M1 · S · Labels `db`, `size/S` · Branch `tg-02/extensions`  
Blocked by TG-01 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §8.1](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0001_extensions.up.sql` and `migrations/0001_extensions.down.sql`. Write the forward change and its reverse.
2. Set up the migration runner in migrations/embed.go using embed.FS and golang-migrate with its iofs source. Enable pg_trgm in up and remove it in down on the disposable database.
3. In `test/integration`, apply migrations through 0001 on a fresh PostgreSQL container. Run SELECT similarity('show', 'show') after each up. Expect 1.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/...`. Use only disposable databases for rollback tests.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for `pg_trgm`. Verify trigram search after reapplying.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_02
````

### TG-03 Apply migration 0002 for users

**Start branch** · `tg-03/users`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-03/users
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-03 Apply migration 0002 for users' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_03'
M1 · S · Labels `db`, `size/S` · Branch `tg-03/users`  
Blocked by TG-02 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.1](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0002_users.up.sql` and `migrations/0002_users.down.sql`. Write the forward change and its reverse.
2. Start with DATA_MODEL §4.1. Map the user row in internal/modules/accounts and normalize email before insert.
3. In `test/integration`, apply migrations through 0002 on a fresh PostgreSQL container. Insert a customer, read it by ID and try the same normalized email again. Expect a unique violation.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for `users`. Map the resulting columns in Go and test a repository round trip against PostgreSQL.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_03
````

### TG-04 Apply migration 0003 for organizer_requests

**Start branch** · `tg-04/organizer-requests`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-04/organizer-requests
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-04 Apply migration 0003 for organizer_requests' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_04'
M1 · S · Labels `db`, `size/S` · Branch `tg-04/organizer-requests`  
Blocked by TG-03 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.2](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0003_organizer_requests.up.sql` and `migrations/0003_organizer_requests.down.sql`. Write the forward change and its reverse.
2. In internal/modules/accounts link each request to a user. Add the partial index that covers pending requests only.
3. In `test/integration`, apply migrations through 0003 on a fresh PostgreSQL container. Try two pending requests for one user. Reject the second, reject the first application as a reviewer, then allow a fresh application.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for table, partial unique index, status index. Map the resulting columns in Go and test a repository round trip against PostgreSQL.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_04
````

### TG-05 Apply migration 0004 for events

**Start branch** · `tg-05/events`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-05/events
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-05 Apply migration 0004 for events' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_05'
M1 · S · Labels `db`, `size/S` · Branch `tg-05/events`  
Blocked by TG-04 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.3](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0004_events.up.sql` and `migrations/0004_events.down.sql`. Write the forward change and its reverse.
2. In internal/modules/events link an event to its organizer. Add time checks, soft deletion and the title search index.
3. In `test/integration`, apply migrations through 0004 on a fresh PostgreSQL container. Read a draft by owner, reject an end before the start and verify a soft-deleted event disappears from normal queries.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for table, CHECKs, public and organizer indexes, trigram index. Map the resulting columns in Go and test a repository round trip against PostgreSQL.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_05
````

### TG-06 Apply migration 0005 for ticket_categories

**Start branch** · `tg-06/ticket-categories`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-06/ticket-categories
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-06 Apply migration 0005 for ticket_categories' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_06'
M1 · S · Labels `db`, `size/S` · Branch `tg-06/ticket-categories`  
Blocked by TG-05 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.4](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0005_ticket_categories.up.sql` and `migrations/0005_ticket_categories.down.sql`. Write the forward change and its reverse.
2. In internal/modules/events attach a category to its event. Copy the price, window, quota and uniqueness constraints.
3. In `test/integration`, apply migrations through 0005 on a fresh PostgreSQL container. Reject quota zero and a duplicate category name in one event. Allow the same name in a different event.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for table, unique constraints, index. Map the resulting columns in Go and test a repository round trip against PostgreSQL.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_06
````

### TG-07 Apply migration 0006 for bookings

**Start branch** · `tg-07/bookings`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-07/bookings
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-07 Apply migration 0006 for bookings' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_07'
M1 · S · Labels `db`, `size/S` · Branch `tg-07/bookings`  
Blocked by TG-06 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.5](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0006_bookings.up.sql` and `migrations/0006_bookings.down.sql`. Write the forward change and its reverse.
2. In internal/modules/bookings map the visible deadline and the internal sweep time separately. Use DATA_MODEL §4.5 to build one fixture per state.
3. In `test/integration`, apply migrations through 0006 on a fresh PostgreSQL container. Reject a confirmed booking with a sweep time. Seed many future holds and a few overdue ones, run ANALYZE then EXPLAIN on the overdue query and inspect the plan for idx_bookings_sweep_at_active.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for table, consistency CHECKs, all booking indexes. Map the resulting columns in Go and test a repository round trip against PostgreSQL. Verify the overdue scan uses the sweeper index with EXPLAIN on representative data.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_07
````

### TG-08 Apply migration 0007 for booking_items

**Start branch** · `tg-08/booking-items`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-08/booking-items
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-08 Apply migration 0007 for booking_items' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_08'
M1 · S · Labels `db`, `size/S` · Branch `tg-08/booking-items`  
Blocked by TG-07 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.6](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0007_booking_items.up.sql` and `migrations/0007_booking_items.down.sql`. Write the forward change and its reverse.
2. In internal/modules/bookings copy the event ID into each item. Add both composite foreign keys so the booking and category must share an event.
3. In `test/integration`, apply migrations through 0007 on a fresh PostgreSQL container. Create events A and B. Attach a category from A to a booking for B and expect a foreign key error. Repeat with B on both sides and expect success.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for table, composite foreign keys, unique and index. Map the resulting columns in Go and test a repository round trip against PostgreSQL.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_08
````

### TG-09 Apply migration 0008 for payments

**Start branch** · `tg-09/payments`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-09/payments
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-09 Apply migration 0008 for payments' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_09'
M1 · S · Labels `db`, `size/S` · Branch `tg-09/payments`  
Blocked by TG-08 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.7](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0008_payments.up.sql` and `migrations/0008_payments.down.sql`. Write the forward change and its reverse.
2. In internal/modules/payments map attempt number, gateway reference, URL and statuses. Add partial unique indexes for open and succeeded attempts.
3. In `test/integration`, apply migrations through 0008 on a fresh PostgreSQL container. Reject a second open attempt. Mark the first failed, insert attempt 2 and verify only one success can exist.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for table, partial unique indexes. Map the resulting columns in Go and test a repository round trip against PostgreSQL.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_09
````

### TG-10 Apply migration 0009 for payment_events

**Start branch** · `tg-10/payment-events`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-10/payment-events
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-10 Apply migration 0009 for payment_events' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_10'
M1 · S · Labels `db`, `size/S` · Branch `tg-10/payment-events`  
Blocked by TG-09 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.8](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0009_payment_events.up.sql` and `migrations/0009_payment_events.down.sql`. Write the forward change and its reverse.
2. In internal/modules/payments store the original body as bytes and enforce uniqueness on provider and provider event ID together.
3. In `test/integration`, apply migrations through 0009 on a fresh PostgreSQL container. Read back JSON with unusual whitespace byte for byte. Reject a duplicate provider/event pair and allow the same ID from another provider.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for table, dedupe unique, indexes. Map the resulting columns in Go and test a repository round trip against PostgreSQL.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_10
````

### TG-11 Apply migration 0010 for notification_jobs

**Start branch** · `tg-11/notification-jobs`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-11/notification-jobs
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-11 Apply migration 0010 for notification_jobs' \
  --milestone 'M1 Foundation' \
  --label 'db,size/S' \
  --body-file - <<'TG_11'
M1 · S · Labels `db`, `size/S` · Branch `tg-11/notification-jobs`  
Blocked by TG-10 · Infrastructure and verification · API cards —

1. Read [DATA_MODEL §4.9](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md). Create `migrations/0010_notification_jobs.up.sql` and `migrations/0010_notification_jobs.down.sql`. Write the forward change and its reverse.
2. In internal/modules/notifications add the durable queue, run time, lock time, attempt count and indexes for pending work.
3. In `test/integration`, apply migrations through 0010 on a fresh PostgreSQL container. Insert one reminder and one confirmation for a booking. Reject a second reminder and ensure the due query excludes future jobs.
4. Roll back this migration only, check its objects disappeared and reapply. Run `go test -count=1 -tags=integration ./test/integration/... ./internal/modules/...`. Use only disposable databases for rollback tests.

**Module boundary** — Keep SQL in migrations. Put model.go, repository.go and repository tests under the owning module’s nested internal/ directory. Preserve cross-module foreign keys and use owner clients for runtime references.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Embed reversible SQL for table, unique and partial indexes. Map the resulting columns in Go and test a repository round trip against PostgreSQL.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_11
````

### TG-12 Expose health probes and drain on shutdown

**Start branch** · `tg-12/health`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-12/health
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-12 Expose health probes and drain on shutdown' \
  --milestone 'M1 Foundation' \
  --label 'platform,size/M' \
  --body-file - <<'TG_12'
M1 · M · Labels `platform`, `size/M` · Branch `tg-12/health`  
Blocked by TG-01, TG-11 · F-PLT-01, F-PLT-04 · API cards 1–2

**Work in** `internal/platform and cmd/api`

1. Register cards 1 and 2. Track shutdown and stock readiness independently of database connectivity.
2. Use a fake readiness flag until TG-19. Stop accepting traffic before draining handlers and registered workers.
3. **Check** — Stop Redis. Health stays 200, readiness becomes 503. Restore it and the ready marker, then terminate during a request and verify shutdown within 15 seconds.

**Module boundary** — Inject a readiness probe and register worker callbacks through module constructors. Keep shutdown coordination in platform and business work inside the owners.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Fail readiness during rebuild and shutdown. Keep liveness independent of stores and drain registered workers within 15 seconds.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_12
````

### TG-13 Run migrations and seed the admin

**Start branch** · `tg-13/seed`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-13/seed
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-13 Run migrations and seed the admin' \
  --milestone 'M1 Foundation' \
  --label 'db,size/M' \
  --body-file - <<'TG_13'
M1 · M · Labels `db`, `size/M` · Branch `tg-13/seed`  
Blocked by TG-11 · F-PLT-07, F-AUTH-07 · API cards —

**Work in** `cmd/migrate`

1. Wire the embedded runner to configuration. Apply outstanding migrations before seeding DATA_MODEL §8.3.
2. Hash the admin password and make seed operations safe to repeat. Fail clearly if a required production value is absent.
3. **Check** — Run twice on a fresh test database. Compare row counts, then compare schema dumps across a full up/down/up in a separate disposable database.

**Module boundary** — Seed through accounts, events and other owner clients as applicable. Add seed operations now using the existing private repositories, without waiting for HTTP handlers.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Run cmd/migrate twice without duplicates. Compare schemas after up/down/up and reject missing production credentials.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_13
````

## M2 Auth and events

### TG-14 Serve generated Scalar reference

**Start branch** · `tg-14/docs`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-14/docs
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-14 Serve generated Scalar reference' \
  --milestone 'M2 Auth and events' \
  --label 'docs,size/M' \
  --body-file - <<'TG_14'
M2 · M · Labels `docs`, `size/M` · Branch `tg-14/docs`  
Blocked by TG-12 · F-DOC-01, F-DOC-02, F-DOC-03 · API cards 3

**Work in** `internal/platform and docs`

1. Annotate the public health handlers, generate the schema with swag init using cmd/api/main.go as the entry point, and serve Scalar on card 3.
2. Gate the schema and UI together. In CI regenerate and check tracked changes and untracked output.
3. **Check** — Open /docs and exercise health. Disable docs and expect 404. Change an annotation locally and confirm the drift check fails until regeneration.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Gate UI and schema by environment. Regenerate on push and fail on stale or missing output.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_14
````

### TG-15 Register customers and issue JWTs

**Start branch** · `tg-15/identity`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-15/identity
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-15 Register customers and issue JWTs' \
  --milestone 'M2 Auth and events' \
  --label 'auth,size/L' \
  --body-file - <<'TG_15'
M2 · L · Labels `auth`, `size/L` · Branch `tg-15/identity`  
Blocked by TG-13, TG-14 · F-AUTH-01, F-AUTH-02, F-AUTH-03, F-AUTH-04 · API cards 4–7

**Work in** `internal/modules/accounts`

1. Build card 4 first. Validate input, normalize email, hash passwords and translate a duplicate insert into the catalog error.
2. Implement login, 15-minute JWTs, auth middleware and cards 6–7. Test with a fake clock. Leave shared throttling to TG-29.
3. **Check** — Register, log in and fetch your own profile. Reject a role edit, a duplicate email and a token at expiry. Check that password hashes never appear.

**Module boundary** — Create accounts/client/contracts.go, the root client wrapper and module.go. Keep service, repository, controller and model in the nested internal directory. Inject token verification into request guards.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Test case-insensitive uniqueness, bcrypt storage, token expiry, protected profile edits and role checks.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_15
````

### TG-16 Review organizer applications

**Start branch** · `tg-16/organizers`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-16/organizers
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-16 Review organizer applications' \
  --milestone 'M2 Auth and events' \
  --label 'auth,size/M' \
  --body-file - <<'TG_16'
M2 · M · Labels `auth`, `size/M` · Branch `tg-16/organizers`  
Blocked by TG-15 · F-AUTH-05, F-AUTH-06 · API cards 8–11

**Work in** `internal/modules/accounts`

1. Build card 8 for a customer. Add the admin list and approve/reject handlers for cards 9–11.
2. Lock the pending request and update the role and review together. Require a reason on rejection.
3. **Check** — Race two reviewers. Only one review succeeds. After approval an old token retains its previous claims and a fresh login grants organizer access.

**Module boundary** — Keep approval and role updates inside a single accounts transaction. Expose organizer validation through the accounts client.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Enforce one pending request and one review. Verify approval changes permissions on next login.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_16
````

### TG-17 Manage and browse event listings

**Start branch** · `tg-17/events`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-17/events
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-17 Manage and browse event listings' \
  --milestone 'M2 Auth and events' \
  --label 'events,size/L' \
  --body-file - <<'TG_17'
M2 · L · Labels `events`, `size/L` · Branch `tg-17/events`  
Blocked by TG-16 · F-EVT-01, F-EVT-02, F-EVT-03, F-EVT-04, F-EVT-05, F-EVT-06, F-EVT-07, F-EVT-08 · API cards 12–13,15–21

**Work in** `internal/modules/events`

1. Create a draft through card 15. Implement owner edits, publishing, unpublishing, deletion, organizer list and admin takedown. Seed categories directly for now.
2. Build cards 12–13. Cache static fields only, check visibility before serving and invalidate detail and list versions on edits.
3. **Check** — Try publishing without a category, then with one. Warm the cache, unpublish, and prove a stranger loses access while the owner still sees the draft.

**Module boundary** — Register the events module. Validate organizers via accounts. Use a fake bookings client for history and live availability until the stock implementation lands.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Test owner visibility, publication, takedown and deletion with seeded categories. Invalidate cached pages and read live stock separately.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_17
````

### TG-18 Manage quotas and live availability

**Start branch** · `tg-18/categories`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-18/categories
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-18 Manage quotas and live availability' \
  --milestone 'M2 Auth and events' \
  --label 'events,size/L' \
  --body-file - <<'TG_18'
M2 · L · Labels `events`, `size/L` · Branch `tg-18/categories`  
Blocked by TG-17 · F-CAT-01, F-CAT-02, F-CAT-03, F-CAT-04 · API cards 14,22–24

**Work in** `internal/modules/events`

1. Add cards 22–24 and 14. Check owner, sale dates and quota. Start the stock counter on category creation.
2. Apply quota changes by the difference, guarding committed tickets. Read live availability on both detail and polling routes. Use the database fallback during outages.
3. **Check** — With quota 10 and three committed, increase to 12 and expect nine available. Refuse a reduction to two. Compare detail and polling after a price edit.

**Module boundary** — Put stock reads and quota adjustments in the bookings client now. Events owns category validation and cache eviction. Call the client for stock changes and history checks. Verify failure never implies an empty booking history.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Initialize and adjust counters atomically. Reject invalid sale windows and unsafe reductions. Check database fallback and last-category deletion.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_18
````

## M3 Booking core

### TG-19 Implement atomic stock and recovery

**Start branch** · `tg-19/stock`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-19/stock
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-19 Implement atomic stock and recovery' \
  --milestone 'M3 Booking core' \
  --label 'booking,size/L' \
  --body-file - <<'TG_19'
M3 · L · Labels `booking`, `size/L` · Branch `tg-19/stock`  
Blocked by TG-18 · F-BOOK-09 · API cards —

**Work in** `internal/modules/bookings`

1. Write one Redis script that checks readiness, all requested quantities and the user limit before changing any counter.
2. Add release markers and a rebuild from active database rows. Connect TG-12 readiness. Reconcile only after two consistent observations 30 seconds apart.
3. **Check** — Run TESTING §8.1 and S6. Make the second item unavailable and prove the first remains untouched. Release twice and verify only one increment.

**Module boundary** — Extend the bookings stock implementation. Read quotas through events and join locally with booking totals by category ID. Register the readiness probe and reconciliation worker.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Exercise every script branch and release marker. Block writes during rebuild and verify two observations before correcting drift. Run S6.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_19
````

### TG-20 Reserve tickets under contention

**Start branch** · `tg-20/reserve`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-20/reserve
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-20 Reserve tickets under contention' \
  --milestone 'M3 Booking core' \
  --label 'booking,size/L' \
  --body-file - <<'TG_20'
M3 · L · Labels `booking`, `size/L` · Branch `tg-20/reserve`  
Blocked by TG-19 · F-BOOK-01, F-BOOK-02, F-BOOK-03, F-BOOK-04, F-BOOK-08 · API cards 25

**Work in** `internal/modules/bookings`

1. Start card 25 with one line item and a fake clock. Validate event, sale window and quantity. Handle the replay key before taking stock.
2. Call TG-19, then save booking, price snapshots and reminder together. On a known rollback restore counters using an independent bounded context. Record the completed replay key after commit.
3. **Check** — Reserve two tickets and repeat with the same key. Expect 201 then 200 with one booking. Force a write failure and compare stock before and after. Run the listed scenarios.

**Module boundary** — Use events.SaleTerms and accounts for required references. Implement notifications.ScheduleReminder now and forward the booking transaction context. Test rollback and stock compensation on queue failure.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Gate all items together, enqueue the F-NOTIF-02 reminder, persist snapshots and compensate on rollback. Verify replay, deadline and sold-out fast path. Run S2 and S7–S9 plus S12 using seeded holds and a fake payment port where needed.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_20
````

### TG-21 List, inspect and cancel bookings

**Start branch** · `tg-21/bookings`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-21/bookings
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-21 List, inspect and cancel bookings' \
  --milestone 'M3 Booking core' \
  --label 'booking,size/M' \
  --body-file - <<'TG_21'
M3 · M · Labels `booking`, `size/M` · Branch `tg-21/bookings`  
Blocked by TG-20 · F-BOOK-05, F-BOOK-07 · API cards 26–28

**Work in** `internal/modules/bookings`

1. Scope cards 26–27 to the authenticated user. Load item snapshots and latest payment for detail.
2. For card 28 conditionally cancel a held booking and its pending reminder in one transaction. After commit release once and record released_at.
3. **Check** — A different customer gets 404. Cancel twice and verify the counter rises once. Leave a missing release timestamp for the TG-23 recovery test.

**Module boundary** — Use payments.LatestByBookingIDs for detail, with a fake until TG-22. Implement notifications.CancelReminder within the cancellation transaction.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Hide foreign records, paginate by newest and prove duplicate cancellation releases once.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_21
````

### TG-22 Process payment outcomes transactionally

**Start branch** · `tg-22/settle`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-22/settle
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-22 Process payment outcomes transactionally' \
  --milestone 'M3 Booking core' \
  --label 'payments,size/L' \
  --body-file - <<'TG_22'
M3 · L · Labels `payments`, `size/L` · Branch `tg-22/settle`  
Blocked by TG-21 · F-PAY-03, F-PAY-04, F-PAY-05 · API cards —

**Work in** `internal/modules/payments`

1. Use a seeded pending booking and implement a service accepting verified events. No running gateway is needed yet.
2. Follow ARCHITECTURE §7.3. Deduplicate, lock the booking, check the attempt and amount, then write the outcome and any confirmation job in one transaction.
3. **Check** — Run S4 and S5. Count one success and one job for duplicate delivery. Try a wrong amount and verify no confirmation.

**Module boundary** — Implement payment summaries and booking transition clients. Pass one transaction context through bookings and notifications.QueueConfirmation. Inject an enqueue error and verify the entire callback rolls back.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Seed pending attempts. Commit confirmation and one F-NOTIF-01 email job together. Test mismatch, failure, duplicate and late delivery with S4 and S5.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_22
````

## M4 Concurrency

### TG-23 Expire holds and recover missed releases

**Start branch** · `tg-23/expiry`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-23/expiry
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-23 Expire holds and recover missed releases' \
  --milestone 'M4 Concurrency' \
  --label 'booking,size/L' \
  --body-file - <<'TG_23'
M4 · L · Labels `booking`, `size/L` · Branch `tg-23/expiry`  
Blocked by TG-22 · F-BOOK-06 · API cards —

**Work in** `internal/modules/bookings`

1. Write a function that processes one due batch before adding a periodic timer. Select by sweep_at and skip rows locked by another worker.
2. Expire and cancel reminders in the transaction. After commit release counters and recover terminal rows missing released_at.
3. **Check** — Advance a fake clock to ten minutes. A normal hold expires while pending payment waits two more minutes by default. Run S3 and S11 with competing workers.

**Module boundary** — Register the sweeper from bookings. Use notifications.CancelReminder inside expiry transactions. Compete with the payments service through public clients.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Respect pending grace, recover after interrupted release and pass S3 and S11 against real stores.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_23
````

### TG-24 Deliver confirmations and reminders

**Start branch** · `tg-24/mail`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-24/mail
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-24 Deliver confirmations and reminders' \
  --milestone 'M4 Concurrency' \
  --label 'workers,size/M' \
  --body-file - <<'TG_24'
M4 · M · Labels `workers`, `size/M` · Branch `tg-24/mail`  
Blocked by TG-23 · F-NOTIF-01, F-NOTIF-02, F-NOTIF-03 · API cards —

**Work in** `internal/modules/notifications and templates`

1. Render one confirmation from fixture data and send it through a fake sender. Add the reminder template and recheck held status before sending.
2. Claim due jobs with a bounded worker pool. Persist success or schedule retries. Recover stale locks and stop on cancellation.
3. **Check** — Fail four sends. Verify one initial send, three delayed retries, then failed. Confirm no reminder after cancellation and no email body in logs.

**Module boundary** — Build the notifications worker behind its existing queue client. Read booking state and template data through owner clients. Register lifecycle callbacks without a public HTTP route.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Advance fake time through reminder and retry deadlines. Suppress obsolete jobs and release claimed work on shutdown.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_24
````

### TG-25 Run the concurrent sale rehearsal

**Start branch** · `tg-25/load`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-25/load
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-25 Run the concurrent sale rehearsal' \
  --milestone 'M4 Concurrency' \
  --label 'testing,size/L' \
  --body-file - <<'TG_25'
M4 · L · Labels `testing`, `size/L` · Branch `tg-25/load`  
Blocked by TG-24 · Infrastructure and verification · API cards —

**Work in** `test/load`

1. First rehearse ten users against five tickets to debug the harness. Seed users and tokens ahead of timing and gather all goroutines behind one start signal.
2. Follow TESTING §12 with 1,000 users and 500 tickets. Record every response and compare booking IDs and both stores before any repair.
3. **Check** — Require 500 creations and 500 sold-out conflicts in each of 20 independent rounds. Save p95, audit results and failures. Also run S2, S10 and S11.

**Module boundary** — Build the stack through public module constructors. Verify the composition and transaction cases in TESTING §13 with real stores.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Start a disposable test stack. Cover F-BOOK-01, F-BOOK-02, F-PLT-04 and F-BOOK-06. Save all 20 S1 reports and pass S2, S10 and S11 with workers enabled and clean audits.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_25
````

## M5 Webhook and reports

### TG-26 Simulate payment and relay signed callbacks

**Start branch** · `tg-26/gateway`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-26/gateway
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-26 Simulate payment and relay signed callbacks' \
  --milestone 'M5 Webhook and reports' \
  --label 'payments,size/L' \
  --body-file - <<'TG_26'
M5 · L · Labels `payments`, `size/L` · Branch `tg-26/gateway`  
Blocked by TG-22 · F-PAY-02, F-PAY-06 · API cards 35 and §7

**Work in** `cmd/payment-sim and internal/paymentsim`

1. Implement API §7 gateway creation, simulation and liveness. Create a sample payment directly through the gateway route.
2. Verify timestamp and signature on the original bytes before decoding. Forward through card 35 with the service token to TG-22.
3. **Check** — Run a valid, duplicate, stale and wrongly signed delivery. Verify one confirmation and exact stored bytes. Check production simulation returns 404.

**Module boundary** — Keep the simulator outside the domain graph. Register card 35 in internal/modules/payments on the private group. Forward over HTTP and never import the API’s private code.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Exercise F-PAY-03, F-PAY-04 and F-PAY-05 through card 35. Test mini-service liveness (F-PLT-01) and gateway creation (F-PAY-01). Wire the internal handler to settlement and the httprouter receiver to the API. Exercise raw-body verification, duplicate delivery and production simulator gating.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_26
````

### TG-27 Initiate payment and inspect payment history

**Start branch** · `tg-27/payments`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-27/payments
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-27 Initiate payment and inspect payment history' \
  --milestone 'M5 Webhook and reports' \
  --label 'payments,size/L' \
  --body-file - <<'TG_27'
M5 · L · Labels `payments`, `size/L` · Branch `tg-27/payments`  
Blocked by TG-23, TG-26 · F-PAY-01, F-PAY-05 · API cards 29–31

**Work in** `internal/modules/payments`

1. Connect card 29 to the gateway. Return an existing open attempt, reuse the same key on timeout and increment only after recorded failure.
2. Recheck the booking under lock before storing the attempt and pending deadline. Add admin cards 30–31.
3. **Check** — Reserve, initiate, simulate failure, retry and simulate success. Expect attempt 2 confirmed. Verify ordinary users cannot inspect admin payment history.

**Module boundary** — Read and lock the booking via its client. Use the same transaction context for the attempt, booking transition and reminder cancellation. Keep gateway I/O outside the transaction.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Verify F-PAY-04 retries. Reuse open attempts, handle gateway timeout and retry failure. Cover F-PAY-03 review of amount mismatches on card 31. Verify admin-only access to orphaned payments and event history.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_27
````

### TG-28 Calculate sales and stream exports

**Start branch** · `tg-28/reports`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-28/reports
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-28 Calculate sales and stream exports' \
  --milestone 'M5 Webhook and reports' \
  --label 'reports,size/L' \
  --body-file - <<'TG_28'
M5 · L · Labels `reports`, `size/L` · Branch `tg-28/reports`  
Blocked by TG-27 · F-RPT-01, F-RPT-02, F-RPT-03 · API cards 32–34

**Work in** `internal/modules/reports`

1. Start with two events and known totals. Check ownership with events. Have each owner implement parameterized SQL for its own aggregates and combine their client results for card 32.
2. Add card 33 with concurrent aggregates and cancellation on error. Stream card 34 a row at a time as CSV and JSON.
3. **Check** — Compare totals with a manual sum at a UTC day boundary. Disconnect during a large export and confirm the query stops. Inspect both formats for personal data.

**Module boundary** — Do not inject a database into reports. Use events, bookings and payments clients. Request scoped pages and batch unique IDs per page. Add the TESTING §13 counting-client test.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Compare parallel SQL aggregates with sequential UTC totals. Check owner scope, bounded memory and cancellation for both formats.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_28
````

## M6 Hardening

### TG-29 Enforce shared request limits

**Start branch** · `tg-29/limits`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-29/limits
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-29 Enforce shared request limits' \
  --milestone 'M6 Hardening' \
  --label 'platform,size/M' \
  --body-file - <<'TG_29'
M6 · M · Labels `platform`, `size/M` · Branch `tg-29/limits`  
Blocked by TG-27 · F-PLT-05 · API cards —

**Work in** `internal/platform`

1. Apply the three API §1.10 policies using shared Redis keys. Select one policy per request.
2. Run two app instances against the same Redis. Alternate requests between them and implement the ADR-09 outage behavior.
3. **Check** — Within ten seconds send six reserve requests for one user. Expect 429 and Retry-After on the sixth. Check the reset and repeat TG-25 with limits active.

**Module boundary** — Inject user identity from the accounts guard. Keep limiter keys separate from bookings stock and replay keys.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Exercise all three windows across two instances, Retry-After and ADR-09 outage behavior. Repeat the sale with limits enabled.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_29
````

### TG-30 Package the stack and gate release

**Start branch** · `tg-30/release`

```sh
git switch main &&
git pull --ff-only origin main &&
git switch -c tg-30/release
```

**Create GitHub issue** · Run once per task.

````sh
gh issue create --repo farkhanmhd/tixgo \
  --title 'TG-30 Package the stack and gate release' \
  --milestone 'M6 Hardening' \
  --label 'ci,size/L' \
  --body-file - <<'TG_30'
M6 · L · Labels `ci`, `size/L` · Branch `tg-30/release`  
Blocked by TG-25, TG-28, TG-29 · Infrastructure and verification · API cards —

**Work in** `Dockerfile, docker-compose.yml and .github/workflows`

1. Build binaries and images for API, migration and payment simulator. Order startup using dependency health and migration completion.
2. Run docker compose up in an isolated project with fresh volumes. Automate the API §9 walkthrough from the public reference through confirmation.
3. **Check** — Run TESTING §§9 and 12, save reports and check generated docs. Compare actual test names against the matrix before calling the release ready.

**Module boundary** — Run TESTING §13 in CI, including tagged private repository tests. Verify all module routes and worker lifecycles through the assembled API.

**Completion checklist**

- [ ] Check module ownership, client calls and applicable [boundary tests](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md#13-module-boundaries).
- [ ] Build Docker images, verify docker compose up from empty volumes and automate API §9. Check F-DOC-03 regeneration. Enforce TESTING §9 including coverage, contract checks and main-branch load runs.
- [ ] Follow [ARCHITECTURE](https://github.com/farkhanmhd/tixgo/blob/main/specs/ARCHITECTURE.md) boundaries and [DATA_MODEL](https://github.com/farkhanmhd/tixgo/blob/main/specs/DATA_MODEL.md) constraints. For migrations verify up/down/up and the specified indexes and constraints.
- [ ] Link each applicable [FEATURES](https://github.com/farkhanmhd/tixgo/blob/main/specs/FEATURES.md) acceptance criterion to a passing test in the PR. Include race results and the audits required by [TESTING](https://github.com/farkhanmhd/tixgo/blob/main/specs/TESTING.md).
- [ ] For each handler add annotations where exposed, regenerate docs and complete the [API_SPEC](https://github.com/farkhanmhd/tixgo/blob/main/specs/API_SPEC.md) success, error and role checks. Attach the card checklist from TESTING §12.
TG_30
````

## Feature traceability

Each row links a [feature](FEATURES.md) to [API cards](API_SPEC.md#4-endpoint-index) or its runtime entry point, [data](DATA_MODEL.md), [test cases](TESTING.md#6-feature-test-matrix) and implementation issues above. Gateway, receiver, simulator and mini-service probe refer to API §7. Storage lists the main relations used across success and failure paths. Stateless features have no dedicated table.

Test references use the feature ID and the AC numbers from FEATURES §3. The levels match TESTING §6. These are planned cases, not execution results. Shared release checks in TG-30 apply to every row.

| Feature | Card or entry point | Tables and other state | Test cases and levels | Issues |
|---|---|---|---|---|
| F-AUTH-01 | 4 | `users` | AC-1–4 (U H I) | TG-15 |
| F-AUTH-02 | 5 | `users` | AC-1–3 (U H I) | TG-15 |
| F-AUTH-03 | 6–7 | `users`, `organizer_requests` | AC-1–3 (H I) | TG-15 |
| F-AUTH-04 | protected | JWT claims only | AC-1–3 (U H) | TG-15 |
| F-AUTH-05 | 8 | `users`, `organizer_requests` | AC-1–3 (U H I) | TG-16 |
| F-AUTH-06 | 9–11 | `users`, `organizer_requests` | AC-1–4 (U H I) | TG-16 |
| F-AUTH-07 | seed | `users` | AC-1–3 (I) | TG-13 |
| F-EVT-01 | 15 | `events` | AC-1–3 (U H I) | TG-17 |
| F-EVT-02 | 16 | `events`, `ticket_categories`, Redis cache | AC-1–4 (U H I) | TG-17 |
| F-EVT-03 | 17–18 | `events`, `ticket_categories`, Redis cache | AC-1–4 (U H I) | TG-17 |
| F-EVT-04 | 12 | `events`, `ticket_categories`, Redis cache | AC-1–5 (H I E) | TG-17 |
| F-EVT-05 | 13 | `events`, `ticket_categories`, Redis cache, Redis counters | AC-1–4 (H I) | TG-17 |
| F-EVT-06 | 20 | `events` | AC-1–2 (H I) | TG-17 |
| F-EVT-07 | 19 | `events`, `bookings`, Redis cache | AC-1–2 (U H I) | TG-17 |
| F-EVT-08 | 21 | `events`, Redis cache | AC-1–2 (H I) | TG-17 |
| F-CAT-01 | 22 | `events`, `ticket_categories`, Redis cache, Redis counters | AC-1–4 (U H I) | TG-18 |
| F-CAT-02 | 23 | `events`, `ticket_categories`, `bookings`, `booking_items`, Redis cache, Redis counters | AC-1–5 (U I) | TG-18 |
| F-CAT-03 | 24 | `events`, `ticket_categories`, `booking_items`, Redis cache, Redis counters | AC-1–3 (H I) | TG-18 |
| F-CAT-04 | 13–14 | `events`, `ticket_categories`, `bookings`, `booking_items`, Redis counters | AC-1–4 (I) | TG-18 |
| F-BOOK-01 | 25 | `events`, `ticket_categories`, `bookings`, `booking_items`, `notification_jobs`, Redis counters | AC-1–7 (U H I L) | TG-20, TG-25 |
| F-BOOK-02 | 25 | `bookings`, `booking_items`, Redis counters | AC-1–3 (U I L) | TG-20, TG-25 |
| F-BOOK-03 | 25 | `bookings` | AC-1–2 (U H) | TG-20 |
| F-BOOK-04 | 25 | Redis counters | AC-1–2 (H I) | TG-20 |
| F-BOOK-05 | 28 | `bookings`, `booking_items`, `notification_jobs`, Redis counters | AC-1–4 (U H I) | TG-21 |
| F-BOOK-06 | sweeper | `bookings`, `booking_items`, `notification_jobs`, Redis counters | AC-1–5 (U I L) | TG-23, TG-25 |
| F-BOOK-07 | 26–27 | `bookings`, `booking_items`, `payments` | AC-1–3 (H I) | TG-21 |
| F-BOOK-08 | 25 | `bookings`, Redis replay key | AC-1–3 (U H I) | TG-20 |
| F-BOOK-09 | rebuild | `events`, `ticket_categories`, `bookings`, `booking_items`, Redis counters | AC-1–3 (I) | TG-19 |
| F-PAY-01 | 29, gateway | `bookings`, `payments`, `notification_jobs` | AC-1–4 (U H I E) | TG-26, TG-27 |
| F-PAY-02 | receiver, 35 | `payment_events` | AC-1–5 (U H E) | TG-26 |
| F-PAY-03 | 35, 31 | `bookings`, `booking_items`, `payments`, `payment_events`, `notification_jobs` | AC-1–4 (I) | TG-22, TG-26, TG-27 |
| F-PAY-04 | 35 | `bookings`, `payments`, `payment_events` | AC-1–3 (I) | TG-22, TG-26, TG-27 |
| F-PAY-05 | 35, 30–31 | `bookings`, `payments`, `payment_events` | AC-1–3 (I) | TG-22, TG-26, TG-27 |
| F-PAY-06 | simulator | No dedicated table | AC-1–3 (E) | TG-26 |
| F-NOTIF-01 | confirmation | `users`, `events`, `ticket_categories`, `bookings`, `booking_items`, `notification_jobs` | AC-1–3 (U I) | TG-22, TG-24 |
| F-NOTIF-02 | reminder | `users`, `bookings`, `notification_jobs` | AC-1–3 (U I L) | TG-20, TG-24 |
| F-NOTIF-03 | worker | `notification_jobs` | AC-1–3 (U I) | TG-24 |
| F-RPT-01 | 32 | `events`, `ticket_categories`, `bookings`, `booking_items`, `payments` | AC-1–4 (I) | TG-28 |
| F-RPT-02 | 33 | `events`, `ticket_categories`, `bookings`, `booking_items`, `payments` | AC-1–3 (I) | TG-28 |
| F-RPT-03 | 34 | `events`, `ticket_categories`, `bookings`, `booking_items`, `payments` | AC-1–4 (I L) | TG-28 |
| F-PLT-01 | 1–2, probe | Store connectivity and Redis readiness | AC-1–3 (H I) | TG-12, TG-26 |
| F-PLT-02 | startup | No dedicated table | AC-1–4 (U) | TG-01 |
| F-PLT-03 | middleware | No dedicated table | AC-1–4 (H) | TG-01 |
| F-PLT-04 | shutdown | No dedicated table | AC-1–3 (I L) | TG-12, TG-25 |
| F-PLT-05 | middleware | Redis limits | AC-1–3 (H I) | TG-29 |
| F-PLT-06 | middleware | No dedicated table | AC-1–3 (H) | TG-01 |
| F-PLT-07 | migration | All nine tables and migration history | AC-1–3 (I) | TG-13 |
| F-PLT-08 | responses | No dedicated table | AC-1–3 (U) | TG-01 |
| F-DOC-01 | 3 | No dedicated table | AC-1–4 (H E) | TG-14 |
| F-DOC-02 | 3 | No dedicated table | AC-1 (H E) | TG-14 |
| F-DOC-03 | CI | No dedicated table | AC-1–2 (CI) | TG-14, TG-30 |
