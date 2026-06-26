# Quality Score

Update this document whenever the team materially improves or accepts quality tradeoffs.

| Area | Score | Notes | Next Action |
| --- | --- | --- | --- |
| Architecture | C | Harness structure is in place. No real app boundaries defined yet. | Define apps/packages once the product shape is agreed with Wallace. |
| Testing | N/A | No source code exists. No test infrastructure yet. | Define minimum coverage expectations before first feature is merged. |
| Security | N/A | No runtime, no auth, no secrets. Security posture begins when code is added. | Set up secrets management and auth model before first deploy. |
| Reliability | N/A | No runtime, no workers, no storage. SLOs are undefined. | Define uptime expectations and failure posture before production. |
| Docs | B | Harness docs exist and are customized with real context. Core TODOs are explicit and owner-attributed. | Resolve TODOs in ARCHITECTURE.md, PRODUCT_SENSE.md, SECURITY.md, RELIABILITY.md as product shape is defined. |

## Quality Posture Narrative

This is a pre-code harness setup. The Harness operating model is in place: docs, scripts, validation, execution plans, and compound engineering infrastructure are all working. The gaps are by design — they reflect decisions that haven't been made yet, not work that was skipped.

The next quality milestone is: **first real feature merged with tests, a passing security checklist, and a defined reliability posture.**

## Known Gaps

1. No test runner or CI configuration yet (TODO: add once stack is chosen).
2. No linter/formatter configuration (TODO: add with first package).
3. No database schema (no database yet).
4. No deployment pipeline (no application yet).
5. Harness docs ARCHITECTURE.md, PRODUCT_SENSE.md, SECURITY.md, RELIABILITY.md have open TODOs awaiting product definition from Wallace.
