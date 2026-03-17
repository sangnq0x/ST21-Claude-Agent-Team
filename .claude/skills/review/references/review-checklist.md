# Review Checklist

Work through each category. Not every item will apply to every review.

## Correctness
- [ ] Logic errors, wrong conditionals, off-by-one errors
- [ ] Nil pointer dereferences — pointer fields accessed without nil checks
- [ ] Unhandled errors — `_ = someFunc()` or missing `if err != nil`
- [ ] Incorrect error wrapping — errors discarded or re-wrapped without `%w`
- [ ] Race conditions — shared state mutated from multiple goroutines without synchronisation
- [ ] Resource leaks — `defer` missing for `Close()`, DB connections not released

## Go Conventions
- [ ] All errors wrapped with `fmt.Errorf("context: %w", err)` — never swallowed
- [ ] No `panic` outside of `main` for unrecoverable startup failures
- [ ] No `fmt.Println` or `log.Printf` — only `pkg/logger`
- [ ] No named return values used as shortcuts that obscure control flow
- [ ] Interfaces defined at the consumer, not the provider

## Context Propagation
- [ ] Every function that does I/O accepts `context.Context` as its first parameter
- [ ] `context.Background()` not created inside business logic (only at entry points)
- [ ] Context cancellation is respected — long loops check `ctx.Done()`

## Logging
- [ ] Uses `pkg/logger` exclusively
- [ ] Logger has `.WithComponent("handler_name")` attached in the constructor
- [ ] No sensitive data (passwords, tokens, PII) logged at any level
- [ ] Log levels are appropriate — debug for trace details, info for business events, error for failures

## Event Handler Compliance
- [ ] Four-file pattern followed: `registration.go`, `handler.go`, `params.go`, `handler_test.go`
- [ ] `init()` in `registration.go` calls `event.RegisterHandler` with correct `EventType`
- [ ] Handler registered with a blank import in `internal/handlers/imports.go`
- [ ] `Handle` and `ValidateParams` both implemented — neither is a stub
- [ ] `NewHandler` constructor accepts dependencies by interface, not concrete type where practical

## Input Validation
- [ ] `ParseParams` validates all required fields — no raw `event.Data` access in handler logic
- [ ] Struct tags or explicit checks reject empty strings, zero values, and invalid formats
- [ ] Validation errors return descriptive messages, not just `"invalid params"`

## Security
- [ ] No SQL injection — all queries use GORM parameterised methods, not raw string concatenation
- [ ] No hardcoded secrets, tokens, or credentials
- [ ] No sensitive data written to logs or returned in error messages exposed to callers
- [ ] Tenant isolation enforced — `SecureTenantDBAdapter` used for all SQL access, never a shared connection

## Tests
- [ ] Table-driven tests used for functions with multiple input cases
- [ ] Happy path covered
- [ ] Error paths covered — especially `ParseParams` with invalid/missing fields
- [ ] Nil input tested where applicable
- [ ] No test helpers that mask the actual assertion (`require.NoError` used correctly)
- [ ] Tests do not depend on execution order or shared mutable state
