# QC Checklist

## 1. Code Quality Review

### 1.1 Error Handling
- [ ] All errors wrapped with `fmt.Errorf("context: %w", err)` — no silent discards.
- [ ] No `_ = someFunc()` that ignores a returned error.
- [ ] Early return on error; no deep nesting (max 3 levels preferred).
- [ ] Custom error types used where callers need to distinguish error kinds.

### 1.2 Logging
- [ ] `pkg/logger` used exclusively — zero occurrences of `fmt.Println`, `log.Printf`, `log.Fatal`, or direct `os.Stdout`/`os.Stderr` writes.
- [ ] Every log entry attaches structured context: `event_id`, `event_transaction`, component (`.WithComponent()`), and trace ID (`.WithTraceID()`).
- [ ] Log level matches severity: Debug for diagnostic detail, Info for state changes, Warn for recoverable issues, Error for failures.
- [ ] No credentials, passwords, PII, or JWT tokens logged.

### 1.3 Context Propagation
- [ ] Every function performing I/O accepts `context.Context` as its first parameter.
- [ ] Loops and long operations check `ctx.Done()` or `ctx.Err()`.
- [ ] No `context.Background()` created inside a handler (use the passed `ctx`).

### 1.4 Concurrency
- [ ] No data races — shared state protected by `sync.Mutex`, `sync.RWMutex`, or channels.
- [ ] Goroutines started inside handlers have `defer recover()`.
- [ ] `sync.WaitGroup` used correctly (`.Add()` before `go`, `.Done()` via `defer`).

### 1.5 Handler Interface Compliance
- [ ] Struct implements both `Handle` and `ValidateParams`.
- [ ] `ValidateParams` calls `ParseParams` and returns its error without further processing.
- [ ] Handler registered in `registration.go` via `event.RegisterHandler` inside `init()`.
- [ ] Handler package blank-imported in `internal/handlers/imports.go`.

### 1.6 Input Validation
- [ ] `ParseParams` validates **all** fields: presence, type, format, range, and max length.
- [ ] `go-playground/validator` struct tags used (`required`, `email`, `uuid4`, `max`, `alphanum`, etc.).
- [ ] Validation runs before any business logic or DB call.
- [ ] Nil `event.Data` handled explicitly (not a panic).

### 1.7 Code Organisation
- [ ] Handler `Handle()` method is thin — delegates to `DBOperations` or service structs.
- [ ] No business logic in `registration.go`.
- [ ] `validator.New()` instantiated at package level, not per-call.
- [ ] No hard-coded magic strings — use constants or config values.

---

## 2. Security Audit (OWASP Top 10)

Mark each as ✅ Pass, ❌ Fail, or ⚠️ N/A.

### A01 — Broken Access Control
- [ ] JWT validation enabled (`api_gateway.auth.enabled: true`) in staging/production config.
- [ ] `SecureTenantDBAdapter` enforces tenant isolation — no query can access another tenant's data.
- [ ] No handler bypasses the auth middleware or performs privileged operations without tenant verification.
- [ ] Rate limiting enabled (`api_gateway.rate_limit.enabled: true`).

### A02 — Cryptographic Failures
- [ ] No credentials, JWT secrets, or API keys hard-coded in source files or `config.yaml` committed to VCS.
- [ ] Secrets sourced from environment variables (`${VAR_NAME}` syntax in config).
- [ ] SMTP uses STARTTLS (`smtp.use_starttls: true`) in staging/production.
- [ ] Kafka TLS enabled (`kafka.tls.enabled: true`) in staging/production.
- [ ] Passwords stored as bcrypt/argon2 hashes — never plaintext or MD5/SHA1.
- [ ] `insecure_skip_verify` set to `false` in staging/production.

### A03 — Injection
- [ ] All DB queries via GORM parameterised methods — no raw SQL string concatenation with user data.
- [ ] `ParseParams` rejects special characters in identifier fields (`tenant_id`, `participant_id`) via `alphanum` / regex validators.
- [ ] No shell commands (`exec.Command`) built from user-supplied input.
- [ ] Kafka messages treated as untrusted — parsed and validated before use.
- [ ] MongoDB queries use typed filter structs, not `bson.M` with raw user strings.

### A04 — Insecure Design
- [ ] Event data fully validated in `ParseParams` before any business operation.
- [ ] Event dependencies in `event_config.yaml` prevent out-of-order execution.
- [ ] No handler performs a destructive action without confirming the record belongs to the authenticated tenant.

### A05 — Security Misconfiguration
- [ ] `api_gateway.cors.allowed_origins` does not contain `*` in staging/production.
- [ ] Debug endpoints not exposed in production.
- [ ] `system.environment` set correctly (`production` in production).
- [ ] Unused features disabled.

### A06 — Vulnerable & Outdated Components
- [ ] Run `govulncheck ./...` — zero high/critical CVEs.
- [ ] `go mod tidy` — no unused dependencies.
- [ ] Docker base images pinned to specific digest or minor version (not `:latest`).

### A07 — Identification & Authentication Failures
- [ ] JWT validated for signature, `exp` (expiry), and `iss` (issuer).
- [ ] No long-lived development tokens in committed configs.
- [ ] Account lockout / rate limiting protects the event submission endpoint.
- [ ] Kafka consumer group credentials rotated per environment.

### A08 — Software & Data Integrity
- [ ] No `mapstructure.Decode` without a subsequent `validate.Struct` call.
- [ ] Event type strings validated against known registered types before dispatch.
- [ ] Docker images built from pinned, official base images.
- [ ] `go.sum` committed and verified in CI.

### A09 — Security Logging & Monitoring
- [ ] Authentication failures logged at `Error` level with `tenant_id` and request metadata (no credentials).
- [ ] `security.audit_enabled: true` in config.
- [ ] All events include `event_id` and `event_transaction` for forensic traceability.
- [ ] Logs do not contain PII beyond what is strictly necessary for debugging.

### A10 — Server-Side Request Forgery (SSRF)
- [ ] No outbound HTTP calls to user-supplied URLs without an allowlist.
- [ ] `db_connection_layer.url` is a fixed internal address, not derived from event data.
- [ ] S3 bucket names / paths validated against an allowlist pattern.

---

## 3. Test Coverage

### 3.1 Required Test Files

Every handler package **must** have `handler_test.go`. Verify:
```
internal/handlers/<event_type>/handler_test.go   ← must exist
```

### 3.2 Minimum Test Cases Per Handler

| Test scenario | Required? |
|---|---|
| Happy path — valid params, successful DB ops | Yes |
| Missing required field in event data | Yes |
| Invalid field format (bad email, wrong UUID) | Yes |
| Nil `event.Data` | Yes |
| DB / adapter failure (mock error) | Yes |
| Security edge cases (injection string, oversized input) | Yes |
| Context cancellation (long-running ops) | Recommended |

### 3.3 Test Quality Standards

- Table-driven tests preferred (`[]struct{ name, input, wantErr }`).
- Test names describe the scenario: `TestValidateParams_MissingTenantID`.
- No test should depend on external services (MongoDB, MySQL, SMTP) — use mocks/stubs.
- `t.Parallel()` on independent test cases.

### 3.4 Coverage Thresholds

| Package | Minimum coverage |
|---|---|
| `internal/handlers/<event_type>/` | 80% |
| `internal/event/` (manager, processor) | 70% |
| `pkg/email/` | 60% |
