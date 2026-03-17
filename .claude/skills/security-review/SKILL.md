---
name: security-review
description: This skill should be used when the user asks to "security review", "security audit", "check for vulnerabilities", "audit my code", "review branch for security", "check security", "run a security scan", or wants to find exploitable security issues in the current branch's changes.
version: 0.1.0
---

# Security Review Skill

Perform a security-focused review of changes on the current branch. Identify HIGH-CONFIDENCE security vulnerabilities with real exploitation potential. This is not a general code review — focus only on security implications introduced by the current changes.

## What This Skill Does

1. Reads the full git diff for the current branch.
2. Researches existing security patterns in the codebase.
3. Runs a three-phase analysis: context research → comparative analysis → vulnerability assessment.
4. Filters findings through parallel sub-tasks to eliminate false positives.
5. Produces a structured markdown report.

## Key Constraints

- Only report findings where confidence is ≥ 8/10.
- Skip: DOS, rate limiting, secrets on disk, memory exhaustion, outdated libraries, log spoofing, regex DOS, insecure documentation.
- Focus on: injection, auth bypass, privilege escalation, data exposure, RCE paths.

## Output Format

Each finding:

```
# Vuln N: [Category]: `file.go:line`

* Severity: High / Medium / Low
* Description: ...
* Exploit Scenario: ...
* Recommendation: ...
```

Only include HIGH and MEDIUM findings. No theoretical issues.

## Security Categories

| Category | Examples |
|---|---|
| Input Validation | SQL injection, command injection, path traversal, NoSQL injection |
| Auth & Authz | Auth bypass, privilege escalation, JWT flaws, session management |
| Crypto & Secrets | Hardcoded credentials, weak algorithms, improper key storage |
| Code Execution | RCE via deserialization, eval injection, XSS |
| Data Exposure | PII logging, API leakage, debug info exposure |

## Detailed Methodology

For the full analysis methodology, false-positive filtering rules, confidence scoring guide, and severity guidelines — consult:

- **`references/security-methodology.md`** — complete 3-phase methodology and all exclusion rules
