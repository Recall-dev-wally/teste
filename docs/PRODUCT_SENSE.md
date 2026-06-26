# Product Sense

## Primary User

**Current state:** Wallace (dev.wallace@recallconsultoria.com.br) is the sole user of this repository. It is an internal Recall Consultoria development environment used to validate the Harness Engineering framework.

TODO(owner:wallace — clarify: who is the end user of the product that will be built in this repo? Define persona, role, and key pain point before the first feature is scoped.)

## Outcomes That Matter Most

**Current state:** The only outcome that matters right now is a working Harness scaffold — docs customized, validation passing, and an active execution plan in place.

TODO(owner:wallace — clarify: once the product is defined, list the 2–3 outcomes that matter most to the end user. Focus on what changes in the user's world, not what the system does.)

## Acceptable Tradeoffs

- Speed of iteration over completeness: leave explicit TODOs rather than guessing at product decisions.
- Docs-first development: the operating model and context are more valuable than feature code right now.

TODO(owner:wallace — clarify: what product tradeoffs are acceptable? Speed vs. correctness? Coverage vs. simplicity? Record the team's stance before implementation begins.)

## What We Should Never Optimize at the User's Expense

- Never delete or overwrite durable context (execution plans, compound notes, architecture decisions) to make the repo look "cleaner".
- Never skip the pre-mutation gate to move faster — that discipline is why the Harness exists.

TODO(owner:wallace — clarify: what product behaviors or guarantees are non-negotiable for the end user once the product is defined?)

## Non-Goals

- This repo is not a production application yet. Do not add feature code before the product shape is agreed.
- Do not treat the Harness scaffold as the product — it is the operating environment for the product.
