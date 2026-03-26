# Plan: <Feature/Topic Name>

## Overview
Purpose, scope, and current status.

## Architecture & Design
- Core components: <short list>
- Data flow: <1–3 bullets>
- Cross-repo touch points: <repos + why>

## Invariants & Non-Goals
- Invariants: <must always hold>
- Non-goals: <explicitly out of scope>

## Sub-Plans (Entry Points)
Keep this file as the single “current truth” entry point. Put details in sub-plans.

- `./plan-interfaces.md` — contract changes, compat strategy, rollouts
- `./plan-migrations.md` — DB/schema changes, backfills, sequencing
- `./plan-ui.md` — UI/UX changes (if applicable)
- `./plan-sync.md` — sync/protocol/CRDT changes (if applicable)

## Milestones
1. <milestone> — pending
2. <milestone> — pending
3. <milestone> — pending

## Test Plan
- Functional: <main flows>
- Compatibility: <old/new clients, schema versions>
- Edge cases: <boundaries>

## Done Criteria
- [ ] Acceptance criteria met
- [ ] Plan progress markers updated (milestones marked done/pending)
- [ ] Tests updated/added (or explicitly N/A)
- [ ] Docs updated (including any canonical kb docs)
- [ ] Canonical kb updated for cross-repo changes; repo-local duplicates converted to shims (or explicitly N/A)
- [ ] If shared contracts/conventions changed: ADR recorded and pointers/templates updated (see `../specs/kb-system_plan.md`)

