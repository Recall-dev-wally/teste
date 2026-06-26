# Reliability

## Current Posture

This repository has no runtime yet. No application processes, workers, scheduled jobs, or storage exist. The reliability posture will be defined as each component is added.

## Uptime Expectations

TODO(owner:wallace — clarify: once deployed, what uptime is expected? For a client-facing product, define an SLO (e.g., 99.5% monthly uptime). For an internal tool, define acceptable downtime windows.)

## Background Jobs and Workers

TODO(owner:wallace — clarify: will this system have background jobs, scheduled tasks, or queue workers? List each process, its owner, and its acceptable failure mode. Example: "email delivery worker — fail silently and retry up to 3×; alert if queue depth exceeds 1000 for >5 minutes".)

## Graceful Degradation

TODO(owner:wallace — clarify: when an upstream dependency fails (database, third-party API, cache), what should the user experience? Define degraded-mode behavior for each critical dependency.)

## Storage and Data Durability

TODO(owner:wallace — clarify: what storage will this system use? Database, object storage, cache? Define backup expectations, retention policies, and data loss tolerance before the first deploy.)

## Monitoring and Alerting

TODO(owner:wallace — clarify: what observability tooling will be used? Options include structured logs, error tracking (Sentry, Bugsnag), uptime monitoring, application performance monitoring. Define who owns alerts and what escalation paths look like.)

## Rollback Path

TODO(owner:wallace — clarify: how will bad deploys be rolled back? Define the rollback mechanism (revert deploy, feature flag, DB migration reversal) and who has authority to trigger it.)

## Failure Review Checklist

When reviewing a production incident or a change that touches runtime behavior, ask:

- What is the user-visible blast radius if this fails?
- Can the failing action be retried safely (idempotent)?
- What logs, metrics, or traces confirm the diagnosis?
- What should have alerted, and who should have responded?
- Did this failure mode appear in the pre-deploy checklist?
