---
stage: 4
title: "Multi-Agent Orchestration & Aggregation Pipelines"
type: "instruction"
---

# Stage 4: Multi-Agent Orchestration & Aggregation Pipelines

## Objective
Orchestrate multi-agent pipelines for complex domain tasks. Implement deterministic aggregation and threshold alerting systems using bounded, collaborative subagent architectures.

## Context: Multi-Agent Coordination
Complex software tasks are rarely solved efficiently by a single monolithic prompt. Instead, we coordinate specialized subagents collaborating through design patterns:
- **Pipeline (Sequential):** The output of one subagent becomes the input of the next (e.g., Schema Designer -> Logic Implementer -> Test Generator).
- **Fan-out (Parallel):** Independent subagents work concurrently, and a consolidator merges their outputs (e.g., parallel Performance and Security auditors).

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Before executing this stage, check `engineering_roadmap.md` (and persistent memory `AGENTS.md`). If this stage is marked `[N/A]` (Skipped) by the lead engineer, document the rationale in `engineering_roadmap.md`, create the stage closing commit/tag, and report to the lead engineer before advancing.

### 1. Design the Coordination Pipeline (Plan)
- Define at least three specialized subagents in `.ai/agents/` using the standard `.ai/templates/subagent_contract.md`.
- *Recommended Sequential Pipeline Layout:*
  1. **Schema Designer:** Evaluates features and generates data interfaces and function contracts.
  2. **Logic Implementer:** Implements deterministic code matching the schemas.
  3. **Test Generator:** Writes unit tests for the implemented logic.

### 2. Document Coordination Architecture (Plan/ADR)
- Draft an ADR in `/docs/` using `.ai/templates/architecture_decision_record.md` to justify the selected multi-agent coordination pattern (e.g. Pipeline vs. Fan-out) and define how pipeline errors are mitigated.

### 3. Implement Data Aggregation & Alerting (Delegate & Execute)
- Coordinate the subagent pipeline to implement a deterministic Data Aggregation and Alerting Engine in `/src/`.
- **Requirements:**
  - **Aggregations:** Run calculations, metrics summaries, and projections on ingested datasets.
  - **Threshold Alerting:** Detect anomalies or thresholds based on statistical variations (e.g., standard deviations from the mean).
  - **Digests:** Compile calculated metrics into structured, template-based report summaries.
- *Constraint:* Ensure code contains zero runtime LLM dependencies.

### 4. Evaluate Orchestration Efficiency (Verify)
- Create `/docs/coordination-metrics.md` to evaluate the multi-agent execution cost.
- Detail: Total pipeline loops, handoff bottlenecks, and whether parallel reviewing would improve throughput.

### 5. Automated Stage Closing
- Upon verification and approval, execute the automated stage closing protocol:
  1. Update `engineering_roadmap.md` checking off Stage 4 (`- [x]`) and adding brief engineering notes.
  2. Stage `.ai/agents/`, `/docs/`, and `/src/` changes.
  3. Commit using Scoped Conventional Commits (e.g., `feat(pipeline): implement multi-agent orchestration for threshold alerts`).
  4. Create and push an annotated git tag (e.g., `git tag -a v1.0-stage4 -m "Stage 4 complete" && git push origin v1.0-stage4`).
