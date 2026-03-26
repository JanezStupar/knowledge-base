# Working With Agents (Request Patterns)

This kb is used with coding agents across multiple repos. To avoid missing “meta” updates (plans, policies, templates), use explicit request patterns.

## When you ask for a change
Always name the files that must be updated.

Example:

- "Do X in the code, and update `specs/<feature>_plan.md` to reflect it. If this changes conventions, update `README.md` or add an ADR under `decisions/`."

## When you change conventions
Use the checklist in `specs/kb-system_plan.md`.

## Repo-local docs

When planning or implementing, it is valid (and often necessary) to consult repo-local docs outside `kb/` (e.g. a repo’s `README.md`, `specs/`, `docs/`, or module READMEs).

Anti-drift rule: do not duplicate shared specs across repos. If a repo-local doc overlaps with cross-repo behavior, propose making `kb/` canonical and converting the local file into a shim that links to it.

