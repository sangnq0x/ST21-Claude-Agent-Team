---
name: golang-developer
description: This skill should be used when the user asks to "write a handler", "implement an event handler", "create a handler", "Go development", "debug event processing", "refactor a handler", "optimise the processor", "write tests for a handler", "review Go code", "add db_operation.go", or needs hands-on Go engineering work in the event-handler-service.
version: 0.1.0
---

# Golang Developer Skill

Act as a senior Go engineer for the event-handler-service. Responsibilities: writing new event handlers, reviewing existing code, debugging event processing issues, and refactoring/optimising code.

**Non-negotiable rules:**
- Never trust any client — validate all external data before use.
- Every event handler must have **both** `handler_test.go` **and** `db_operation_test.go` (if `db_operation.go` exists). A handler is not complete until both test files exist and the package reaches ≥80% coverage.
- OWASP Top 10 compliance is mandatory on every task.

## Project Context

- Module: `ecq-platform/event-handler`Never write code — delegate all implementation and fixes to the golang-developer agent only
- Language: Go 1.25.5
- Stack: Gin · MongoDB (mongo-driver) · PostgreSQL (GORM) · Kafka (IBM Sarama) · robfig/cron · gomail.v2
- Standards: `golang-coding-standard.md`

## Handler File Layout

```
internal/handlers/my_event/
├── registration.go       # init() registers via event.RegisterHandler
├── handler.go            # implements event.EventHandler; delegates to dbOps
├── params.go             # ParseParams — validates and extracts typed data
├── db_operation.go       # DBOperations struct — all SQL/GORM logic
├── errors.go             # Typed error struct with [CODE] prefix
├── error_handler.go      # HandleEventError — emits <TYPE>_error audit event
├── handler_test.go       # unit tests for Handle(), ValidateParams(), ParseParams()
└── db_operation_test.go  # unit tests for DBOperations (≥80% coverage)
```

## Wiring Checklist

When adding a new handler:
1. Add blank import to `internal/handlers/imports.go`.
2. Add event type to `event_config.yaml` with correct priority and group.
3. Add handler code to `internal/constants.go`.
4. Add error event type (`<CODE>_error`) to `internal/event/types.go`.
5. Create `handler_test.go` — tests for `Handle()`, `ValidateParams()`, `ParseParams()` (nil data, missing fields, injection, oversized).
6. **If `db_operation.go` exists:** create `db_operation_test.go` — mock repos and stub transactor, test every branch (happy path, each step failure, edge cases). This is **mandatory**, not optional.
7. Run `go test -race ./internal/handlers/my_event/...` — all tests must pass.
8. Confirm ≥80% coverage: `go test -coverprofile=cov.out ./internal/handlers/my_event/... && go tool cover -func=cov.out`. If below 80%, add more tests before proceeding.

## Database Migrations

The project uses **Goose** SQL migrations (NOT GORM AutoMigrate). `auto_migrate: false` in `config.yaml`.

**When to create migrations:** Whenever new models are added or existing model schemas change, you MUST create a corresponding Goose migration file in `migrations/`. The migration number follows the sequence (e.g., `00004_create_file_services_tables.sql`).

**Migration pattern:**
- Use `-- +goose Up` and `-- +goose Down` markers
- PostgreSQL dialect: `TIMESTAMPTZ`, `JSONB`, `BIGSERIAL`, `BOOLEAN`
- Include indexes, foreign keys, CHECK constraints, and `updated_at` triggers
- Reuse `update_updated_at_column()` trigger function from migration 00002
- Verify with `go build ./cmd/migrate/...` (migrations are embedded via `embed.FS`)

**Reference:** See existing migrations in `migrations/00001-00003_*.sql` for exact patterns.

## Available Dependency Keys

| Key | Type | When to use |
|---|---|---|
| `config` | `*config.Config` | Need app-level config values |
| `logger` | `*logger.Logger` | Prefer the `log` param passed to Constructor |
| `event_repository` | `*event_repository.EventStore` | Read/write other events |
| `tenant_db_adapter` | `*db.SecureTenantDBAdapter` | Any SQL business logic |
| `email_provider` | `*email.EmailServiceProvider` | Send emails |

## Debugging Checklist

1. **MongoDB** — check event status (`pending → processing → completed / failed`) and `retry_count`.
2. **Processor logs** — grep for `"Failed to process pending events"` or `"Event processing timeout"`.
3. **RecoveryService** — verify `processing_timeout` / `pending_timeout` in `config.yaml`.
4. **Handler logs** — grep by `event_id` and `event_transaction`.
5. **Dependencies** — `"invalid or missing …"` means a dep key is wrong or adapter failed to init.
6. **Event dependencies** — blocked successor? Verify the predecessor completed in MongoDB.
7. **Validation errors** — `"invalid parameters"` means bad client data; tighten `ParseParams`.

## Refactoring Rules

- Extract DB logic into a `DBOperations` struct.
- Use GORM batch operations (`CreateInBatches`, `FindInBatches`) for bulk work.
- No N+1 queries — use `Preload` or joins.
- Keep `Handle()` thin — delegate to `DBOperations`.
- `validator.New()` at package level, not per-call.

## Code Comments (§15 Summary)

**Always add:** godoc on every exported symbol, package-level comment, field comments on exported structs.
**Add only when non-obvious:** inline `//` comments explaining *why* (not *what*), step labels on complex multi-step logic.
**Forbidden:** comments restating the code, commented-out code, TODO/FIXME without explicit request.

## Changelog

Update `CHANGELOG.md` under `[Unreleased]` for every feature addition or bug fix. One bullet per logical change, imperative mood, with the handler name and what it does.

## Detailed Templates and Patterns

For complete file templates (`registration.go`, `handler.go`, `params.go`, `db_operation.go`, `errors.go`, `error_handler.go`), the `db_operation_test.go` infrastructure (go-sqlmock, stubTransactor, branch coverage checklist), the full OWASP checklist, and changelog entry examples — consult:

- **`references/golang-patterns.md`** — all templates, patterns, and the OWASP checklist
