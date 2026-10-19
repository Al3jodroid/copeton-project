---
stage: 2
title: "Data Ingestion & Transformation Skill Infrastructure"
type: "instruction"
---

# Stage 2: Data Ingestion & Transformation Skill Infrastructure

## Objective
Develop reusable AI Skill contracts for standardized data ingestion. Enforce strict input validation, deterministic parsing, and comprehensive integration testing.

## Context: Persistent AI Skills
To ingest unstructured, semi-structured, or complex external data formats (e.g., CSV, JSON, raw logs, XML) without creating fragile, ad-hoc parser scripts, we construct a reusable AI Skill contract:
- **Skill Contract:** A persistent prompt file saved in `.ai/skills/`, structured using `skill_extension.md`.
- **Decoupled Operation:** The skill handles schema extraction and translation, outputting standardized schemas directly consumed by the application code.

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Before executing this stage, check `engineering_roadmap.md` (and persistent memory `AGENTS.md`). If this stage is marked `[N/A]` (Skipped) by the lead engineer, document the rationale in `engineering_roadmap.md`, create the stage closing commit/tag, and report to the lead engineer before advancing.

### 1. Define the Data Parser Skill (Plan)
- Identify a raw external dataset or log format to ingest.
- Author the ingestion skill contract inside `.ai/skills/data_parser.md`.
- Strictly adhere to the `.ai/templates/skill_extension.md` structure.
- **Requirements:** Define expected raw input schemas, validation limits, strict output structures (matching Stage 1 core logic schemas), extraction steps, and at least 2 detailed examples.

### 2. Implement Deterministic Parser Code (Execute)
- Write deterministic parsing and schema-mapping code in `/src/` to execute the data transformation.
- Ensure the parser does not call external LLMs at runtime to ensure performance, reliability, and cost-efficiency.

### 3. Integration & Edge-Case Testing (Verify)
- Write automated test cases in `/src/` to verify the parser works on valid sample data.
- Test parsing failure paths (e.g., malformed lines, missing headers, out-of-bound variables) to ensure the system fails safely.
- Verify that the output of the parser seamlessly integrates with the Stage 1 core logic module.

### 4. Document Ingestion Decisions (Plan/ADR)
- Create a new Architecture Decision Record in `/docs/` using `.ai/templates/architecture_decision_record.md`.
- Document data ingestion design trade-offs, parser performance, and error-handling decisions.

### 5. Automated Stage Closing
- Once parsing tests pass and the lead engineer approves, execute the automated stage closing protocol:
  1. Update `engineering_roadmap.md` checking off Stage 2 (`- [x]`) and adding brief engineering notes.
  2. Stage the `.ai/skills/`, `/docs/`, and `/src/` changes.
  3. Commit the changes using Scoped Conventional Commits (e.g., `feat(parser): implement data ingestion skill and parser tests`).
  4. Create and push an annotated git tag (e.g., `git tag -a v1.0-stage2 -m "Stage 2 complete" && git push origin v1.0-stage2`).
