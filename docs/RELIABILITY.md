# Reliability

## Current State

This project has no runtime or deployed service yet. Reliability expectations, SLOs, and monitoring will be defined here as the first application is built and deployed.

## Expectations

TODO(owner: Wallace — needs clarification): Define user-facing uptime and latency expectations once the first service is running.

| Concern | Target | Notes |
| --- | --- | --- |
| Uptime | — | TODO |
| API response p95 | — | TODO |
| Background job latency | — | TODO |

## Background Jobs and Workers

TODO(owner: Wallace — needs clarification): List background jobs, cron tasks, and workers once they exist. Include expected frequency, timeout, and retry behavior.

## Graceful Degradation

TODO(owner: Wallace — needs clarification): Document how the system should behave when upstream dependencies (database, third-party APIs, queues) are unavailable.

## Monitoring and Alerting

TODO(owner: Wallace — needs clarification): Define which signals trigger alerts and who responds. Link to dashboards once they exist.

## Failure Review Checklist

Before shipping code that touches runtime, jobs, storage, or external providers:

- What is the user-visible blast radius if this fails?
- Can the action be safely retried (idempotency)?
- What logs, metrics, or traces confirm the diagnosis?
- What should alert, and who is on call?
- Is there a rollback path if the change needs to be reverted?
