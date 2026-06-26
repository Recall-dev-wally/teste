# Tech Debt Tracker

Record debt with enough detail that another engineer or agent can act on it later. Include the impact, who owns the decision, and what the concrete next step is.

| Item | Impact | Owner | Next Step |
| --- | --- | --- | --- |
| `package.json` name and description are still the auto-generated scaffold values | Low | Wallace | Update name and description once the product is named. |
| `ARCHITECTURE.md` has open TODOs for product shape, stack, apps, and integrations | High | Wallace | Fill in once the product and tech stack are decided. |
| `docs/PRODUCT_SENSE.md` has open TODOs for end-user persona and outcomes | High | Wallace | Fill in before the first feature is scoped. |
| `docs/SECURITY.md` has open TODOs for auth model, secrets management, and sensitive data | High | Wallace | Fill in before any runtime code is written. |
| `docs/RELIABILITY.md` has open TODOs for SLOs, workers, and monitoring | Medium | Wallace | Fill in before the first deploy. |
| `docs/DESIGN.md` and `docs/FRONTEND.md` have open TODOs for UI framework and design system | Medium | Wallace | Fill in when a frontend is started. |
| No CI/CD pipeline configured | Medium | Wallace | Add `.github/workflows/` with lint, test, and harness validation once the stack is chosen. |
| No test infrastructure | Medium | Wallace | Define test runner and minimum coverage before first feature lands. |
