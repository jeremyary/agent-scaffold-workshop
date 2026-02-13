# ADR-0001: Monorepo Package Structure

## Status
Accepted

## Context
The system requires a Turborepo monorepo (stakeholder mandate) with a React 19 frontend, FastAPI backend, and PostgreSQL database. The existing scaffold has no `packages/` directory -- the structure must be created from scratch in Phase 1. The key question is how to organize the code: how many packages, what are their boundaries, and what dependency rules apply.

## Options Considered

### Option 1: Two packages (ui, api -- database models inline in api)
- **Pros:** Simpler structure; fewer build targets; database models co-located with their consumers
- **Cons:** Database models and migrations coupled to the API package; harder to share models if a CLI or worker needs them; migration tooling mixed with API application code

### Option 2: Three packages (ui, api, db)
- **Pros:** Clear separation of concerns; database package is independently testable and reusable; migrations isolated from application code; Alembic configuration is self-contained; downstream packages (API, potential future workers) can depend on db without depending on each other
- **Cons:** Slightly more configuration; one more build target; cross-package Python imports require careful path management

### Option 3: Four packages (ui, api, db, shared)
- **Pros:** Shared TypeScript types between frontend and API; common utilities
- **Cons:** Over-engineering for this system -- frontend and backend use different languages (TypeScript vs Python); a shared package implies runtime dependency sharing, which does not apply here; adds complexity without clear benefit

## Decision
**Option 2: Three packages (ui, api, db).**

The database package (`packages/db`) contains SQLAlchemy models, Alembic migrations, and seed data. The API package (`packages/api`) depends on `packages/db` for model imports. The UI package (`packages/ui`) is fully standalone and communicates with the API exclusively via HTTP.

This structure reflects the actual dependency graph: the database schema is a foundation that the API builds on, while the UI is an independent consumer. Separating the database package makes migrations independently runnable, seed data independently testable, and models shareable if a background worker or CLI tool is added later.

A shared TypeScript package (Option 3) was rejected because the frontend and backend use different languages. TypeScript types in the UI are manually maintained to mirror Pydantic schemas in the API. This is a small maintenance cost for MVP and avoids the complexity of a cross-language code generation pipeline.

## Consequences

### Positive
- Database migrations can be run independently of the API application
- Seed data script can be tested independently
- Clear dependency direction: ui -> (HTTP) -> api -> db
- Future background workers or CLI tools can import models from db without depending on api

### Negative
- Python import paths require configuration (packages/api must have packages/db on its Python path)
- Two separate pyproject.toml files for Python packages (api and db)
- TypeScript types in packages/ui must be manually kept in sync with Pydantic schemas in packages/api

### Neutral
- Turborepo handles the build orchestration for all three packages transparently
- pnpm workspace manages the Node.js dependency (packages/ui only); uv manages the two Python packages
