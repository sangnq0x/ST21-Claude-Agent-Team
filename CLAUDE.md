# CLAUDE.md — event-handler-service

## Project Overview

**event-handler-service** is the asynchronous event processing backbone of the SHRED ECQ Platform. It receives events from HTTP REST calls or Kafka topics, persists them in MongoDB using an event-sourcing pattern, and dispatches them to typed handlers that apply business logic against a multi-tenant SQL (PostgreSQL) database. A built-in recovery service detects and retries stuck or failed events; a cron scheduler triggers recurring events (e.g. daily cleanup); and an SMTP queue handles outbound email notifications.

Module path: `ecq-platform/event-handler`

---

## Architecture

```
HTTP / Kafka
     │
     ▼
 APIGateway (Gin)          ← internal/gateway/
     │ publishes Event
     ▼
 EventManager              ← internal/event/manager.go
     │ stores in MongoDB
     ▼
 EventStore (MongoDB)      ← internal/event/repository/
     │
     ▼
 Processor workers (N)     ← internal/event/processor.go
     │ claim & dispatch
     ▼
 EventHandler (per type)   ← internal/handlers/<type>/
     │ business logic via GORM
     ▼
 SecureTenantDBAdapter     ← internal/db/
     │ (per-tenant PostgreSQL)
     ▼
 SQL repositories          ← internal/repository/

Side services:
  RecoveryService          ← internal/event/recoverservice.go
  SchedulerService         ← internal/adapters/scheduler.go
  EmailServiceProvider     ← pkg/email/
```

### Dependency injection

All services are wired in `cmd/main.go`. Handlers receive their dependencies through the **registry** (`internal/event/registration.go`) via a `map[string]interface{}` keyed by name:

| Key | Type | Description |
|---|---|---|
| `config` | `*config.Config` | Application config |
| `logger` | `*logger.Logger` | Structured logger |
| `event_repository` | `*event_repository.EventStore` | MongoDB event store |
| `tenant_db_adapter` | `*db.SecureTenantDBAdapter` | Per-tenant PostgreSQL adapter |
| `email_provider` | `*email.EmailServiceProvider` | SMTP queue |
| `kafka_producer` | `*adapters.KafkaProducer` | Kafka message producer |
| `storage_provider` | `*storage.StorageProvider` | S3/local file storage |
| `fuzzing_management_client` | `*adapters.FuzzingManagementClient` | External fuzzing-management HTTP client |

### Command vs Domain Event Pattern

The service uses a deliberate two-event pattern. **Do NOT merge command handlers with domain event handlers.**

| Command (imperative) | Domain Event (past tense) | Dependency |
|---|---|---|
| `project.create` | `project.created` | `project.created` depends on `project.create` |
| `project.update` | `project.updated` | `project.updated` depends on `project.update` |
| `project.delete` | `project.deleted` | `project.deleted` depends on `project.delete` |
| `project.archive` | `project.archived` | `project.archived` depends on `project.archive` |
| `project.member_add` | `project.member_added` | `project.member_added` depends on `project.member_add` |
| `project.member_remove` | `project.member_removed` | `project.member_removed` depends on `project.member_remove` |

**How it works:**

1. **Command handler** (`project.create`) — executes core business logic (DB inserts, validations)
2. **Domain event handler** (`project.created`) — publishes Kafka notification to `shred.projects.project.created` for downstream services

**Why they are separate:**

- **Future complex work** — domain event handlers will grow to call external APIs, send emails, generate reports, and trigger other side effects
- **Multiple downstream consumers** — different services will react to domain events independently
- **Failure isolation** — if notification or side-effect work fails, it does not roll back the core DB operation
- **Independent retry** — domain events retry without re-executing the core command

**Rule:** When adding a new entity with CRUD operations, always create both the command handler (e.g. `foo.create`) and the corresponding domain event handler (e.g. `foo.created`) as separate packages with a dependency in `event_config.yaml`.

---

## Tech Stack

| Concern | Library |
|---|---|
| Language | Go 1.25.5 |
| HTTP framework | Gin (`github.com/gin-gonic/gin`) |
| Event store | MongoDB (`go.mongodb.org/mongo-driver`) |
| Business DB | PostgreSQL via GORM (`gorm.io/gorm`, `gorm.io/driver/postgres`) |
| Message queue | Kafka (`github.com/IBM/sarama`) |
| Scheduling | `github.com/robfig/cron/v3` |
| Email | `gopkg.in/gomail.v2` |
| JWT | `github.com/golang-jwt/jwt/v5` |
| Validation | `github.com/go-playground/validator/v10` |
| AWS SDK | `github.com/aws/aws-sdk-go` (S3 storage) |
| Config | `gopkg.in/yaml.v3` |

---

## Directory Structure

