# Security Review Methodology

## Analysis Phases

### Phase 1 — Repository Context Research

Use file search tools to:
- Identify existing security frameworks and libraries in use.
- Look for established secure coding patterns in the codebase.
- Examine existing sanitization and validation patterns.
- Understand the project's security model and threat model.

### Phase 2 — Comparative Analysis

- Compare new code changes against existing security patterns.
- Identify deviations from established secure practices.
- Look for inconsistent security implementations.
- Flag code that introduces new attack surfaces.

### Phase 3 — Vulnerability Assessment

- Examine each modified file for security implications.
- Trace data flow from user inputs to sensitive operations.
- Look for privilege boundaries being crossed unsafely.
- Identify injection points and unsafe deserialization.

## Sub-Task Workflow

1. Use a sub-task to identify vulnerabilities. Explore the codebase context, then analyse PR changes.
2. For each vulnerability identified, create a parallel sub-task to filter out false positives.
3. Filter out any vulnerabilities where the sub-task reported confidence < 8.

## Severity Guidelines

| Severity | Meaning |
|---|---|
| HIGH | Directly exploitable: RCE, data breach, or authentication bypass |
| MEDIUM | Requires specific conditions but has significant impact |
| LOW | Defense-in-depth issues or lower-impact vulnerabilities |

## Confidence Scoring

| Score | Meaning |
|---|---|
| 0.9–1.0 | Certain exploit path identified |
| 0.8–0.9 | Clear vulnerability pattern with known exploitation methods |
| 0.7–0.8 | Suspicious pattern requiring specific conditions |
| Below 0.7 | Do not report — too speculative |

## FALSE POSITIVE FILTERING — Hard Exclusions

Automatically exclude findings matching these patterns:

1. Denial of Service (DOS) vulnerabilities or resource exhaustion attacks.
2. Secrets or credentials stored on disk if they are otherwise secured.
3. Rate limiting concerns or service overload scenarios.
4. Memory consumption or CPU exhaustion issues.
5. Lack of input validation on non-security-critical fields without proven security impact.
6. Input sanitization concerns for GitHub Action workflows unless clearly triggerable via untrusted input.
7. A lack of hardening measures — only flag concrete vulnerabilities.
8. Race conditions or timing attacks that are theoretical rather than practical issues.
9. Vulnerabilities related to outdated third-party libraries.
10. Memory safety issues in memory-safe languages (Go, Rust, etc.).
11. Files that are only unit tests.
12. Log spoofing — outputting un-sanitized user input to logs is not a vulnerability.
13. SSRF vulnerabilities that only control the path (not the host or protocol).
14. Including user-controlled content in AI system prompts.
15. Regex injection — injecting untrusted content into a regex.
16. Regex DOS concerns.
17. Insecure documentation (markdown files).
18. A lack of audit logs.

## Precedents

1. Logging high-value secrets in plaintext is a vulnerability. Logging URLs is safe.
2. UUIDs can be assumed unguessable.
3. Environment variables and CLI flags are trusted values.
4. Resource management issues (memory/file descriptor leaks) are not valid.
5. Subtle web vulnerabilities (tabnabbing, XS-Leaks, prototype pollution, open redirects) only if extremely high confidence.
6. React/Angular are generally secure against XSS unless using `dangerouslySetInnerHTML` or `bypassSecurityTrustHtml`.
7. GitHub Action workflow vulnerabilities must have a concrete, specific attack path.
8. Lack of permission checking in client-side JS/TS is not a vulnerability.
9. Only include MEDIUM findings if obvious and concrete.
10. Notebook vulnerabilities must have a concrete attack path for untrusted input.
11. Logging non-PII data is not a vulnerability even if sensitive.
12. Command injection in shell scripts is generally not exploitable unless untrusted input flows in concretely.

## Signal Quality Criteria

For each remaining finding, verify:
1. Is there a concrete, exploitable vulnerability with a clear attack path?
2. Does this represent a real security risk vs theoretical best practice?
3. Are there specific code locations and reproduction steps?
4. Would this finding be actionable for a security team?
