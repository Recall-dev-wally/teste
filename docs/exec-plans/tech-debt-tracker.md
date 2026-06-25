# Tech Debt Tracker

Record debt with enough detail that another engineer or agent can act on it later.

| Item | Impact | Owner | Next Step |
| --- | --- | --- | --- |
| ARCHITECTURE.md: technology stack not chosen | High | Wallace | Decide on framework, database, auth, and hosting — then update `ARCHITECTURE.md` and `docs/SECURITY.md`. |
| docs/PRODUCT_SENSE.md: primary users and outcomes not defined | High | Wallace | Clarify product shape so product docs can be completed. |
| docs/SECURITY.md: auth model and secrets inventory missing | High | Wallace | Define auth strategy when first user-facing feature is planned. |
| docs/RELIABILITY.md: no SLOs or monitoring | Medium | Wallace | Define uptime targets and alert owners when first service is deployed. |
| docs/generated/db-schema.md: no schema or generator | Medium | Wallace | Add database and schema generation script when data model is decided. |
| package.json: no build, test, or lint scripts | Medium | Wallace | Add `build`, `test`, and `lint` scripts when first app/package is scaffolded. |