| Directory | Purpose |
|---|---|
| `cmd/main.go` | Entry point & application lifecycle wiring |
| `internal/adapters/` | External integrations (cron scheduler, Kafka producer, fuzzing-management HTTP client) |
| `internal/config/` | Config structs & YAML loader |
| `internal/db/` | Database adapters: interfaces, MongoDB adapter, SecureTenantDBAdapter (per-tenant PostgreSQL routing) |
| `internal/event/` | Core event engine: manager (orchestration), processor (claim & dispatch), recovery service, handler registry, monitoring, error handling, config loader, MongoDB event store |
| `internal/gateway/` | Gin HTTP server, JWT auth, Kafka consumer, SASL/SCRAM auth, request logging, rate limiting |
| `internal/handlers/` | Event handler packages (one per event type), registered via blank-imports in `imports.go` |
| `internal/models/` | GORM model structs |
| `internal/repository/` | SQL repositories (tenant, project, file, etc.) |
| `internal/utils/` | Encryption, regex, random helpers |
| `pkg/` | Shared libraries: email (SMTP + async queue), logger, metrics, mongoutil, monitoring, storage (local & S3), tracing, validation |
| `migrations/` | SQL migration files (Goose format) |
| Root configs | `config.yaml` (main config), `event_config.yaml` (event priorities & dependencies), Dockerfiles, docker-compose files |

---

## Build & Run

### Local (binary)

```bash
# Download dependencies
go mod download

# Build
go build -o event-handler ./cmd/main.go

# Run (requires config.yaml and event_config.yaml in working directory)
./event-handler

# Override event config path
EVENT_CONFIG_PATH=/path/to/event_config.yaml ./event-handler

# Override main config path
CONFIG_PATH=/path/to/config.yaml ./event-handler
```

### Docker

```bash
# Production image
docker build -f Dockerfile -t event-handler:latest .

# Debug image (includes wkhtmltopdf and extra tooling)
docker build -f Dockerfile.debug -t event-handler:debug .
```

### Docker Compose

```bash
# Production
docker-compose up -d

# Debug (exposes delve on port 4020)
docker-compose -f docker-compose.debug.yaml up -d

# View logs
docker-compose logs -f event-handler
```

### Health probes

| Endpoint | Port | Purpose |
|---|---|---|
| `GET /health` | 8081 | Combined health |
| `GET /ready` | 8081 | Readiness probe |
| `GET /live` | 8081 | Liveness probe |

---

## Configuration

The service uses two YAML config files:

| File | Purpose |
|---|---|
| `config.yaml` | System, SMTP, MongoDB, SQL, API Gateway, Processor, Recovery, Monitoring, Kafka, Scheduler, Security, Storage, External Services |
| `event_config.yaml` | Event priorities, processing groups, inter-event dependencies, global rules |

### Key environment variables

| Variable | Default | Description |
|---|---|---|
| `CONFIG_PATH` | `./config.yaml` | Path to main config |
| `EVENT_CONFIG_PATH` | `./event_config.yaml` | Path to event config |
| `ENVIRONMENT` | `development` | `development` / `staging` / `production` |
| `LOG_LEVEL` | `debug` | `debug` / `info` / `warn` / `error` |
| `MONGODB_URI` | — | MongoDB connection string |
| `MONGODB_DATABASE` | — | MongoDB database name |
| `API_HOST` | `0.0.0.0` | HTTP listen address |
| `API_PORT` | `8080` | HTTP listen port |
| `JWT_SECRET` | — | JWT signing secret |
| `SMTP_HOST` | — | SMTP server hostname |
| `SMTP_PORT` | `587` | SMTP server port |
| `SMTP_USERNAME` | — | SMTP auth username |
| `SMTP_PASSWORD` | — | SMTP auth password |
| `SMTP_FROM_ADDRESS` | — | Sender email address |
| `SMTP_INSECURE_SKIP_VERIFY` | `false` | Skip TLS certificate verification |
| `AUTH_ENABLED` | `true` | Enable API authentication |
| `KAFKA_BROKERS` | — | Comma-separated broker list |
| `KAFKA_TOPIC` | — | Kafka topic name |

### Event priorities (`event_config.yaml`)

Priority numbers control processing order within a batch:

- **1–10**: Critical / blocking
- **11–30**: Important
- **31–60**: Standard
- **61–100**: Background / low-priority

---

## Adding a New Event Handler

Follow the pattern established by the existing handlers in `internal/handlers/`.

### 1. Create the handler package

```
internal/handlers/my_event/
├── registration.go      # Registers via event.RegisterHandler in init()
├── handler.go           # Implements event.EventHandler interface
├── params.go            # ParseParams helper for event.Data
├── errors.go            # Custom error types (optional)
└── db_operation.go      # Database operations (optional)
```

### 2. Implement `registration.go`

