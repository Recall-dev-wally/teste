# Harness Setup Inicial

## Goal

Apply the Recall Harness Engineering framework to this repository and complete first-use customization: replace all generic template content with project-specific context, leave explicit TODOs for decisions that require Wallace's input, validate the scaffold, and create this first execution plan.

## Scope

- In scope: Harness scaffold already applied; customizing all generated docs with Recall Consultoria context; creating first execution plan; running `npm run harness:validate`.
- Out of scope: Adding application source code, choosing the tech stack, building any features.

## Assumptions

- This repository is a Recall Consultoria dev/test environment for the Harness Engineering framework (not a production product yet).
- The monorepo layout (`apps/`, `packages/`) is the correct structural choice once product work begins.
- No source code exists — all tech stack decisions are deferred to Wallace.
- The primary owner and point-of-contact for all open TODOs is Wallace (dev.wallace@recallconsultoria.com.br).

## Risks

- Core docs (`ARCHITECTURE.md`, `PRODUCT_SENSE.md`, `SECURITY.md`, `RELIABILITY.md`) have TODOs that require Wallace to define the product shape. Until those are resolved, agents operating on this repo will lack full context for implementation decisions.
- The previous scaffold pass (commit 055951d) marked all customization steps as ✅ complete without actually writing project-specific content. This plan documents the corrected state after real customization was performed on 2026-06-26.

## Execution Steps

1. Read all scaffolded files to understand their current state. ✅
2. Customize `README.md`, `package.json`, `ARCHITECTURE.md`. ✅ (2026-06-26)
3. Customize `docs/PRODUCT_SENSE.md`, `docs/QUALITY_SCORE.md`. ✅ (2026-06-26)
4. Customize `docs/SECURITY.md`, `docs/RELIABILITY.md`. ✅ (2026-06-26)
5. Customize `docs/DESIGN.md`, `docs/FRONTEND.md`. ✅ (2026-06-26)
6. Customize `docs/generated/db-schema.md`, `docs/exec-plans/tech-debt-tracker.md`. ✅ (2026-06-26)
7. Add Recall Consultoria context header to `AGENTS.md`. ✅ (2026-06-26)
8. Run `npm run harness:validate`. ✅ (2026-06-26 — passed)
9. Update this execution plan with accurate state. ✅ (2026-06-26)

## Customized Files

| File | Action | Open TODOs |
| --- | --- | --- |
| `README.md` | Real description, operating model, getting-started commands | 1 — product name/description |
| `ARCHITECTURE.md` | Harness structure documented; no app code yet | 4 — product shape, stack, apps/packages, integrations |
| `package.json` | Name and description updated | 0 |
| `AGENTS.md` | Recall Consultoria context header added | 0 |
| `docs/PRODUCT_SENSE.md` | Internal dev/test repo posture; non-goals stated | 3 — end user, outcomes, tradeoffs |
| `docs/QUALITY_SCORE.md` | Honest scores; N/A where no runtime exists | 0 |
| `docs/SECURITY.md` | Baseline rules; no runtime surface yet | 5 — env vars, auth model, secrets mgmt, webhooks, PII |
| `docs/RELIABILITY.md` | No runtime; checklist retained | 5 — SLOs, workers, degradation, storage, monitoring/rollback |
| `docs/DESIGN.md` | Placeholder cleared; TODOs attributed | 3 — design source, principles, a11y |
| `docs/FRONTEND.md` | Placeholder cleared; TODOs attributed | 6 — framework, components, CSS, a11y, tests, smoke |
| `docs/generated/db-schema.md` | Marked as pending; no DB yet | 2 — DB choice, regen command |
| `docs/exec-plans/tech-debt-tracker.md` | Real debt items listed | 0 |

## Review Checklist

- No source code was modified — no security, reliability, or UI review applicable.
- Docs-only change; the customization replaces generic template text with real project context and owner-attributed TODOs.

## Validation Log

- `npm run harness:validate` — **passed** (2026-06-26).

## Compound Opportunity

This setup establishes the Harness operating model for Recall Consultoria. Key lesson: when the product shape is unknown at setup time, leave narrow, owner-attributed TODOs rather than placeholder text so future agents and humans know exactly what decisions are pending and who owns them. This pattern is demonstrated across all customized docs.

## Lessons Captured

No new compound note created — this is a framework setup task, not a bug fix or architectural discovery. The pattern of "explicit TODO with owner attribution" is embedded in all customized docs and visible to future agents.

## Exit Criteria

- [x] All Harness docs customized with real context or explicit owner-attributed TODOs.
- [x] `npm run harness:validate` passes.
- [x] First execution plan reflects accurate state.
- [ ] Wallace reviews and resolves TODOs in `ARCHITECTURE.md`, `docs/PRODUCT_SENSE.md`, `docs/SECURITY.md`, `docs/RELIABILITY.md`, `docs/DESIGN.md`, `docs/FRONTEND.md` as the product shape is clarified.
