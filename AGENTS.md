# hiotec.com Agent Context

> **Global defaults and operator voice → `~/.agents/AGENTS.md`** (the godfile).
> This file is hiotec.com-specific delta only: authority map, verification
> commands, project hard constraints.

## Project Context

HioTEC brand landing page and DSE tool portal. This is an Astro static site.

## Authority Order

1. `DESIGN.md` — visual direction, tokens, layout, and interaction decisions.
2. `.claude/rules/design.md` — narrower design rules (icon and typography
   constraints) that refine `DESIGN.md`.
3. `.agents/memory/landing-backlog.md` — repo-local backlog notes.
4. Source files under `src/` and public assets.
5. `dist/` only when validating built output; do not edit generated output by hand.

## Verification

- `npm run build`
- Visual review in browser for landing-page changes.

Long-running or multi-session work keeps its state in this repo: in-session
state uses the harness task list, durable state goes to `.agents/memory/` here
or to the repo's own tracker surface. There is no global runtime to register
into.
