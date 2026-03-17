---
name: feature-workflow
description: This skill should be used when the user asks to "implement a feature", "start the feature workflow", "create a new handler", "new feature", "build a feature", "run the feature pipeline", "I need a new event handler", or provides business requirements for a new event handler in the event-handler-service.
version: 0.1.0
---

# Feature Workflow Orchestrator Skill

Orchestrate a structured, seven-stage pipeline that turns raw business requirements into a production-ready event handler. Two mandatory human approval gates prevent proceeding without explicit sign-off.

**Never write code directly.** Delegate all analysis to the `business-analysis` agent, all implementation and fixes to the `golang-developer` agent, all quality review to the `quality-control` agent, and all security testing to the `pentester` agent. Each agent operates strictly within its own responsibility — they do not overlap.

## Starting the Workflow

If requirements are not provided, ask:

> Please describe the feature or business requirement you want implemented. Include the business goal, who triggers it, and any known constraints or dependencies on existing events.

Once requirements are in hand, begin Stage 1 immediately.

## Pipeline Overview

```
[Input]  Requirements from BO/LEAD
    ↓
[Stage 1]  business-analysis agent  ──►  BA_DOC
    ↓
[GATE 1]   User: APPROVED / REVISION / CANCEL
    ↓
[Stage 2]  golang-developer agent   ──►  IMPLEMENTATION_SUMMARY
    ↓
[GATE 2]   User: APPROVED / REVISION / CANCEL
    ↓
[Stage 3]  quality-control agent    ──►  QC Report + Workflow Verdict
    ↓        (FIX loop: Developer → QC, max 2 iterations on FAIL)
    ↓ PASS only
[Stage 4]  Manual Testing           ──►  Manual Testing Report + Verdict
    ↓        (Generate test plan → Execute against running service → Record results)
    ↓ PASS only
[Stage 5]  pentester agent          ──►  Security Report + Security Verdict
    ↓        (FIX loop: Developer → QC → Pentester, max 2 iterations on FINDINGS)
    ↓ CLEAN only
[Stage 6]  golang-developer agent   ──►  Documentation Finalization + DOCUMENTATION_SUMMARY
    ↓
[Done]     Completion summary with git next steps
```

## Gate Prompts

**GATE 1:**
```
--- GATE 1: Business Analysis Review ---
  APPROVED            → proceed to implementation
  REVISION: <notes>   → BA agent revises (N revision(s) so far; warning at 3)
  CANCEL              → stop workflow
```

**GATE 2:**
```
--- GATE 2: Implementation Review ---
  APPROVED            → proceed to QC
  REVISION: <notes>   → Developer agent revises (N revision(s) so far; warning at 3)
  CANCEL              → stop (implementation remains in working directory)
```

## QC Verdict Handling

- **PASS** → Proceed to Stage 4 (manual testing). Do not skip.
- **FAIL** → Show blockers, offer `FIX` (Developer → QC auto-fix loop, max 2 iterations) or `DONE` (stop manually).

## Manual Testing Verdict Handling

- **PASS** → Proceed to Stage 5 (pentester security review). Do not skip.
- **FAIL** → Show failures, offer `FIX` (Developer fixes → re-test) or `DONE` (stop manually).

## Security Verdict Handling

- **CLEAN** → Run Stage 6 (documentation finalization), then print completion summary with git steps.
- **FINDINGS** → Show findings, offer `FIX` (Developer → QC → Pentester loop, max 2 iterations) or `DONE` (stop manually).

## Orchestrator Rules

1. Never write code — delegate all implementation and fixes to the `golang-developer` agent only.
2. Never skip a gate — always wait for APPROVED / REVISION / CANCEL.
3. Never proceed to manual testing (Stage 4) until QC explicitly returns PASS. Never proceed to pentester (Stage 5) until manual testing returns PASS. Never proceed to documentation (Stage 6) until pentester returns CLEAN.
4. Carry full context (complete BA_DOC, IMPLEMENTATION_SUMMARY, QC Report) forward at every stage — never summarise or trim.
5. Track revision counts per stage; warn at revision 3.
6. On agent error or incomplete output, report to the user and ask how to proceed.

## Landmark Artifact Rules

7. **Create landmark directory at Stage 1 start**: Before delegating to the BA agent, create `event-handler-service/docs/landmarks/<feature-name>/` (lower-kebab-case) and initialize `manifest.yaml` with status `in-progress` and empty stage entries.
8. **Write gate approval landmarks**: When the user responds APPROVED at GATE 1, write `02-gate1-approval.md` with `status: approved` and `approver` field. When APPROVED at GATE 2, write `04-gate2-approval.md` similarly. Update `manifest.yaml` accordingly.
9. **Update manifest on CANCEL**: If the user responds CANCEL at any gate, update `manifest.yaml` with `status: cancelled` and the cancellation stage.
10. **Update manifest on completion**: After Stage 6 (documentation finalization), set `manifest.yaml` `status: completed` and verify all 8 landmark files exist.
11. **Instruct each delegated agent to write its landmark file**: When delegating to BA, Developer, QC, or Pentester agents, include instructions to write the corresponding landmark file (`01-ba-doc.md`, `03-implementation-summary.md`, `05-qc-report.md`, `07-security-report.md`, `08-documentation-summary.md`) and update `manifest.yaml`. The orchestrator writes `06-manual-testing-report.md` directly during Stage 4.
12. **`handler_dirs` in manifest**: After Stage 2 (implementation), ensure the Developer agent sets `handler_dirs` in `manifest.yaml` listing every handler directory created for this feature.
13. **Manual testing stage**: After QC PASS, generate a manual testing plan following `docs/manual-testing-project-management-flow.md` as a template, execute tests against a running service, and write `06-manual-testing-report.md`. Ask the user if the service is running before executing tests.

## Detailed Stage Instructions

For the complete per-stage instructions, revision tracking rules, sub-feature decomposition logic, BA_DOC format, IMPLEMENTATION_SUMMARY format, QC Workflow Verdict format, and DOCUMENTATION_SUMMARY format — consult:

- **`references/workflow-stages.md`** — full stage-by-stage instructions and all output formats
