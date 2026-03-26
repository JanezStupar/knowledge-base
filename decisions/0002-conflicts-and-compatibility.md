# ADR 0002: Conflicts as Decision Points; Compatibility Expectations

## Status
Accepted

## Context
With `kb/` embedded via submodule into multiple repos, concurrent work will occasionally produce conflicting edits to canonical docs.

We want conflict resolution to be deliberate and to produce durable “why” memory. We also want interface/contract changes to be made with explicit compatibility expectations so multi-repo rollouts remain manageable.

## Decision
- Treat meaningful conflicts in `kb/` as a decision point:
  - resolve the conflict
  - add (or update via a new) ADR capturing the rationale if the merge involved a real choice or trade-off
- Prefer Git merge conflicts that include ancestor context:
  - recommended: `git config --global merge.conflictStyle diff3`
- For cross-repo interfaces/contracts, changes must document compatibility expectations:
  - what versions/clients are supported
  - rollout sequencing (who updates first)
  - any required migrations/backfills

## Consequences
- Positive:
  - Conflicts become structured architectural memory, not tribal knowledge.
  - Rollouts across repos become more predictable.
- Negative / trade-offs:
  - Slight overhead when resolving conflicts.
  - Requires discipline to write concise ADRs.
- Follow-ups:
  - When you hit the first real contract migration, add a dedicated ADR for that policy.

## Alternatives Considered
- Resolve conflicts without documentation — rejected; leads to repeat debates and hidden rationale.
- Rely on chat logs — rejected; non-deterministic and not versioned with the system.

## References
- ADR template: `../templates/adr_template.md`
