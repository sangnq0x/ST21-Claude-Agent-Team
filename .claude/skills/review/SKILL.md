---
name: review
description: This skill should be used when the user asks to "review my code", "review this handler", "review this file", "check my code", "code review", "review this PR", "review my changes", "look at my changes", or asks for feedback on Go code in the event-handler-service.
version: 0.1.0
---

# Code Review Skill

Perform a focused, human-grade code review for the event-handler-service. Read code carefully and surface real problems — do not run tests or static analysis tools.

## Scope

Review any combination of:
- A single file: `internal/handlers/my_event/handler.go`
- An entire handler package: `internal/handlers/my_event/`
- Changed files from a git diff or pasted code

## How to Review

1. Read every file in scope fully before commenting.
2. Understand intent — read callers, interfaces, and related packages.
3. Check `pkg/` and `internal/utils/` for existing helpers before flagging missing abstractions.
4. Every finding must include a `file:line` reference and a concrete suggested fix.
5. Never invent problems; only flag real issues.

## Output Format

Group findings into three tiers (omit tiers with no findings):

**Must Fix** — bugs, security issues, unhandled errors, broken conventions, test gaps that would let a regression ship.

**Should Fix** — naming issues, missing `.WithComponent()`, non-critical test gaps, violations unlikely to cause bugs today but will cause confusion later.

**Nit** — style preferences, optional improvements, minor inconsistencies.

End every review with one verdict line:
- `APPROVED` — no must-fix or should-fix items; ready to merge.
- `CHANGES REQUIRED` — one or more must-fix or should-fix items; address before merging.
- `BLOCKED` — fundamental design problem or security issue requiring discussion before any fix attempt.

## Quick Reference — Most Common Findings

| Category | What to check |
|---|---|
| Error wrapping | `fmt.Errorf("context: %w", err)` — never swallow |
| Logger | `pkg/logger` only; `.WithComponent()` set in constructor |
| Context | Every I/O function accepts `context.Context` as first parameter |
| ParseParams | Validates all fields before any DB call |
| Handler pattern | Four-file: `registration.go`, `handler.go`, `params.go`, `handler_test.go` |
| Tenant isolation | `SecureTenantDBAdapter` for all SQL; no shared connections |
| Tests | Table-driven; happy path + error paths + nil input covered |

## Detailed Checklist

For the complete review checklist across all categories (Correctness, Go Conventions, Context Propagation, Logging, Event Handler Compliance, Input Validation, Security, Tests) — consult:

- **`references/review-checklist.md`** — full checklist with every line item
