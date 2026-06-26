# Recall — Harness Engineering Dev Environment

This repository is a test/development environment used by Recall Consultoria (Wallace) to validate and iterate on the Recall Harness Engineering framework.

## What This Repo Is

A scaffold demonstrating the Harness operating model applied to a clean monorepo. It contains no production application code — its purpose is to establish the framework conventions, scripts, and documentation structure that future product work will build on.

## Operating Model

- `AGENTS.md` / `CLAUDE.md`: table of contents for humans and coding agents.
- `ARCHITECTURE.md`: intended system boundaries and package layout.
- `docs/`: versioned system of record for product, quality, security, reliability, and active execution plans.
- `scripts/harness-validate.mjs`: checks that the repo matches the Harness operating model.
- `scripts/new-plan.mjs`: creates a new execution plan under `docs/exec-plans/active/`.

## Getting Started

```bash
# Validate the Harness scaffold
npm run harness:validate

# Create a new execution plan
node scripts/new-plan.mjs "Plan Title"

# Run compound engineering check
npm run harness:compound-check
```

## Repository Layout

```
apps/       # deployable applications (none yet)
packages/   # shared libraries (none yet)
docs/       # durable context: plans, quality, security, reliability, design
scripts/    # harness automation and guardrails
```

## TODO

TODO(owner:wallace — clarify: the actual product to be built in this repo. Once defined, update `ARCHITECTURE.md`, `docs/PRODUCT_SENSE.md`, and replace this TODO with a real product description.)
