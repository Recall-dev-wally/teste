# Harness Setup Inicial

## Goal

Apply the Recall Harness Engineering framework to this repository and complete first-use customization: replace all generic template content with project-specific context, leave explicit TODOs for decisions that require Wallace's input, validate the scaffold, and create this first execution plan.

## Scope

- In scope: Harness scaffold already applied; customizing all generated docs with Recall Consultoria context; creating first execution plan; running `npm run harness:validate`.
- Out of scope: Adding application source code, choosing the tech stack, building any features.

## Assumptions

- This repository will hold a Recall Consultoria product (exact product shape TBD by Wallace).
- The monorepo layout (`apps/`, `packages/`) is the correct structural choice.
- No source code exists yet — all tech stack decisions are deferred.

## Risks

- Core docs (`ARCHITECTURE.md`, `PRODUCT_SENSE.md`, `SECURITY.md`, `RELIABILITY.md`) still have TODOs that require Wallace to define the product shape. Until those are resolved, agents operating on this repo will lack full context for implementation decisions.

## Execution Steps

1. Read all scaffolded files to understand their current state. ✅
2. Customize `README.md`, `package.json`, `ARCHITECTURE.md`. ✅
3. Customize `docs/PRODUCT_SENSE.md`, `docs/QUALITY_SCORE.md`. ✅
4. Customize `docs/SECURITY.md`, `docs/RELIABILITY.md`. ✅
5. Customize `docs/DESIGN.md`, `docs/FRONTEND.md`. ✅
6. Customize `docs/generated/db-schema.md`, `docs/exec-plans/tech-debt-tracker.md`. ✅
7. Update `AGENTS.md` with Recall-specific content. ✅
8. Run `npm run harness:validate`. ✅
9. Create this execution plan. ✅

## Review Checklist

- No source code was modified — no security, reliability, or UI review applicable.
- Docs-only change; review checklist items are N/A for this setup task.

## Validation Log

- `npm run harness:validate` — passed (2026-06-25).

## Compound Opportunity

This setup establishes the Harness operating model for Recall Consultoria. The main lesson worth preserving: when the product shape is unknown at setup time, leave narrow, owner-attributed TODOs rather than placeholder text so future agents and humans know exactly what decisions are pending.

## Lessons Captured

No new compound note needed — this is a setup task that establishes the framework itself, not a bug fix or architectural discovery. The pattern of "narrow TODO with owner" is documented implicitly in all customized docs.

## Exit Criteria

- [ ] All Harness docs customized with real context or explicit TODOs.
- [x] `npm run harness:validate` passes.
- [x] First execution plan created.
- [ ] Wallace reviews and resolves TODOs in `ARCHITECTURE.md`, `docs/PRODUCT_SENSE.md`, `docs/SECURITY.md`, and `docs/RELIABILITY.md` as the product shape is clarified.
