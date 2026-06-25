# Quality Score

Update this document whenever the team materially improves or accepts quality tradeoffs.

| Area | Score | Notes | Next Action |
| --- | --- | --- | --- |
| Architecture | C | Harness scaffold is in place. No application code exists yet; boundaries are not yet tested by real code. | Add first app/package and document actual boundaries. |
| Testing | C | No tests exist. The project has no source code yet. | Define minimum test coverage expectations when first app is added. |
| Security | C | No auth, secrets, or external inputs exist yet. Security posture will be established with first deployable app. | Fill in `docs/SECURITY.md` once auth model and external integrations are chosen. |
| Reliability | C | No runtime exists yet. Reliability concerns will emerge with first deployment. | Define SLOs and alert owners when first service is deployed. |
| Docs | B | Core Harness docs exist but most are still pending project-specific content. Key architecture and product docs have TODOs. | Complete first-use customization TODOs — requires Wallace to clarify product shape. |

## Known Gaps

- `ARCHITECTURE.md`: Technology stack not yet decided (framework, database, auth, hosting).
- `docs/PRODUCT_SENSE.md`: Primary users, outcomes, and non-goals not yet defined.
- `docs/SECURITY.md`: Auth model, secrets inventory, and external integration risks not yet known.
- `docs/RELIABILITY.md`: No SLOs defined; no runtime to monitor yet.
- `docs/DESIGN.md` and `docs/FRONTEND.md`: No frontend work started.
- `docs/generated/db-schema.md`: No database schema yet.
