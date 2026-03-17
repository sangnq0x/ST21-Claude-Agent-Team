# Feature Workflow — Stage-by-Stage Instructions

## Stage 1 — Business Analysis

Invoke the `business-analysis` skill via the Skill tool with:

```
Produce a BA_DOC for the following requirement. Use exactly this structure:

## BA_DOC
### Feature: <name>
### Business Goal: <one sentence>
### Actors: <comma-separated>
### Trigger: <API | Kafka | cron | upstream_event>

### Event Sequence
| Step | Event type | Priority | Pre-condition | Post-condition | Params |
|------|------------|----------|---------------|----------------|--------|

### event_config.yaml snippet
```yaml
(full yaml block ready to paste)
```

### Acceptance Criteria
- [ ] AC-1: ...

### Gap Analysis
| Gap | Suggested event type | Criticality | Effort |
|-----|---------------------|-------------|--------|

### Sub-features (omit section entirely if this is a single flow)
- Sub-feature A: event_type_x, event_type_y
- Sub-feature B: event_type_z

Requirement:
<user's requirements>
```

Display the full BA_DOC output to the user. The BA agent must also write the BA_DOC to a persistent file at `event-handler-service/docs/BA_DOC_<FEATURE_NAME>.md` (UPPER_SNAKE_CASE). This file is a mandatory Stage 1 deliverable. Then proceed to GATE 1.

### Landmark Output — Stage 1

The BA agent must also:
1. Create the landmark directory `event-handler-service/docs/landmarks/<feature-name>/` if it does not exist.
2. Write `01-ba-doc.md` with YAML frontmatter (`landmark: true`, `feature`, `stage: 1`, `status: draft`, `version: 1`, `created_at`, `updated_at`, `depends_on: []`). Body contains the BA_DOC content.
3. Initialize `manifest.yaml` with:
   ```yaml
   landmark: true
   feature: <feature-name>
   status: in-progress
   handler_dirs: []
   stages:
     1-ba-doc: { status: draft, file: 01-ba-doc.md }
     2-gate1: { status: pending, file: 02-gate1-approval.md }
     3-implementation: { status: pending, file: 03-implementation-summary.md }
     4-gate2: { status: pending, file: 04-gate2-approval.md }
     5-qc: { status: pending, file: 05-qc-report.md }
     6-manual-testing: { status: pending, file: 06-manual-testing-report.md }
     7-security: { status: pending, file: 07-security-report.md }
     8-documentation: { status: pending, file: 08-documentation-summary.md }
   created_at: <ISO 8601>
   updated_at: <ISO 8601>
   ```

### Revision Tracking — Stage 1

Keep a counter `ba_revisions = 0`. Increment on each REVISION response.
At `ba_revisions >= 3`, prepend: **Warning:** This is revision 3 or more for the Business Analysis stage.

On revision, re-invoke with: original requirements + full prior BA_DOC + user's revision notes:

```
[Original requirement] ...
[Prior BA_DOC output] ...
[Revision notes from user] <notes>

Please revise the BA_DOC addressing the revision notes above. Keep all unchanged sections intact.
```

---

## GATE 1 — Business Analysis Review

Show verbatim:
```
--- GATE 1: Business Analysis Review ---
Review the BA_DOC above.

  APPROVED            → proceed to implementation
  REVISION: <notes>   → BA agent revises (you have had N revision(s) so far; warning at 3)
  CANCEL              → stop workflow

Your response:
```

- **APPROVED** → Write `02-gate1-approval.md` with frontmatter (`landmark: true`, `feature`, `stage: gate1`, `status: approved`, `approver: <user>`, `version: 1`, `created_at`, `updated_at`, `depends_on: [01-ba-doc.md]`). Update `manifest.yaml`: set `1-ba-doc.status: approved`, `2-gate1.status: approved`. Then check for sub-features and proceed to Stage 2.
- **REVISION** → re-run Stage 1 with revision notes.
- **CANCEL** → Update `manifest.yaml` with `status: cancelled`. Print: `Workflow cancelled at Gate 1. No implementation was started.`
- Other → ask to clarify with APPROVED, REVISION, or CANCEL.

### Sub-feature Decomposition (check at GATE 1 approval)

