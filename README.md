# Recall Dev

Development project for **Recall Consultoria**, operated under the [Recall Harness Engineering](./AGENTS.md) framework.

## Operating Model

- `AGENTS.md` is the top-level table of contents for humans and coding agents — read it before any substantial change.
- `ARCHITECTURE.md` captures the intended system boundaries and package layout.
- `docs/` is the versioned system of record for product sense, quality, security, reliability, and active execution plans.
- `scripts/harness-validate.mjs` checks that the repo still matches this operating model.

## Getting Started

```bash
npm run harness:validate        # check repo health
node scripts/new-plan.mjs "Title"  # open a new execution plan
npm run compound:check          # verify compound engineering hygiene
```

## Project Status

This repo is in early setup. Source code under `apps/` and `packages/` has not been added yet.

TODO(owner: Wallace — needs clarification): What product or service is being built? Describe the app shape so `ARCHITECTURE.md` and `docs/PRODUCT_SENSE.md` can be filled in.
