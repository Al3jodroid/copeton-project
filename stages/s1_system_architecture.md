---
stage: 1
title: "System Architecture & Spec-Driven Development"
type: "instruction"
---

# Stage 1: System Architecture & Spec-Driven Development

## Objective
Enforce Spec-Driven Development (SDD) standards. Define technical system architecture, author strict behavioral contracts, write automated test suites, and implement core business logic.

## Context: The Engineering Execution Cycle
For all development phases, the AI assistant must strictly adhere to the 5-stage Engineering Cycle:
1. **Explore:** Assess the system state, dependencies, and requirements before action.
2. **Plan/Design:** Write technical specifications or system design documents before modifying code.
3. **Approve:** The AI assistant proposes; the lead engineer decides. **The AI must pause and wait for the lead engineer's explicit sign-off before writing test suites or implementation code.**
4. **Delegate/Execute:** Implement the code strictly scoped in the approved plan.
5. **Verify:** Execute verification scripts and automated test suites to validate completeness.

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Before executing this stage, check `engineering_roadmap.md` (and persistent memory `AGENTS.md`). If this stage is marked `[N/A]` (Skipped) by the lead engineer, document the rationale in `engineering_roadmap.md`, create the stage closing commit/tag, and report to the lead engineer before advancing.

### 1. Define System Architecture (Explore & Plan)
- Review the product requirements in `/docs/business_brief.md` (or `.ai/templates/business_brief.md`).
- Draft the system architecture document: `/docs/architecture.md`.
- Specify the chosen tech stack, database schemas, folder conventions, 2-3 architectural patterns, and engineering rules (e.g., error handling, logging, testing conventions).
- *Verification Hook:* Present this architecture contract to the lead engineer, resolve clarifications, and wait for approval before proceeding.

### 2. Author Core Technical Specifications (Plan)
- Create a new specification file: `/docs/specs/core_logic.md`.
- Strictly follow the structure of `.ai/templates/technical_specification.md`.
- **Requirements:**
  - Explicit input schemas, validation limits, and data types.
  - Deterministic output schema formats.
  - Corner cases, system constraints, and error response models.
  - At least 3 concrete, verifiable Acceptance Criteria (inputs -> expected outputs).
- *Verification Hook:* Explicitly pause and query the lead engineer to resolve any specification ambiguities.

### 3. Test-First Implementation (Delegate)
- Upon spec approval, translate the spec Acceptance Criteria directly into automated test suites.
- Do not write application logic yet. Ensure tests run and fail as expected (Red phase).

### 4. Implement & Verify Core Logic (Execute & Verify)
- Write production-grade code inside `/src/` to satisfy the specification.
- Run the automated test suite. Iterate until all tests pass successfully (Green phase).
- Ensure code satisfies formatting and static analysis checks.

### 5. Automated Stage Closing
- Once the core test suite passes and the lead engineer approves, execute the automated stage closing protocol:
  1. Update `engineering_roadmap.md` checking off Stage 1 (`- [x]`) and adding brief engineering notes.
  2. Stage all modifications inside `/docs` and `/src`.
  3. Commit the changes using Scoped Conventional Commits (e.g., `feat(core): implement core business logic module using SDD`).
  4. Create and push an annotated git tag (e.g., `git tag -a v1.0-stage1 -m "Stage 1 complete" && git push origin v1.0-stage1`).