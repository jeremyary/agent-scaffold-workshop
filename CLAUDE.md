# PDF Processing Quickstart

> **A Red Hat Quickstart demonstrating PDF upload, OCR text extraction, and review workflows using Python and FastAPI.**

## Project Context

| Attribute | Value |
|-----------|-------|
| Maturity | Proof-of-Concept |
| Domain | Document processing |
| Primary Users | Red Hat developers and customers exploring PDF processing patterns |
| Compliance | Red Hat AI Policy |

## Goals

1. Demonstrate PDF upload via a REST API built with FastAPI
2. Extract text from uploaded PDFs using OCR (Tesseract)
3. Provide a review workflow for inspecting and validating OCR results
4. Serve as a reusable quickstart template deployable to OpenShift

## Non-Goals

- Production-grade high-availability deployment (future scope)
- Support for document formats beyond PDF
- Machine learning model training or fine-tuning
- User authentication or multi-tenancy

## Constraints

- Python 3.11+ with FastAPI as the sole backend framework
- OCR via Tesseract (open-source, Fedora-packaged)
- Local dev first; OpenShift deployment is a future target
- All dependencies must use Fedora-allowed licenses

## Stakeholder Preferences
<!-- Accumulates over time as agents learn from interactions. Run /setup for initial values. -->

| Preference Area | Observed Pattern |
|-----------------|-----------------|

## Maturity Expectations

This project is at **Proof-of-Concept** maturity. Quality expectations:

- **Testing:** Smoke tests only
- **Error handling:** Console output is fine
- **Security:** Don't store real secrets
- **Documentation:** README with setup steps
- **Performance:** Ignore unless broken
- **Code review:** Optional
- **Infrastructure:** Local dev only

See `.claude/rules/maturity-expectations.md` for the full reference.

## Red Hat AI Compliance

All AI-assisted work in this project must comply with Red Hat's internal AI policies. The full machine-enforceable rules are in `.claude/rules/ai-compliance.md`. Summary of obligations:

1. **Human-in-the-Loop** — All AI-generated code must be reviewed, tested, and validated by a human before merge
2. **Sensitive Data Prohibition** — Never input confidential data, PII, credentials, or internal hostnames into AI tools
3. **AI Marking** — Include `// This project was developed with assistance from AI tools.` (or language equivalent) at the top of AI-assisted files, and use `Assisted-by:` / `Generated-by:` commit trailers
4. **Copyright & Licensing** — Verify generated code doesn't reproduce copyrighted implementations; all dependencies must use [Fedora Allowed Licenses](https://docs.fedoraproject.org/en-US/legal/allowed-licenses/)
5. **Upstream Contributions** — Check upstream project AI policies before contributing AI-generated code; default to disclosure
6. **Security Review** — Treat AI-generated code with the same or higher scrutiny as human-written code, especially for auth, crypto, and input handling

See `docs/ai-compliance-checklist.md` for the developer quick-reference checklist.

## Key Decisions

- **Language:** Python 3.11+
- **Framework:** FastAPI
- **OCR Engine:** Tesseract (via pytesseract)
- **PDF Handling:** pdf2image + Pillow for PDF-to-image conversion
- **Data Validation:** Pydantic v2
- **Package Manager:** uv
- **Testing:** pytest
- **Linting:** Ruff
- **Container:** Podman / Docker
- **Deployment Target:** OpenShift (future), local dev (now)

---

## Agent System

This project uses a multi-agent system with specialized Claude Code agents. The main session handles routing and orchestration using the routing matrix in `.claude/CLAUDE.md`. Each agent has a defined role, model tier, and tool set optimized for its task.

### Quick Reference — "I need to..."

| Need | Agent | Command |
|------|-------|---------|
| Plan a feature or large task | **Main session** | Describe what you need; routing matrix and workflow-patterns skill guide orchestration |
| Shape a product idea into a plan | **Product Manager** | `@product-manager` |
| Gather requirements | **Requirements Analyst** | `@requirements-analyst` |
| Design system architecture | **Architect** | `@architect` |
| Design feature-level implementation approach | **Tech Lead** | `@tech-lead` |
| Break work into epics & stories | **Project Manager** | `@project-manager` |
| Write backend/API code | **Backend Developer** | `@backend-developer` |
| Build UI components | **Frontend Developer** | `@frontend-developer` |
| Design database schema | **Database Engineer** | `@database-engineer` |
| Design API contracts | **API Designer** | `@api-designer` |
| Review code quality | **Code Reviewer** | `@code-reviewer` |
| Write or fix tests | **Test Engineer** | `@test-engineer` |
| Audit security | **Security Engineer** | `@security-engineer` |
| Optimize performance | **Performance Engineer** | `@performance-engineer` |
| Set up CI/CD or infra | **DevOps Engineer** | `@devops-engineer` |
| Define SLOs & incident response | **SRE Engineer** | `@sre-engineer` |
| Debug a problem | **Debug Specialist** | `@debug-specialist` |
| Write documentation | **Technical Writer** | `@technical-writer` |

### How It Works

1. **Describe what you need** — for non-trivial tasks, the main session uses the routing matrix and workflow-patterns skill to select agents and sequence work.
2. **Use a specialist directly** when you know exactly which agent you need (e.g., `@backend-developer`).
3. **Rules files** enforce project conventions automatically — global rules are imported below, and path-scoped rules (API, UI, database development) load automatically for matching files.
4. **Spec-Driven Development** is the default for non-trivial features — plan review before code review, machine-verifiable exit conditions, and anti-rubber-stamping governance.
5. **Skills** provide workflow templates and project convention references.

## Project Conventions

### Always-loaded rules (all sessions)

@.claude/rules/ai-compliance.md
@.claude/rules/python-style.md
@.claude/rules/git-workflow.md
@.claude/rules/testing.md
@.claude/rules/security.md
@.claude/rules/agent-workflow.md
@.claude/rules/review-governance.md

### Path-scoped rules (load automatically when editing matching files)

<!-- These rules are NOT @-imported to reduce context pressure on orchestrator sessions. -->
<!-- They load automatically via path-scoping when agents work on files in src/. -->
<!-- See each rule file's frontmatter for its path scope. -->
<!-- - .claude/rules/error-handling.md      → src/app/** -->
<!-- - .claude/rules/observability.md       → src/app/** -->
<!-- - .claude/rules/api-conventions.md     → src/app/api/** -->
<!-- - .claude/rules/architecture.md        → src/** -->
<!-- - .claude/rules/maturity-expectations.md (no path scope — loaded on demand) -->

## Project Commands

```bash
uv sync                         # Install all dependencies
uv run pytest                   # Run tests
uv run ruff check src/          # Lint
uv run ruff format --check src/ # Format check
uv run uvicorn app.main:app --reload  # Run dev server
```
