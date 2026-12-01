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
3. GitHub Issues via `gh` (`hioTEC/hiotec.com`) — work state, backlog, and
   follow-ups. Current entry point: #1 (pre-activation backlog).
4. Source files under `src/` and public assets.
5. `dist/` only when validating built output; do not edit generated output by hand.

## Verification

- `npm run build`
- Visual review in browser for landing-page changes.

Long-running or multi-session work keeps its state in this repo's GitHub Issues:
in-session state uses the harness task list, durable state is an issue here. Do
not create `.agents/memory/`, `.agents/runs/`, `.agents/sessions/`, or a backlog
markdown file — an undecided item or a next step is an issue until it is done.
There is no global runtime to register into.
