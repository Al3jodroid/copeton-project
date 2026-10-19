---
stage: 5
title: "Quality Assurance Baselines & Static Code Analysis"
type: "instruction"
---

# Stage 5: Quality Assurance Baselines & Static Code Analysis

## Objective
Establish production quality baselines. Implement automated linting, code formatting, test coverage thresholds, and local pre-commit quality gates.

## Context: Trust but Verify
Rapid development often accumulates technical debt. Before adding more components, we must run automated audits and refactor code to ensure structural integrity and compliance with coding conventions.

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Before executing this stage, check `engineering_roadmap.md` (and persistent memory `AGENTS.md`). If this stage is marked `[N/A]` (Skipped) by the lead engineer, document the rationale in `engineering_roadmap.md`, create the stage closing commit/tag, and report to the lead engineer before advancing.

### 1. Generate Baseline Quality Audit (Explore)
- Audit `/src/` and report metrics: lines of code, code complexity, test coverage percentage, and duplicate blocks.
- Document findings in `/docs/audit/quality-base.md`.

### 2. Codify Quality Standards (Plan)
- Create `/docs/standards.md`.
- Define system standards: target test coverage (e.g. 80%), formatter and linter rules, naming conventions, and error-handling requirements.
- Reference this file inside `/docs/architecture.md` as the quality source of truth.

### 3. Configure Tooling & Formatting (Execute)
- Configure the linter and formatter for the stack (e.g., ESLint/Prettier, Ruff/Black, Cargo Clippy/Rustfmt).
- Run a repository-wide formatting pass. Save this as a dedicated git commit.

### 4. Remediate Test Gaps & Refactor (Execute & Verify)
- Write unit tests to address the gaps identified in the baseline report and reach target coverage.
- Identify the 3 most complex functions and refactor them for readability and performance.
- *Verification Hook:* Propose a step-by-step refactoring plan to the lead engineer. Ensure all tests pass successfully between each refactoring step. Do not modify massive code blocks in a single iteration.

### 5. Deploy Automated Pre-Commit Gates (Execute)
- Implement a git pre-commit hook (or a local validation script `ci.sh`).
- The script must automatically execute the formatter, linter, and test suite, aborting the commit if any check fails or if test coverage drops below the defined standard.

### 6. Generate Verification Quality Audit (Verify)
- Audit `/src/` again.
- Save the report as `/docs/audit/quality-v2.md` and compare metrics against the baseline.

### 7. Automated Stage Closing
- Once quality gates pass and the lead engineer approves, execute the automated stage closing protocol:
  1. Update `engineering_roadmap.md` checking off Stage 5 (`- [x]`) and adding brief engineering notes.
  2. Stage all modifications (keeping the formatting pass and refactoring commits separate).
  3. Commit using Scoped Conventional Commits (e.g., `chore(quality): establish quality baselines and pre-commit verification gates`).
  4. Create and push an annotated git tag (e.g., `git tag -a v1.0-stage5 -m "Stage 5 complete" && git push origin v1.0-stage5`).
