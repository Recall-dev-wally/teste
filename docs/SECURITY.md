# Security

## Current Posture

This repository contains no application code, secrets, authentication logic, or external integrations. There is no security surface area yet. The constraints below define what will apply once code is added.

## Baseline Rules

- Never commit secrets, tokens, or credentials to the repository. Use environment variables sourced from a secret manager.
- Validate all external input at system boundaries (HTTP requests, webhook payloads, file uploads, CLI arguments).
- Prefer allowlists over free-form access when integrating with third-party providers.
- Document all sensitive data flows and storage locations in this file when they are introduced.
- All HTTP endpoints that accept data from external callers must authenticate the caller before processing.

## Environment Variables

TODO(owner:wallace — clarify: what environment variables will this system require? List them here with their purpose and which environments use them. Example: DATABASE_URL, JWT_SECRET, WEBHOOK_SECRET, SMTP_API_KEY.)

## Auth Model

TODO(owner:wallace — clarify: how will users authenticate? Options include JWT, session cookies, OAuth, API keys, or a mix. Define the model here before writing any auth code.)

## Secrets Management

TODO(owner:wallace — clarify: where will production secrets live? Options include .env files (dev only), environment variables in CI/CD, a cloud secret manager (AWS Secrets Manager, GCP Secret Manager, Doppler, etc.). Commit only variable names and documentation here, never values.)

## External Inputs and Webhooks

TODO(owner:wallace — clarify: will this system receive webhook callbacks from external providers? If so, list the provider, the endpoint, and the verification mechanism (HMAC signature, shared secret, IP allowlist) that must be implemented.)

## Sensitive Data

TODO(owner:wallace — clarify: will this system store PII, payment data, or other sensitive data? If yes, document what it is, where it lives, how it is encrypted at rest and in transit, and who can access it.)

## Review Checklist

- [ ] Are auth and permissions enforced at the right layer boundary?
- [ ] Are secrets and tokens sourced from environment or secret managers, never from code?
- [ ] Are webhook and callback endpoints verifying payload authenticity before processing?
- [ ] Are redirects and user-controlled URLs validated or constrained?
- [ ] Are file uploads validated for type, size, and destination path?
- [ ] Are dependency versions pinned and checked for known CVEs?
- [ ] Are SQL queries parameterized (no string interpolation into queries)?
- [ ] Are error messages free of internal implementation details?