```go
package my_event

import (
    "ecq-platform/event-handler/internal/event"
    "ecq-platform/event-handler/pkg/logger"
    "fmt"
)

func init() {
    event.RegisterHandler(event.HandlerRegistration{
        EventType:    "my_event",
        Description:  "Handles MyEvent events",
        Dependencies: []string{"tenant_db_adapter"}, // list what you need
        Constructor: func(deps map[string]interface{}, log *logger.Logger) (event.EventHandler, error) {
            // Extract dependencies
            dbAdapter, ok := deps["tenant_db_adapter"].(*db.SecureTenantDBAdapter)
            if !ok {
                return nil, fmt.Errorf("invalid or missing tenant_db_adapter dependency")
            }
            return NewHandler(dbAdapter, log), nil
        },
    })
}
```

### 3. Implement `handler.go`

```go
package my_event

import (
    "context"
    "ecq-platform/event-handler/internal/event"
    "ecq-platform/event-handler/pkg/logger"
    "fmt"
)

type Handler struct{ logger *logger.Logger }

func NewHandler(log *logger.Logger) *Handler {
    return &Handler{logger: log.WithComponent("my_event")}
}

func (h *Handler) Handle(ctx context.Context, evt event.Event) error {
    params, err := ParseParams(evt)
    if err != nil {
        return fmt.Errorf("invalid parameters: %w", err)
    }
    // ... business logic ...
    return nil
}

func (h *Handler) ValidateParams(evt event.Event) error {
    _, err := ParseParams(evt)
    return err
}
```

### 4. Register the package import

Add a blank import in [internal/handlers/imports.go](internal/handlers/imports.go):

```go
import _ "ecq-platform/event-handler/internal/handlers/my_event"
```

### 5. Add to `event_config.yaml`

```yaml
processing_groups:
  - name: "my_group"
    events:
      - event_type: "my_event"
        priority: 50
        description: "Does my thing"
```

---

## Landmark Artifacts (Spec-Driven Development)

Every new feature must follow the landmark workflow. No handler code may be written without the corresponding landmark artifacts in place.

### Landmark Directory Structure

```
docs/landmarks/<feature-name>/
  manifest.yaml              # Index: tracks all stages, handler_dirs, overall status
  01-ba-doc.md               # Stage 1 output (BA_DOC content)
  02-gate1-approval.md       # Gate 1 approval record
  03-implementation-summary.md  # Stage 2 output
  04-gate2-approval.md       # Gate 2 approval record
  05-qc-report.md            # Stage 3 output
  06-manual-testing-report.md   # Stage 4 output (manual testing)
  07-security-report.md      # Stage 5 output
  08-documentation-summary.md   # Stage 6 output
```

### Enforcement Rules

1. **Feature branch required**: Every new feature must be developed on a dedicated branch. Create the branch from the latest `main` before any work begins, using the naming convention `feat/<feature-name>` (e.g. `feat/export-results`). Before creating the branch, ask the user to confirm or adjust the proposed branch name. Do not commit feature work directly to `main` or shared branches.
2. **No handler code without BA_DOC + Gate 1**: Do not create or modify files under `internal/handlers/<new_type>/` unless `docs/landmarks/<feature>/01-ba-doc.md` (status: approved) and `docs/landmarks/<feature>/02-gate1-approval.md` (status: approved) exist.
3. **No QC without Implementation Summary + Gate 2**: Do not run QC (Stage 3) unless `03-implementation-summary.md` and `04-gate2-approval.md` exist with approved status.
4. **No manual testing without QC PASS**: Do not run manual testing (Stage 4) unless `05-qc-report.md` exists with `verdict: pass`.
5. **No security review without manual testing PASS**: Do not run pentester (Stage 5) unless `06-manual-testing-report.md` exists with `verdict: pass`.
6. **Each stage writes its landmark file**: Every workflow stage must write its corresponding landmark file and update `manifest.yaml`.
7. **`handler_dirs` in manifest**: The `manifest.yaml` must list every handler directory the feature produces in its `handler_dirs` field. This is the key link for pre-commit hook and CI enforcement.

### Landmark File Frontmatter

Each landmark file has YAML frontmatter with these fields:
- `landmark: true`
- `feature: <feature-name>`
- `stage: <stage-number>`
- `status: draft | in-progress | approved | completed | cancelled`
- `version: <integer>`
- `created_at: <ISO 8601>`
- `updated_at: <ISO 8601>`
- `depends_on: [<prior landmark files>]`

Gate files additionally have: `approver: <username or role>`
QC/Security files additionally have: `verdict: pass | fail | clean | findings`

### Manual Testing (Stage 4)

After QC passes (Stage 3), the feature must undergo manual end-to-end testing before security review. This stage verifies that handlers work correctly in a running environment with real infrastructure (MongoDB, PostgreSQL, Kafka).

**Process:**

