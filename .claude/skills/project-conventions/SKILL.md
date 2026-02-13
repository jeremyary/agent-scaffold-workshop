---
description: Customizable project conventions template. Adapt these settings to match your specific project's technology stack, structure, and standards.
user_invocable: false
---

# Project Conventions

Customize the sections below to match your project. All agents reference these conventions when making implementation decisions.

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | Python | 3.11+ |
| Framework | FastAPI | latest |
| OCR Engine | Tesseract (pytesseract) | latest |
| PDF Processing | pdf2image + Pillow | latest |
| Data Validation | Pydantic | 2.x |
| Testing | pytest | latest |
| Linting / Formatting | Ruff | latest |
| Package Manager | uv | latest |
| Container | Podman / Docker | — |
| Deployment | OpenShift / Kubernetes | — |

## Project Structure

```
pdf-processing-quickstart/
├── src/
│   └── app/
│       ├── __init__.py
│       ├── main.py              # FastAPI application entry point
│       ├── config.py            # Application configuration
│       ├── api/
│       │   └── routes/          # API route handlers
│       ├── models/              # Pydantic request/response models
│       └── services/            # Business logic (OCR, PDF processing)
├── tests/
│   ├── unit/
│   └── integration/
├── uploads/                     # Uploaded PDF storage (gitignored)
├── deploy/
│   └── openshift/               # OpenShift deployment manifests
├── plans/                       # SDD planning artifacts
│   └── reviews/                 # Agent review documents
├── docs/
├── pyproject.toml
├── Makefile
└── Containerfile                # Container build file
```

## Planning Artifacts (SDD Workflow)

When following the Spec-Driven Development workflow (see `workflow-patterns/SKILL.md`), planning artifacts live in `plans/` with agent reviews in `plans/reviews/`.

| Artifact | Path | Produced By |
|----------|------|-------------|
| Product plan | `plans/product-plan.md` | @product-manager |
| Architecture design | `plans/architecture.md` | @architect |
| Requirements document | `plans/requirements.md` | @requirements-analyst |
| Technical design (per phase) | `plans/technical-design-phase-N.md` | @tech-lead |
| Agent review | `plans/reviews/<artifact>-review-<agent-name>.md` | Reviewing agent |
| Orchestrator review | `plans/reviews/<artifact>-review-orchestrator.md` | Main session (orchestrator) |
| Work breakdown (per phase) | `plans/work-breakdown-phase-N.md` | @project-manager |

### Review File Naming Convention

```
plans/reviews/product-plan-review-architect.md
plans/reviews/product-plan-review-security-engineer.md
plans/reviews/product-plan-review-orchestrator.md
plans/reviews/architecture-review-security-engineer.md
plans/reviews/architecture-review-orchestrator.md
plans/reviews/requirements-review-orchestrator.md
plans/reviews/technical-design-phase-1-review-code-reviewer.md
plans/reviews/technical-design-phase-1-review-orchestrator.md
```

## Environment Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `APP_ENV` | No | `development`, `staging`, `production` (default: `development`) |
| `PORT` | No | Server port (default: 8000) |
| `UPLOAD_DIR` | No | Directory for uploaded PDFs (default: `./uploads`) |
| `LOG_LEVEL` | No | Logging level (default: `info`) |

## Cross-References

Detailed conventions are defined in the rules files — do not duplicate here:

- **Naming:** `python-style.md`
- **Error handling:** `error-handling.md`
- **Git workflow:** `git-workflow.md`
- **API design:** `api-conventions.md`
