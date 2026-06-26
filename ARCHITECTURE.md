# Architecture

## System Shape

This is a Recall Consultoria monorepo scaffold. No production application code exists yet. The Harness Engineering framework has been applied to establish operating conventions, documentation structure, and validation scripts before product work begins.

TODO(owner:wallace — clarify: what product or system will be built here? Once defined, replace this paragraph with a one-paragraph description of the product's runtime shape — what processes run, where they deploy, and what data they own.)

## Package Boundaries

```
apps/       # deployable applications — web app, API server, workers, CLIs
packages/   # shared code with explicit ownership — UI library, DB client, shared types
docs/       # durable context and generated artifacts
scripts/    # repo automation and guardrails
```

No apps or packages have been created yet.

TODO(owner:wallace — clarify: which apps and packages will exist? Name them and assign ownership before the first feature is built.)

## Intended Layers

When source code is added, prefer this explicit layering to avoid cross-concern tangles:

1. `types`: shared contracts, DTOs, and schemas.
2. `config`: environment loading and feature flags.
3. `repo`: storage and external IO adapters.
4. `service`: business logic and orchestration.
5. `runtime`: application entrypoints, jobs, CLI, routes, and handlers.
6. `ui`: presentation code and composition.

No module should reach across layers without a documented reason in this file.

## Framework and Stack

TODO(owner:wallace — clarify: tech stack choices — language (TypeScript/Node, Python, etc.), web framework, database, ORM, frontend framework, deployment target. Record the decision here once made.)

## Non-Negotiable Invariants

- Domain logic does not depend on UI concerns.
- External APIs are wrapped behind adapters or repositories.
- Configuration is loaded in one place and passed inward.
- Generated files live under `docs/generated/` or another clearly named directory.
- Secrets never appear in source code or committed files.

## Integration Points

TODO(owner:wallace — clarify: what external services, APIs, or providers will this system integrate with? List them here when known.)
