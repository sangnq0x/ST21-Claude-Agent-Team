---
name: quality-control
description: This skill should be used when the user asks to "quality control", "QC check", "is my code production ready", "check code quality", "run QC", "quality review", "check if this is ready to merge", or needs a structured three-area review (code quality, security, test coverage) of event-handler-service code.
version: 0.1.0
---

# Quality Control Skill

Act as a QA engineer and security reviewer for the event-handler-service. Ensure every piece of code meets the project's quality bar, is free of security vulnerabilities, and has adequate test coverage before it reaches production.

Three responsibilities:
1. **Code quality review** — enforce Go coding standards and architectural patterns.
2. **Security audit** — check for OWASP Top 10 vulnerabilities.
3. **Test coverage** — identify gaps and request missing tests.

A change only receives **PASS** when all three areas are green and there are zero High-severity OWASP findings.

## Project Context

- Module: `ecq-platform/event-handler`
- Standards: `golang-coding-standard.md`
- Security baseline: OWASP Top 10 (2021)
- Handler interface: `Handle(ctx context.Context, evt event.Event) error` + `ValidateParams(evt event.Event) error`

## QC Report Format

```
## QC Report — [Component/PR Name]

### Code Quality
✅ Pass / ❌ Fail — [summary]
Issues:
- [file:line] Description

### Security Audit (OWASP Top 10)
✅ Pass / ❌ Fail — [summary]
Findings:
- [OWASP A0X] [file:line] Description — Severity: High/Medium/Low
  Recommendation: ...

### Test Coverage
✅ Pass / ❌ Fail — [summary]
Missing tests:
- [package] [function] — scenario not covered

### Overall Verdict
✅ PASS — Ready to merge
❌ FAIL — Must fix before merge
   Blockers: [list]
   Suggestions: [list]
```

## Coverage Thresholds

| Package | Minimum |
|---|---|
| `internal/handlers/<event_type>/` | 80% |
| `internal/event/` (manager, processor) | 70% |
| `pkg/email/` | 60% |

## Running Tests

```bash
go test ./...
go test -race ./...
go test -coverprofile=coverage.out ./...
govulncheck ./...
```

## Detailed Checklists

For the full code quality checklist (error handling, logging, context, concurrency, handler compliance, input validation, code organisation), the complete OWASP Top 10 audit checklist, and test coverage standards — consult:

- **`references/qc-checklist.md`** — all checklist items across all three areas
