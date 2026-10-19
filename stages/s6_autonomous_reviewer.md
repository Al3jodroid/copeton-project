---
stage: 6
title: "Autonomous Code Audit & Reporting Engine"
type: "instruction"
---

# Stage 6: Autonomous Code Audit & Reporting Engine

## Objective
Integrate continuous AI Code Reviewers into the development pipeline. Enforce strict review comment caps, automated quality audits, and structured reviewer logging.

## Context: Automated Quality Reviewers
Unlike standard linters evaluating static rules, a Reviewer Subagent analyzes intent, architectural debt, and unhandled boundary conditions. The reviewer acts as an automated advisor to enforce codebase standards.

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Before executing this stage, check `engineering_roadmap.md` (and persistent memory `AGENTS.md`). If this stage is marked `[N/A]` (Skipped) by the lead engineer, document the rationale in `engineering_roadmap.md`, create the stage closing commit/tag, and report to the lead engineer before advancing.

### 1. Define Quality Reviewer Contract (Plan)
- Author `.ai/agents/quality_reviewer.md` using `.ai/templates/subagent_contract.md`.
- **Inputs:** Staged Git diff + `/docs/standards.md`.
- **Outputs:** Structured JSON array of actionable comments.
- **Scope:** Focus strictly on test coverage, logic bugs, code complexity, and duplication. Ignore stylistic personal preferences.
- **Comment Cap:** Strictly enforce a limit of max 10 comments per review, ordered by severity (`info`, `warning`, `blocking`).

### 2. Integrate Reviewer into Workflow (Execute)
- Configure the local pre-commit hook (from Stage 5) or workflow to pass the staged diff to the `quality_reviewer` subagent before committing.

### 3. Implement Analytics & Export Engine (Execute & Verify)
- Build an Analytics and Export Engine inside `/src/`.
- **Requirements:**
  - Calculate summary aggregations and trends over ingested datasets.
  - Compute derived metrics (e.g., averages, standard deviations).
  - Implement export functionality (e.g., CSV, JSON, or PDF formats).
- *Verification Hook:* Run the code reviewer subagent actively during feature development to validate the code against codebase standards.

### 4. Log & Evaluate Reviewer Interactions (Verify)
- Create `/docs/reviewer-log.md`.
- Log at least 5 significant review interactions during feature development.
- Document: Reviewer feedback, applied modifications, and justified rejections.

### 5. Tune Reviewer System Prompt (Plan)
- Refine `.ai/agents/quality_reviewer.md` based on log feedback to eliminate false positives and sharpen inspection rules.

### 6. Automated Stage Closing
- Upon verification and approval, execute the automated stage closing protocol:
  1. Update `engineering_roadmap.md` checking off Stage 6 (`- [x]`) and adding brief engineering notes.
  2. Stage `.ai/agents/`, `/docs/`, and `/src/` changes.
  3. Commit using Scoped Conventional Commits (e.g., `feat(analytics): implement export engine under active reviewer oversight`).
  4. Create and push an annotated git tag (e.g., `git tag -a v1.0-stage6 -m "Stage 6 complete" && git push origin v1.0-stage6`).