If the approved BA_DOC has a `Sub-features` section with 2+ independent flows, ask:

```
The BA_DOC identifies multiple independent sub-features:
  - Sub-feature A: <event types>
  - Sub-feature B: <event types>

How would you like to proceed?
  1. ALL TOGETHER   → single Developer invocation covering all sub-features
  2. ONE AT A TIME  → sequential Developer invocations (one Gate 2 per sub-feature)
```

Rules:
- Dependent flows must always be implemented together (inform user, override to ALL TOGETHER).
- Maximum decomposition depth: one level.
- In ONE AT A TIME mode: accumulate all IMPLEMENTATION_SUMMARYs before running QC.

---

## Stage 2 — Golang Developer

Invoke the `golang-developer` agent via the Task tool with:

```
Implement the event handler(s) described in the BA_DOC below. Follow the seven-file handler pattern (registration.go, handler.go, params.go, db_operation.go, errors.go, error_handler.go, handler_test.go, db_operation_test.go) and the full wiring checklist:
1. Add blank import to internal/handlers/imports.go
2. Add event type(s) to event_config.yaml with correct priority and group
3. Add dependencies to event_config.yaml if required
4. Run go test ./internal/handlers/<event_type>/... — all tests must pass
5. Update CHANGELOG.md under [Unreleased]

After completing all code, append an IMPLEMENTATION_SUMMARY block:

## IMPLEMENTATION_SUMMARY
### Handlers implemented
- internal/handlers/<event_type>/ (registration.go, handler.go, params.go, handler_test.go)
### Files modified
- internal/handlers/imports.go
- event_config.yaml
- CHANGELOG.md
### Test results
- go test ./internal/handlers/<event_type>/... — PASS|FAIL
### Acceptance criteria check
- [ ] AC-1: PASS|FAIL — <note>

--- BA_DOC ---
<full BA_DOC output — do not summarise or trim>
```

Additionally, instruct the Developer agent to:
1. Write `03-implementation-summary.md` with YAML frontmatter (`landmark: true`, `feature`, `stage: 3`, `status: completed`, `version: 1`, `created_at`, `updated_at`, `depends_on: [02-gate1-approval.md]`). Body contains the IMPLEMENTATION_SUMMARY.
2. Update `manifest.yaml`: set `3-implementation.status: completed` and populate `handler_dirs` with the list of handler directories created (e.g., `["internal/handlers/my_event"]`).

If there are revision notes from a prior Gate 2 cycle, append:

```
--- Revision notes ---
<user's revision notes>

Please address the revision notes while keeping all correct work from the prior implementation intact.
```

### Revision Tracking — Stage 2

Keep a counter `dev_revisions = 0`. Increment on each REVISION response.
At `dev_revisions >= 3`, prepend: **Warning:** This is revision 3 or more for the Implementation stage.

---

## GATE 2 — Implementation Review

Show verbatim:
```
--- GATE 2: Implementation Review ---
Review the implementation and summary above.

  APPROVED            → proceed to QC
  REVISION: <notes>   → Developer agent revises (you have had N revision(s) so far; warning at 3)
  CANCEL              → stop (implementation remains in the working directory)

Your response:
```

- **APPROVED** → Write `04-gate2-approval.md` with frontmatter (`landmark: true`, `feature`, `stage: gate2`, `status: approved`, `approver: <user>`, `version: 1`, `created_at`, `updated_at`, `depends_on: [03-implementation-summary.md]`). Update `manifest.yaml`: set `4-gate2.status: approved`. Then proceed to Stage 3.
- **REVISION** → re-run Stage 2 with revision notes.
- **CANCEL** → Update `manifest.yaml` with `status: cancelled`. Print: `Workflow cancelled at Gate 2. The implementation files remain in the working directory.`
- Other → ask to clarify.

---

## Stage 3 — Quality Control

Invoke the `quality-control` agent via the Task tool with:

```
Review the following implementation for production readiness. Use your full QC Report format (Code Quality, Security Audit OWASP Top 10, Test Coverage, Overall Verdict).

After the Overall Verdict, append a Workflow Verdict block:

## Workflow Verdict
PASS — All handlers cleared QC. Ready to commit.
  OR
FAIL — Blockers found.
  Blockers:
  - <file:line> <description>

--- BA_DOC ---
<full BA_DOC output — do not summarise or trim>

--- IMPLEMENTATION_SUMMARY ---
<full IMPLEMENTATION_SUMMARY — do not summarise or trim>
```

