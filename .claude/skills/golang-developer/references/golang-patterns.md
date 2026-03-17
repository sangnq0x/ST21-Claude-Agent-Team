# Golang Developer — Templates and Patterns

## params.go Template

```go
package my_event

import (
    "fmt"
    "ecq-platform/event-handler/internal/event"
    "github.com/go-playground/validator/v10"
    "github.com/mitchellh/mapstructure"
)

var validate = validator.New()

type Params struct {
    TenantID      string `mapstructure:"tenant_id"      validate:"required,min=1,max=64,alphanum"`
    ParticipantID string `mapstructure:"participant_id" validate:"required,uuid4"`
    Email         string `mapstructure:"email"          validate:"required,email,max=254"`
}

func ParseParams(evt event.Event) (*Params, error) {
    if evt.Data == nil {
        return nil, fmt.Errorf("event data is nil")
    }

    var p Params
    if err := mapstructure.Decode(evt.Data, &p); err != nil {
        return nil, fmt.Errorf("failed to decode params: %w", err)
    }

    if err := validate.Struct(p); err != nil {
        return nil, fmt.Errorf("invalid params: %w", err)
    }

    return &p, nil
}
```

## registration.go Template

```go
package my_event

import (
    "ecq-platform/event-handler/internal/db"
    "ecq-platform/event-handler/internal/event"
    "ecq-platform/event-handler/pkg/logger"
    "fmt"
)

func init() {
    event.RegisterHandler(event.HandlerRegistration{
        EventType:    "my_event",
        Description:  "Short description of what this handler does",
        Dependencies: []string{"tenant_db_adapter"},
        Constructor: func(deps map[string]interface{}, log *logger.Logger) (event.EventHandler, error) {
            dbAdapter, ok := deps["tenant_db_adapter"].(*db.SecureTenantDBAdapter)
            if !ok {
                return nil, fmt.Errorf("invalid or missing tenant_db_adapter dependency")
            }
            return NewHandler(dbAdapter, log), nil
        },
    })
}
```

> **Note:** `registration.go` is excluded from the coverage target. It is the composition root. Leave it untested; do not add a `registration_test.go`.

## handler.go Template

```go
package my_event

import (
    "context"
    "ecq-platform/event-handler/internal/event"
    "ecq-platform/event-handler/pkg/logger"
    "fmt"
)

type Handler struct {
    logger *logger.Logger
    dbOps  *DBOperations
}

func NewHandler(dbAdapter *db.SecureTenantDBAdapter, log *logger.Logger) *Handler {
    return &Handler{
        logger: log.WithComponent("my_event"),
        dbOps:  NewDBOperations(dbAdapter, log),
    }
}

func (h *Handler) Handle(ctx context.Context, evt event.Event) error {
    log := h.logger.WithContext(map[string]interface{}{
        "event_id":          evt.ID.Hex(),
        "event_transaction": evt.EventTransaction,
    })
    log.Info("Processing my_event")

    params, err := ParseParams(evt)
    if err != nil {
        log.Error("Input validation failed", "error", err)
        return fmt.Errorf("invalid parameters: %w", err)
    }

    // business logic delegated to dbOps
    _ = params
    return nil
}

func (h *Handler) ValidateParams(evt event.Event) error {
    _, err := ParseParams(evt)
    return err
}
```

## db_operation.go Pattern

```go
// tenantTransactor abstracts the transaction method required by DBOperations.
// Defined at the consumer side; *db.SecureTenantDBAdapter satisfies it.
type tenantTransactor interface {
    Transaction(ctx context.Context, tenantID, operation string, fn func(*gorm.DB) error) error
}

type DBOperations struct {
    dbAdapter      tenantTransactor   // interface, NOT *db.SecureTenantDBAdapter
    userRepository user.Repository
    logger         *logger.Logger
}

func NewDBOperations(dbAdapter *db.SecureTenantDBAdapter, log *logger.Logger) *DBOperations {
    return &DBOperations{dbAdapter: dbAdapter, logger: log}
}
```

**Rule:** The `dbAdapter` field type must always be the local interface (`tenantTransactor`), never the concrete `*db.SecureTenantDBAdapter`.

## errors.go Template

```go
type MyEventError struct {
    Operation string
    TenantID  string
    Err       error
}

func (e *MyEventError) Error() string {
    return fmt.Sprintf("[MYCD] %s: %v", e.Operation, e.Err)
}

func (e *MyEventError) Unwrap() error { return e.Err }
```

## error_handler.go Pattern

Implements `event.EventErrorHandler`. Called by `DefaultEventErrorHandlerFunc` after `MaxRetries`:

