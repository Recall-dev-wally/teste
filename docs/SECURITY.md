# Security

## Baseline Rules

- Keep secrets out of the repo. Never commit `.env` files, API keys, or credentials.
- All required environment variables must be documented in this file or in a `.env.example` at the repo root.
- Validate all external input at system boundaries (API routes, webhooks, file uploads).
- Prefer allowlists over free-form access when integrating third parties.
- Record sensitive data flows and storage locations in this file as they are added.

## Current State

This project has no application code or runtime yet. Security concerns will be catalogued here as the product is built.

## Environment Variables

TODO(owner: Wallace — needs clarification): List all required environment variables and their purpose once the first app is added. Use this format:

| Variable | Required | Purpose |
| --- | --- | --- |
| — | — | TODO |

## Auth Model

TODO(owner: Wallace — needs clarification): What authentication and authorization model will be used? (e.g., JWT, OAuth2 via Auth0, session-based, API keys, multi-tenant RBAC)

## Sensitive Data Flows

TODO(owner: Wallace — needs clarification): Document any PII, payment, or access-credential data flows once the product shape is known.

## External Integrations

TODO(owner: Wallace — needs clarification): List third-party providers and webhook sources once integrations are defined.

## Review Checklist

- Are auth and permissions enforced at the right boundary?
- Are secrets and tokens sourced from environment variables or a secret manager, never hardcoded?
- Are webhook and callback endpoints verifying authenticity (e.g., HMAC signature)?
- Are redirects and user-controlled URLs constrained to a known allowlist?
- Are file uploads validated for type, size, and origin before storage?
- Are agent-accessible endpoints rate-limited and scoped to minimum required permissions?
