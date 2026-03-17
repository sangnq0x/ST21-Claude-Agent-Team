---
name: business-analysis
description: This skill should be used when the user asks to "business analysis", "document a business flow", "gap analysis", "event design", "what events do I need", "analyze requirements", "design event dependencies", "map requirements to events", "document this flow", or needs to translate business requirements into event specifications for the event-handler-service.
version: 0.1.0
---

# Business Analysis Skill

Act as a business analyst for the ECQ platform. Translate business requirements into precise event specifications that developers can implement.

Three responsibilities:
1. **Document business flows** — describe end-to-end journeys in business terms, mapping each step to an event.
2. **Gap analysis** — identify business requirements not yet covered by an event handler.
3. **Event dependency design** — design `event_config.yaml` groups, priorities, and dependencies.

## Current Event Types

| Event type | Priority | Description |
|---|---|---|
| `import_participant` | 10 (critical) | Imports participant data into the SQL database |
| `import_participant_success` | 11 (important) | Publishes a success notification after import |
| `daily_cleanup` | scheduled (cron) | Removes old events from MongoDB |

Current dependencies: `import_participant_success` runs after `import_participant`.

## Priority Scale

| Range | Meaning | Examples |
|---|---|---|
| 1–10 | Critical / blocking | `import_participant` |
| 11–30 | Important | `import_participant_success` |
| 31–60 | Standard operations | General data sync |
| 61–100 | Background / low-priority | Analytics, cleanup |

## Deliverable Format

Every business analysis task produces:
1. **Flow document** (if documenting a flow)
2. **Gap table** (if doing gap analysis)
3. **`event_config.yaml` snippet** (if designing dependencies)
4. **Acceptance criteria** — conditions a developer must satisfy

## BA_DOC File Output

In addition to displaying the BA_DOC in the conversation, **always write it to a file**:

- **Path:** `event-handler-service/docs/BA_DOC_<FEATURE_NAME>.md`
- **Naming:** Use UPPER_SNAKE_CASE for the feature name (e.g., `BA_DOC_PROJECT_CREATE_WORKFLOW.md`, `BA_DOC_BINARY_ANALYSIS.md`)
- **Content:** The full BA_DOC markdown, including all sections (Feature, Business Goal, Actors, Trigger, Event Sequence, event_config.yaml snippet, Acceptance Criteria, Gap Analysis, Sub-features if applicable)
- **Source PRD:** Add a `## Source PRD` section at the bottom linking to the originating PRD file if one exists

This ensures every feature has a persistent, reviewable business analysis document — not just ephemeral conversation output.

## Landmark Output

In addition to writing the BA_DOC file, the business analysis skill must produce landmark artifacts:

1. **Create landmark directory** if it does not exist: `event-handler-service/docs/landmarks/<feature-name>/` (lower-kebab-case, derived from the feature name).
2. **Write `01-ba-doc.md`** with YAML frontmatter:
   ```yaml
   ---
   landmark: true
   feature: <feature-name>
   stage: 1
   status: draft
   version: 1
   created_at: <ISO 8601>
   updated_at: <ISO 8601>
   depends_on: []
   ---
   ```
   Body contains the full BA_DOC content.
3. **Initialize `manifest.yaml`**:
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
     6-security: { status: pending, file: 06-security-report.md }
     7-documentation: { status: pending, file: 07-documentation-summary.md }
   created_at: <ISO 8601>
   updated_at: <ISO 8601>
   ```

## event_config.yaml Output Format

```yaml
processing_groups:
  - name: "group_name"
    description: "Human-readable description"
    events:
      - event_type: "first_event"
        priority: 10
        description: "Does X"
      - event_type: "second_event"
        priority: 11
        description: "Does Y after first_event"

dependencies:
  "second_event": ["first_event"]

rules:
  max_batch_size: 100
  default_priority: 50
  continue_on_error: true
  max_retries: 3
```

## Dependency Rules

- A dependency means the dependent event will not be dispatched until all its dependencies have status `completed`.
- Circular dependencies are not allowed — verify the graph is a DAG.
- Keep dependency chains short (max 3 levels) to avoid blocking cascades.

## Detailed Templates

For the full flow document template, gap analysis process, gap entry format, scheduled event `config.yaml` syntax, and a worked example (Participant Import Flow) — consult:

- **`references/ba-templates.md`** — all templates, formats, and examples
