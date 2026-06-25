# Architecture

## System Shape

TODO(owner: Wallace — needs clarification): Describe the product in one paragraph. What does this service do and who runs it? (e.g., "A multi-tenant SaaS platform that…" or "A CLI tool that…"). Update this when `apps/` gains its first runnable app.

**Current state**: Monorepo scaffold only. No application code has been added yet. The Harness operating framework is in place — documentation, validation scripts, and CI guardrails are live.

## Package Layout

- `apps/` — deployable applications (web, API, worker, CLI). Currently empty.
- `packages/` — shared libraries with clear ownership. Currently empty.
- `docs/` — durable context: product sense, architecture decisions, execution plans, quality score, security, reliability, design, and generated artifacts.
- `scripts/` — repo automation: `harness-validate.mjs`, `new-plan.mjs`, `compound-check.mjs`.

## Recommended Layers

Use explicit layers so agent-generated work has fewer chances to tangle concerns:

1. `types` — shared contracts, DTOs, and schemas.
2. `config` — environment loading and feature flags.
3. `repo` — storage and external IO adapters.
4. `service` — business logic and orchestration.
5. `runtime` — application entrypoints, jobs, CLI, routes, and handlers.
6. `ui` — presentation code and composition.

Domain logic must not depend on UI concerns. External APIs must be wrapped behind adapters or repositories. Configuration is loaded in one place and passed inward.

## Technology Choices

TODO(owner: Wallace — needs clarification): Fill in when decided.

| Concern | Choice | Notes |
| --- | --- | --- |
| Frontend framework | — | TODO |
| Backend runtime | — | TODO |
| Database | — | TODO |
| Auth provider | — | TODO |
| Hosting / deployment | — | TODO |
| CI/CD | GitHub Actions | `.github/workflows/harness.yml` is live |

## Non-Negotiable Invariants

- Domain logic does not depend on UI concerns.
- External APIs are wrapped behind adapters or repositories.
- Configuration is loaded in one place and passed inward.
- Generated files live under `docs/generated/` or another clearly named directory.