Additionally, instruct the QC agent to:
1. Write `05-qc-report.md` with YAML frontmatter (`landmark: true`, `feature`, `stage: 5`, `status: completed`, `verdict: pass|fail`, `version: 1`, `created_at`, `updated_at`, `depends_on: [04-gate2-approval.md]`). Body contains the QC Report.
2. Update `manifest.yaml`: set `5-qc.status: completed`.

---

## Stage 4 — Manual Testing

After QC PASS, generate and execute a manual testing plan against a running instance of the service.

### Process

1. **Ask if the service is running**: Before generating tests, confirm the service is running and get the base URL (default: `http://localhost:8080`).

2. **Generate a manual testing plan** following the structure in `docs/manual-testing-project-management-flow.md`:
   - Prerequisites (service running, databases accessible, health checks passing)
   - Positive test cases: one per handler, exercising the happy path via `POST /api/v1/events/multi`
   - Negative test cases: invalid inputs, validation failures, duplicate operations, constraint violations
   - Security edge cases: missing required fields, SQL injection attempts, oversized fields, nil event data
   - Expected outcomes and verification commands for each test
   - Parameter quick reference table for all new event types

3. **Execute the tests** against the running service using `curl` commands. Record pass/fail results.

4. **Write the landmark file** `06-manual-testing-report.md` with frontmatter:
   ```yaml
   ---
   landmark: true
   feature: <feature-name>
   stage: 6
   status: completed
   verdict: pass | fail
   version: 1
   created_at: <ISO 8601>
   updated_at: <ISO 8601>
   depends_on: [05-qc-report.md]
   ---
   ```

5. **Update manifest.yaml**: set `6-manual-testing.status: completed`.

### Verdict

- **PASS** → Proceed to Stage 5 (pentester security review).
- **FAIL** → Show failures, offer `FIX` (Developer fixes → re-test) or `DONE` (stop manually).

---

## Stage 5 — Pentester Security Review

Invoke the `pentester` agent via the Task tool with:

```
Perform a security review of the implementation described in the documents below.
The implementation has already passed QC review. Follow your three-phase methodology
(context research → comparative analysis → vulnerability assessment) and parallel
sub-task false-positive filtering.

After your security analysis, append a Security Verdict block:

## Security Verdict
CLEAN — No HIGH or MEDIUM findings. Ready for documentation finalization.
  OR
FINDINGS — Security issues require developer attention.
  Findings requiring fix:
  - Vuln N: [Category] `file:line` — [one-line description]

--- BA_DOC ---
<full BA_DOC — do not summarise>
--- IMPLEMENTATION_SUMMARY ---
<full IMPLEMENTATION_SUMMARY — do not summarise>
--- QC Report ---
<full QC Report and Workflow Verdict — do not summarise>
```

Additionally, instruct the Pentester agent to:
1. Write `07-security-report.md` with YAML frontmatter (`landmark: true`, `feature`, `stage: 7`, `status: completed`, `verdict: clean|findings`, `version: 1`, `created_at`, `updated_at`, `depends_on: [06-manual-testing-report.md]`). Body contains the Security Report.
2. Update `manifest.yaml`: set `7-security.status: completed`.

Display the full Security Report to the user, then proceed per **Security Verdict Handling** in SKILL.md.

---

## Stage 6 — Documentation Finalization

Invoke the `golang-developer` agent via the Task tool with:

```
Review the final implementation and produce a Documentation Finalization pass. Do NOT change any Go source code or tests. Only update documentation files:

1. CHANGELOG.md — verify the [Unreleased] entry is accurate and complete. Rewrite if needed.
2. event_config.yaml — verify all event descriptions in processing_groups are accurate.
3. Handler comments — verify registration.go has an accurate Description field and handler.go has a package-level doc comment.

After completing the documentation pass, write `08-documentation-summary.md` with YAML frontmatter (`landmark: true`, `feature`, `stage: 8`, `status: completed`, `version: 1`, `created_at`, `updated_at`, `depends_on: [07-security-report.md]`). Update `manifest.yaml`: set `8-documentation.status: completed` and `status: completed`.

Then produce a DOCUMENTATION_SUMMARY:

## DOCUMENTATION_SUMMARY
### CHANGELOG.md
- [Updated | No change needed] — <one-line description>
### event_config.yaml
- [Updated | No change needed] — <one-line description>
### Handler doc comments
- internal/handlers/<event_type>/registration.go — [Updated | No change needed]
- internal/handlers/<event_type>/handler.go — [Updated | No change needed]

--- BA_DOC ---
<full BA_DOC — do not summarise>
--- IMPLEMENTATION_SUMMARY ---
<full IMPLEMENTATION_SUMMARY — do not summarise>
--- QC Report and Workflow Verdict ---
<full QC output — do not summarise>
--- Security Report and Security Verdict ---
<full Security Report — do not summarise>
```

---

## Completion Summary (On CLEAN)

After DOCUMENTATION_SUMMARY, print:

```
=== Feature Workflow Complete ===

Workflow Verdict: PASS — QC cleared. Security: CLEAN — No vulnerabilities found.

Handlers implemented:
<list from IMPLEMENTATION_SUMMARY>

Files modified:
<list from IMPLEMENTATION_SUMMARY>

Documentation updated:
<entries from DOCUMENTATION_SUMMARY>

Suggested next steps:
  git add internal/handlers/<event_type>/ internal/handlers/imports.go event_config.yaml CHANGELOG.md
  git commit -m "feat: add <feature name> handler"
  git push origin <current-branch>
  # Open a pull request for team review
```

## On FAIL — QC Auto-Fix Loop

Show blockers, then ask:
```
QC found blockers that must be resolved before this is ready for security review:
<list of blockers with file:line>

How would you like to proceed?
  FIX    → Developer agent addresses the QC blockers, then QC re-runs automatically
  DONE   → Stop here and fix manually
```

**On FIX:** Re-enter Stage 2 (Developer) using QC blockers as revision notes (prepend "QC Blockers:"). After Developer produces a revised IMPLEMENTATION_SUMMARY, immediately re-run Stage 3 (QC) — no Gate 2 in the fix loop. Max 2 auto-fix iterations. If still failing after 2 iterations:

> QC fix loop exhausted (2 iterations). Please review the remaining blockers manually and re-invoke the feature-workflow or golang-developer agent to continue.

**On DONE:** Print: `Workflow stopped. The implementation is in the working directory. Address the QC blockers manually before committing.`

---

## On FINDINGS — Security Auto-Fix Loop

Show findings, then ask:
```
Pentester found security issues that must be resolved:
<list of findings with Vuln N: [Category] file:line — description>

How would you like to proceed?
  FIX    → Developer agent addresses the security findings, then QC and Pentester re-run automatically
  DONE   → Stop here and fix manually
```

**On FIX:** Re-enter Stage 2 (Developer) using the security findings as revision notes (prepend "Security Findings:"). After Developer produces a revised IMPLEMENTATION_SUMMARY:
1. Immediately re-run Stage 3 (QC) — must still PASS before proceeding.
2. If QC PASS, immediately re-run Stage 5 (Pentester).
Max 2 security-fix iterations. If still FINDINGS after 2 iterations:

> Security fix loop exhausted (2 iterations). Please review the remaining findings manually and re-invoke the feature-workflow or pentester agent to continue.

**On DONE:** Print: `Workflow stopped. The implementation is in the working directory. Address the security findings manually before committing.`

## Key File References

| File | Purpose |
|---|---|
| `internal/handlers/imports.go` | Blank-import for every new handler package |
| `event_config.yaml` | Event priorities, groups, dependencies |
| `CHANGELOG.md` | Updated under `[Unreleased]` for every new handler |
| `internal/handlers/<event_type>/registration.go` | Registers handler via `event.RegisterHandler` |
| `internal/handlers/<event_type>/handler.go` | Implements `Handle` and `ValidateParams` |
| `internal/handlers/<event_type>/params.go` | `ParseParams` with full validation |
| `internal/handlers/<event_type>/handler_test.go` | Unit tests |