1. `errors.As` to extract typed error.
2. Log debug with `handler_code` + `event_id` + `operation`.
3. `h.eventRepo.SaveEvent(ctx, errorEvent)` — status `StatusFailed`, type `<TYPE>_error`.

## db_operation_test.go Infrastructure

```go
// stubTransactor — calls fn(tx) or returns err immediately
type stubTransactor struct {
    tx     *gorm.DB
    err    error
    called bool
}

func (s *stubTransactor) Transaction(_ context.Context, _, _ string, fn func(*gorm.DB) error) error {
    s.called = true
    if s.err != nil {
        return s.err
    }
    return fn(s.tx)
}

// newSqlmockGormDB — use SkipDefaultTransaction + SkipInitializeWithVersion
func newSqlmockGormDB(t *testing.T) (*gorm.DB, sqlmock.Sqlmock) {
    t.Helper()
    sqlDB, mock, _ := sqlmock.New(sqlmock.QueryMatcherOption(sqlmock.QueryMatcherRegexp))
    t.Cleanup(func() { sqlDB.Close() })
    gormDB, _ := gorm.Open(mysql.New(mysql.Config{
        Conn: sqlDB, SkipInitializeWithVersion: true,
    }), &gorm.Config{SkipDefaultTransaction: true})
    return gormDB, mock
}
```

**Why `SkipDefaultTransaction: true`?** Prevents GORM from wrapping each single statement in `BEGIN`/`COMMIT`, so sqlmock only needs `ExpectExec` — no `ExpectBegin`/`ExpectCommit`.

### Branch Coverage Checklist for Transaction Functions

| Branch | How to test |
|---|---|
| Transactor returns error | `stubTransactor{err: errors.New(...)}` |
| Step A (repo call) fails | Mock repo with `err` set; transactor calls fn |
| Step B (GORM Update) fails | `mock.ExpectExec(...).WillReturnError(...)` |
| Step C fails | Steps A+B succeed, Step C mock returns err |
| Full happy path | All mocks succeed, `mock.ExpectationsWereMet()` passes |

Key assertions:
- Check `stubTransactor.called` to verify the transactor was invoked.
- Call `mock.ExpectationsWereMet()` after every test with sqlmock expectations.

## handler_test.go — Required Test Cases

```go
func TestHandle(t *testing.T) {
    log, _ := logger.NewLogger(logger.WithOutput(io.Discard))

    tests := []struct {
        name    string
        evt     event.Event
        wantErr bool
    }{
        {"happy path", event.Event{Data: map[string]interface{}{"tenant_id": "abc", ...}}, false},
        {"nil data", event.Event{Data: nil}, true},
        {"missing required field", event.Event{Data: map[string]interface{}{}}, true},
        {"injection string in tenant_id", event.Event{Data: map[string]interface{}{"tenant_id": "'; DROP TABLE users;--"}}, true},
        {"oversized field", event.Event{Data: map[string]interface{}{"tenant_id": strings.Repeat("a", 1000)}}, true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            h := NewHandler(nil, nil, log)  // nil for db ops and eventRepo in pre-DB tests
            err := h.Handle(context.Background(), tt.evt)
            if (err != nil) != tt.wantErr {
                t.Errorf("Handle() error = %v, wantErr %v", err, tt.wantErr)
            }
        })
    }
}
```

## OWASP Top 10 Checklist

| # | Risk | Verify |
|---|---|---|
| A01 | Broken Access Control | JWT validation enabled; `SecureTenantDBAdapter` enforces tenant isolation |
| A02 | Cryptographic Failures | No secrets in source code; SMTP/Kafka TLS enabled; passwords hashed bcrypt/argon2 |
| A03 | Injection | GORM parameterised queries only; `ParseParams` rejects special chars in ID fields |
| A04 | Insecure Design | All event data validated in `ParseParams` before business logic |
| A05 | Security Misconfiguration | `api_gateway.auth.enabled: true`; no debug endpoints in production |
| A06 | Vulnerable Components | `govulncheck ./...`; `go mod tidy`; pinned base images |
| A07 | Auth Failures | JWT validated for signature, `exp`, `iss`; rate limiting enabled |
| A08 | Data Integrity | No `mapstructure.Decode` without `validate.Struct`; `go.sum` committed |
| A09 | Logging & Monitoring | Auth failures logged; `security.audit_enabled: true`; `event_id` in all logs |
| A10 | SSRF | No user-supplied URLs in outbound calls; DB URL is fixed internal address |

If any item fails, fix it before completing the task.
