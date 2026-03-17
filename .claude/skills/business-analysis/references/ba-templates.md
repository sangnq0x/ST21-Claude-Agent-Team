# Business Analysis — Templates and Examples

## Flow Document Template

### Flow: [Flow Name]

**Business goal:** One sentence describing what this flow achieves.

**Actors:** Who initiates or is affected (e.g. HR Manager, Candidate, System).

**Trigger:** What causes the flow to start (API call, Kafka message, scheduled cron, upstream event).

**Event sequence:**

| Step | Event type | Priority | Actor | Pre-condition | Post-condition | Data produced |
|---|---|---|---|---|---|---|
| 1 | `event_type_name` | 10 | System | Description | Description | Fields written to DB |
| 2 | `next_event_type` | 11 | System | Depends on Step 1 | Description | Notification sent |

**Error scenarios:**
- What happens if Step 1 fails? (retry, rollback, alert)
- What data must be preserved for audit?

**Success criteria:** How do we know the flow completed correctly?

---

## Worked Example: Participant Import Flow

**Business goal:** Import one or more participants from an external source into the platform and notify them.

**Actors:** HR Manager (initiates), Candidate (receives notification), System (processes).

**Trigger:** API `POST /api/v1/events` with `event_type: "import_participant"` or Kafka message on `event-handler-events` topic.

**Event sequence:**

| Step | Event type | Priority | Pre-condition | Post-condition | Data produced |
|---|---|---|---|---|---|
| 1 | `import_participant` | 10 | Valid participant data in event payload | Participant record created in SQL DB | `candidate`, `user_candidate_map`, `candidate_status`, `candidate_action_log` |
| 2 | `import_participant_success` | 11 | Step 1 completed | Email/notification sent to participant | Notification log |

**Error scenarios:**
- Duplicate participant → Step 1 returns error, event marked `failed`, `RecoveryService` retries up to `max_retries`.
- Email delivery failure → Step 2 retries via SMTP queue (max 3 attempts).

---

## Gap Analysis Process

### Step 1 — List Known Business Requirements

Ask the user (or infer from context) for the list of business operations the platform must support.

### Step 2 — Map to Existing Event Types

Cross-reference each requirement against:
- `internal/handlers/` — directories = implemented handlers
- `internal/handlers/imports.go` — blank imports = wired handlers

### Step 3 — Identify Gaps

For each business operation with no matching handler:

```
GAP: [Business Requirement]
  Status:    Not implemented
  Suggested event type:  snake_case_name
  Suggested priority:    [1-100 based on criticality]
  Depends on:            [existing event type or none]
  Estimated complexity:  Low / Medium / High
  Reason needed:         [business justification]
```

### Step 4 — Prioritise Gaps

Output a prioritised backlog table:

| Priority | Gap | Event type | Criticality | Effort |
|---|---|---|---|---|
| 1 | … | … | High | Medium |

---

## Scheduled Events (config.yaml)

For events triggered by a timer rather than an upstream event, add to `config.yaml`:

```yaml
scheduler:
  enabled: true
  schedules:
    - name: "my_scheduled_event"
      description: "Runs every day at midnight"
      cron_expr: "0 0 * * *"
      event_type: "my_event_type"
      event_data:
        key: value
      timezone: "UTC"
```

---

## BA_DOC Output Format (for feature-workflow)

When invoked from the feature-workflow skill, produce a BA_DOC using exactly this structure:

```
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
```

### File Output Requirement

After displaying the BA_DOC in the conversation, **always write it to a file**:

- **Path:** `event-handler-service/docs/BA_DOC_<FEATURE_NAME>.md`
- **Naming:** Convert the feature name to UPPER_SNAKE_CASE (e.g., "Project Creation Workflow" -> `BA_DOC_PROJECT_CREATE_WORKFLOW.md`)
- **Content:** The full BA_DOC markdown with a `# BA_DOC: <Feature Name>` heading, all sections from above, and a `## Source PRD` footer linking to the PRD file if one exists
- This file is a **mandatory deliverable** — the BA_DOC is not complete until the file is written
