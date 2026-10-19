---
stage: 8
title: "Security Guardrails & Multi-Tenant Data Isolation"
type: "instruction"
---

# Stage 8: Security Guardrails & Multi-Tenant Data Isolation

## Objective
Deploy an automated AI Security Blocker in local Git hooks. Implement production authentication, cryptographic session management, and multi-tenant data isolation.

## Context: Security Blocker vs. Quality Reviewer
A Security Reviewer differs from a Quality Reviewer:
- **Zero-Tolerance for Vulnerabilities:** A quality comment is technical debt; a security vulnerability is an enterprise incident. The security blocker must enforce zero false-negatives on critical vectors.
- **Hard Commit Blocking:** Unsanitized queries, exposed secrets, broken access controls, or weak crypto must abort commits immediately.
- **OWASP Domain Scope:** Focuses specifically on OWASP Top 10 vulnerabilities, LLM Top 10 risks, and prompt injection exploits.

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Before executing this stage, check `engineering_roadmap.md` (and persistent memory `AGENTS.md`). If this stage is marked `[N/A]` (Skipped) by the lead engineer, document the rationale in `engineering_roadmap.md`, create the stage closing commit/tag, and report to the lead engineer before advancing.

### 1. Author Security Reviewer Contract (Plan)
- Define `.ai/agents/security_reviewer.md` using `.ai/templates/subagent_contract.md`.
- **Audit Scope:** Credentials handling, session security, authorization boundaries, input injection, PII leakages, and prompt injection boundaries.
- **Severities:** Categorize outputs strictly as `info`, `warning`, or `blocking`.
- **Output Format:** JSON array returning file, line, severity, description, and OWASP references.

### 2. Configure Blocking Pre-Commit Hooks (Execute)
- Configure the local git pre-commit hook script to pass staged diffs to `security_reviewer.md`.
- **Hard Enforcement:** The hook script must parse the JSON output and **abort the commit immediately** if any finding with severity `blocking` is returned.

### 3. Implement Cryptographic Auth & Sessions (Delegate & Verify)
- Update `/docs/architecture.md` defining identity and authentication interfaces.
- Implement authentication and session modules in `/src/`.
- **Production Security Requirements:**
  - Hash passwords using secure cryptographic functions (e.g., Argon2id or Bcrypt). Plain SHA-256 or un-salted hashes are forbidden.
  - Implement rate-limiting on authentication boundaries to mitigate brute-force attacks.
  - Manage sessions using secure, HTTP-only, encrypted tokens or JWTs with strict expiration.

### 4. Enforce Multi-Tenant Data Isolation (Delegate)
- Update core data models so all records reference an explicit owner/tenant identifier.
- Enforce tenant isolation filtering on all database queries, business rules, and report exports.

### 5. Execute Access Boundary Penetration Tests (Verify)
- Author negative security test suites verifying isolation boundaries:
  - Tenant A attempts to access Tenant B resources via direct resource identifiers (IDOR).
  - Tenant A attempts unauthorized modification or export of Tenant B data.
  - Access is attempted without valid auth tokens or with tampered credentials.
- *Requirement:* All negative security tests must fail closed with sanitized 401/403 responses without leaking internal stack info.

### 6. Audit & Refine Security Blocker (Plan)
- Log security interactions in `/docs/reviewer-log.md`. Refine `.ai/agents/security_reviewer.md` system prompt to fix false-positives while retaining blocking rules.

### 7. Automated Stage Closing
- Upon verification and approval, execute the automated stage closing protocol:
  1. Update `engineering_roadmap.md` checking off Stage 8 (`- [x]`) and adding brief engineering notes.
  2. Stage `.ai/agents/`, `/docs/`, and `/src/` changes.
  3. Commit using Scoped Conventional Commits (e.g., `feat(auth): implement multi-tenant data isolation and blocking security hook`).
  4. Create and push an annotated git tag (e.g., `git tag -a v1.0-stage8 -m "Stage 8 complete" && git push origin v1.0-stage8`).
