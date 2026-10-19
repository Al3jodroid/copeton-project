---
stage: 3
title: "Subagent Automation & Deterministic Processing Engine"
type: "instruction"
---

# Stage 3: Subagent Automation & Deterministic Processing Engine

## Objective
Deploy specialized CLI subagents with scoped tool permissions. Implement a deterministic rule-based processing engine and verify subagent tool transferability.

## Context: Subagents vs. Application Logic
- **Subagents:** Scoped CLI tools with distinct identities, system prompts, restricted tool permissions, and strict input/output interfaces. They act as autonomous engineering tools (e.g., test generators, module auditors) to accelerate development.
- **Application Logic:** The core application features being built must be strictly deterministic, evaluating logic rules in order without runtime LLM dependencies.

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Before executing this stage, check `engineering_roadmap.md` (and persistent memory `AGENTS.md`). If this stage is marked `[N/A]` (Skipped) by the lead engineer, document the rationale in `engineering_roadmap.md`, create the stage closing commit/tag, and report to the lead engineer before advancing.

### 1. Author the Subagent Contract (Plan)
- Select a specialized development subagent (e.g., Test Generator, Module Reviewer, or Technical Debt Auditor).
- Define the subagent in `.ai/agents/` (e.g., `test_generator.md`).
- Strictly use `.ai/templates/subagent_contract.md` to define its role, scoped tool permissions, and system prompt. Do not grant unnecessary tools.

### 2. Implement Deterministic Rule Engine (Execute)
- Write deterministic business rules in `/src/` for a Rule-Based Processing Engine.
- The module must take ingested data (from Stage 2) and evaluate rules sequentially (e.g., condition evaluation -> fallback handling -> user overrides).
- *Constraint:* Runtime code must remain 100% deterministic with zero LLM dependencies.

### 3. Delegate Tasks to Subagent (Delegate)
- Issue a detailed task brief to the newly authored subagent (e.g., "Generate a comprehensive unit test suite covering edge cases and override rules for the Rule Engine").
- Invoke the subagent to execute the task on the target module code.

### 4. Verify Subagent Transferability (Verify)
- Validate the subagent's versatility by running it on a different target module (e.g., the Stage 2 data ingestion skill).
- If the subagent makes invalid assumptions, refine its prompt and contract in `.ai/agents/`.

### 5. Document Architecture Decisions (Plan/ADR)
- Author an Architecture Decision Record in `/docs/` using `.ai/templates/architecture_decision_record.md`.
- Document why this subagent was created, its tool permission boundary, and how the rule engine handles logical conflicts.

### 6. Automated Stage Closing
- Upon verification and approval, execute the automated stage closing protocol:
  1. Update `engineering_roadmap.md` checking off Stage 3 (`- [x]`) and adding brief engineering notes.
  2. Stage `.ai/agents/`, `/docs/`, and `/src/` changes.
  3. Commit using Scoped Conventional Commits (e.g., `feat(engine): implement rule-based processing engine`).
  4. Create and push an annotated git tag (e.g., `git tag -a v1.0-stage3 -m "Stage 3 complete" && git push origin v1.0-stage3`).