1. **Generate a manual testing plan** for the new feature, following the structure in [`docs/manual-testing-project-management-flow.md`](docs/manual-testing-project-management-flow.md) as a reference template. The plan must include:
   - Prerequisites (service running, databases accessible, health checks passing)
   - Positive test cases: one per handler, exercising the happy path via `POST /api/v1/events/multi`
   - Negative test cases: invalid inputs, validation failures, duplicate operations, constraint violations
   - Security edge cases: missing required fields, SQL injection attempts, oversized fields, nil event data
   - Expected outcomes and verification commands for each test
   - Parameter quick reference table for all new event types
2. **Save the testing plan** to `docs/landmarks/<feature>/06-manual-testing-report.md` with frontmatter status `in-progress`.
3. **Execute the tests** against a running instance of the service. Record pass/fail results for each test case.
4. **Update the landmark file** with results and set `verdict: pass` or `verdict: fail`.

**Landmark file:** `06-manual-testing-report.md` with `verdict: pass | fail`.

---

## Coding Standards

Full details are in [golang-coding-standard.md](golang-coding-standard.md). Key rules:

- **Error wrapping**: always use `fmt.Errorf("context: %w", err)` — never swallow errors.
- **No panic in libraries**: `panic` is only acceptable in `main` for unrecoverable startup failures. Processor goroutines use `recover()` to handle panics gracefully.
- **Structured logging**: use `pkg/logger` exclusively. Attach context with `.WithComponent()`, `.WithContext()`, `.WithTraceID()`. Never use `fmt.Println` or `log.Printf`.
- **Context propagation**: every function that does I/O must accept `context.Context` as its first parameter.
- **Dependency injection over globals**: the only global state is `email.SetGlobalProvider` (intentional) and the handler registry. All other dependencies flow through constructors.
- **Interface boundaries**: handlers implement `event.EventHandler` (`Handle` + `ValidateParams`). Keep handler packages free of framework imports.
- **Code comments**: add godoc to every exported symbol (follow `golang-coding-standard.md` §15); only add inline comments where logic is non-obvious (explain *why*, not *what*); never comment obvious code or code you did not modify.

---

## Changelog

The changelog file is [`CHANGELOG.md`](CHANGELOG.md) at the repository root. It follows the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

### When to update

Update `CHANGELOG.md` as part of **every pull request** that:
- Adds a new feature, handler, config option, or package
- Changes existing behaviour (even if backwards-compatible)
- Fixes a bug
- Removes or deprecates functionality
- Hardens security or fixes a vulnerability

Purely mechanical changes (formatting, typos in comments, dependency bumps with no behaviour change) do not require a changelog entry.

### The six change types

Add your entry under the `[Unreleased]` section using the correct subsection heading:

| Heading | Use for |
|---|---|
| `Added` | New features, handlers, endpoints, configuration options |
| `Changed` | Changes to existing behaviour that are backwards-compatible |
| `Deprecated` | Features that will be removed in a future release |
| `Removed` | Features, handlers, or options that have been deleted |
| `Fixed` | Bug fixes |
| `Security` | Vulnerability fixes, auth hardening, dependency patches for CVEs |

### How to write an entry

Write one bullet per logical change. Be specific enough that someone reading the log six months later understands what changed and why.

Example:
```
### Added
- `export_results` handler (priority 20): exports assessment results to S3 in CSV format; triggered after `score_assessment` completes.
```

### How to release

1. Rename `[Unreleased]` to `[X.Y.Z] - YYYY-MM-DD` using today's date.
2. Add a new empty `[Unreleased]` section above it with all six subsection headings.
3. Tag the commit: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`.
4. Push the tag: `git push origin vX.Y.Z`.

### Semantic versioning guidance

| Change | Version component |
|---|---|
| Breaking change to handler interface, event schema, or API contract | MAJOR (X) |
| New handler, endpoint, or config option (backwards-compatible) | MINOR (Y) |
| Bug fix, security patch, performance improvement | PATCH (Z) |

Start at `0.1.0` during initial development. Move to `1.0.0` when the service is stable for production.

---

## Testing

```bash
# Run all tests
go test ./...

# Run tests with verbose output
go test -v ./...

# Run tests for a specific package
go test ./internal/event/...

# Run a specific test
go test -run TestMyFunction ./internal/handlers/import_participant/...
```

For manual end-to-end verification:

1. Start the service (local or docker-compose).
2. Check health: `curl http://localhost:8081/health`
3. Publish an event via the REST API:
   ```bash
   curl -X POST http://localhost:8080/api/v1/events \
     -H "Content-Type: application/json" \
     -d '{"event_type": "import_participant", "data": {...}}'
   ```
4. Watch logs for processing confirmation.
5. Query MongoDB `events` collection to confirm status transitions: `pending → processing → completed`.

