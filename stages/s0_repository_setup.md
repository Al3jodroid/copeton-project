---
stage: 0
title: "Repository Architecture & Engineering Baseline"
type: "instruction"
---

# Stage 0: Repository Architecture & Engineering Baseline

## Objective
Bootstrap the project repository, establish standard folder architecture, configure persistent AI engineering rules, and deploy automated Markdown templates.

## Context: Repository Architecture & Engineering Baseline
Every production project requires a clean, reproducible folder structure, persistent AI instructions, standardized markdown templates, and git tracking conventions before any application code is written.

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Stage 0 is required for all projects to establish repository architecture and persistent rules (cannot be skipped).

### 1. Repository & Directory Architecture Setup
- Initialize a new Git repository in the working directory if not already done.
- Generate the foundational folder structure for the application:
  - `/src`: For all application source code.
  - `/docs`: For technical specifications and architecture decision records. Inside this folder, create an `architecture.md` living contract.
  - `.ai/agents/` and `.ai/skills/`: To store custom agent prompt definitions and skill extensions.
  - `.ai/templates/`: To store standardized Markdown templates for project documentation.
  - `.gitignore`: Production ignore rules based on the chosen technology stack.

### 2. Deploy Formatting Templates
The templates are pre-defined in `/templates/` of this repository. Copy them into `.ai/templates/` and the active `/docs/` directory based on their operational role:

> [!NOTE]
> **Template Destination Rules:**
> - **AI Blueprints (`.ai/templates/`):** Clean schemas (`technical_specification.md`, `architecture_decision_record.md`, `release_notes.md`, `subagent_contract.md`, `skill_extension.md`) cached for the AI to reference mid-project when generating new specifications or contracts.
> - **Operational Guides (`/docs/`):** Permanent team reference manuals (`change_management.md`).
> - **Active Seed Files (`/docs/` & `.ai/templates/`):** Working requirement documents (`business_brief.md`) populated immediately for the active application.

- Copy `/templates/docs/business_brief.md` to `.ai/templates/business_brief.md` and `/docs/business_brief.md`
- Copy `/templates/docs/technical_specification.md` to `.ai/templates/technical_specification.md`
- Copy `/templates/docs/architecture_decision_record.md` to `.ai/templates/architecture_decision_record.md`
- Copy `/templates/docs/change_management.md` to `/docs/change_management.md`
- Copy `/templates/docs/release_notes.md` to `.ai/templates/release_notes.md`
- Copy `/templates/ai/subagent_contract.md` to `.ai/templates/subagent_contract.md`
- Copy `/templates/ai/skill_extension.md` to `.ai/templates/skill_extension.md`

### 3. Generate Project README
- Create and populate the root `README.md` file.
- **The README must include:**
  - **Project Title:** The name of the application.
  - **Overview:** A concise executive summary of the system.
  - **Tech Stack:** The specific language, framework, database, and tooling stack chosen for the project.
  - **Directory Layout:** An explanation of `/src`, `/docs`, and `.ai` directories.
  - **Engineering Conventions:** A note specifying Spec-Driven Development (SDD) and Scoped Conventional Commits (`<type>(<scope>): <description>`).

### 4. Persistent Project Memory Configuration
- Create a persistent project memory file at the root of the repository (e.g., `AGENTS.md` or `AI_RULES.md`) to ensure persistent engineering constraints across sessions.
- **Stage Overrides:** Record any explicitly skipped or customized stages in `AGENTS.md` so the AI assistant respects stage scope boundaries throughout the project lifecycle.
- **Commit Convention:** Write Scoped Conventional Commits rules (`<type>(<scope>): <description>`) into `AGENTS.md`.

### 5. Engineering Execution Roadmap Setup & Stage Tailoring
- Copy `/templates/execution/engineering_roadmap.md` to the root of the repository as `engineering_roadmap.md`.
- Ask the lead engineer to populate the header fields (Lead Engineer, Chosen AI Assistant, Chosen Stack, and Start Date).
- **Configure Stage Tailoring:** Review the Project Stage Tailoring Matrix in `engineering_roadmap.md`. Mark non-applicable stages as `[N/A]` with a short rationale (e.g. `Stage 4: Skipped — Single-agent application`).

### 6. Automated Stage Closing
- Upon repository bootstrap completion and lead engineer approval, execute the automated stage closing protocol:
  1. Verify all acceptance criteria for Stage 0 are met.
  2. Update `engineering_roadmap.md` checking off Stage 0 (`- [x]`) and adding brief bootstrap notes.
  3. Configure Git identity if not already set.
  4. Stage all newly created files and directories.
  5. Commit using Scoped Conventional Commits (e.g., `chore(stage-0): repository bootstrap and persistent AI rules`).
  6. Create and push an annotated milestone tag indicating stage completion: `git tag -a v1.0-stage0 -m "Stage 0 complete" && git push origin v1.0-stage0`.
