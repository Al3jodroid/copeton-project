---
stage: 9
title: "Deployment, Containerization & Release Infrastructure"
type: "instruction"
---

# Stage 9: Deployment, Containerization & Release Infrastructure

## Objective
Establish production deployment pipelines, containerization/build packaging, environment configuration standards, automated release workflows, and post-deployment observability.

## Context: Production Release Engineering
Completing application code and security audits is necessary but insufficient for production delivery. Stage 9 bridges implementation with release operations:
- **Environment Isolation:** Hard boundaries between Development, Staging, and Production environments with zero secrets checked into version control.
- **Reproducible Artifacts:** Immutable container images (Dockerfile / Containerfile) or platform build artifacts (APK, IPA, production web bundles).
- **Automated CI/CD:** Automated verification gates, build packaging, and deployment triggers upon release tagging.

## AI Engineering Execution Protocol

- **Stage Skip Rule:** Before executing this stage, check `engineering_roadmap.md` (and persistent memory `AGENTS.md`). If this stage is marked `[N/A]` (Skipped) by the lead engineer, document the rationale in `engineering_roadmap.md`, create the stage closing commit/tag, and report to the lead engineer before advancing.

### 1. Configure Production Environment Templates (Plan)
- Create `.env.example` at the root of the repository.
- Document all environment variables required for application startup:
  - Database connection strings & connection pool limits.
  - Authentication secret keys, token expiration windows, and CORS origins.
  - Logging levels (`DEBUG`, `INFO`, `WARN`, `ERROR`) and telemetry endpoints.
- *Rule:* Ensure `.env` is listed inside `.gitignore` and zero credentials or real API keys are present in `.env.example`.

### 2. Build Containerization & Build Packaging (Execute)
- Author production build scripts or container configurations at the repository root:
  - Create `Dockerfile` (or stack-specific container/build instructions).
  - Use multi-stage builds to minimize image size and strip development tooling from the final production runtime.
  - Enforce non-root user execution (`USER node` / `USER appuser`) for security compliance.
- *Verification Hook:* Build the production container or execute the release build script locally. Verify the build completes with zero errors.

### 3. Implement Automated CI/CD Workflows (Execute)
- Configure an automated deployment pipeline (e.g., `.github/workflows/deploy.yml` or stack equivalent).
- **Pipeline Steps:**
  1. **Lint & Test Gate:** Run linter, static analysis, unit tests, and security blocker checks.
  2. **Build Step:** Build container image or production application bundle upon git tag push.
  3. **Deploy Step:** Deploy built artifacts to staging/production infrastructure upon release approval.

### 4. Implement Post-Deployment Health Check (Execute & Verify)
- Build or verify a production health check endpoint (`/health` or `/status`) in `/src/`.
- The endpoint must verify:
  - System runtime availability and status (`200 OK`).
  - Active database connection health.
  - Critical upstream service availability.
- *Verification Hook:* Run the containerized app locally, execute a GET request to `/health`, and verify a structured JSON health response is returned.

### 5. Generate Release Documentation & Changelog (Plan/Docs)
- Create `/docs/release_notes.md` using `.ai/templates/release_notes.md` (or `templates/docs/release_notes.md`).
- Document: Summary of features (`feat`), bug fixes (`fix`), security enhancements (`security`), breaking changes, and exact deployment steps for version `v1.0.0`.

### 6. Automated Stage Closing
- Upon build verification and lead engineer sign-off, execute the automated stage closing protocol:
  1. Update `engineering_roadmap.md` checking off Stage 9 (`- [x]`) and adding brief release notes.
  2. Stage `.env.example`, `Dockerfile`, CI/CD workflows, `/docs/release_notes.md`, and `/src/` changes.
  3. Commit using Scoped Conventional Commits (e.g., `chore(release): bootstrap containerization, CI/CD pipeline, and v1.0.0 release notes`).
  4. Create and push an annotated release milestone tag: `git tag -a v1.0.0 -m "Release v1.0.0 complete" && git push origin v1.0.0`.
