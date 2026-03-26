# ADR 0001: Canonicality and Templates

## Status
Accepted

## Context
<PROJECT> is a multi-repo system where features and domains span several codebases.

Repo-local `specs/` and `docs/` have been successful, but cross-repo topics (shared models, APIs, protocols, constraints) tend to drift because they are duplicated and manually synchronized.

We also need consistent document shapes (ADR/spec index/plan patterns) without copying templates into every folder and letting them diverge.

## Decision
- `kb.git` is the canonical home for cross-repo knowledge:
  - shared specs and plans
  - shared constraints
  - shared interfaces/contracts
  - decisions (ADRs)
- Repo-local `specs/` and `docs/` remain valid for repo-specific implementation details.
  - When overlap exists, local docs must link to canonical kb docs.
- Canonical templates live in `templates/`.
  - Folder READMEs should link to templates.
  - Do not maintain multiple independent copies of templates across folders.

## Consequences
- Positive:
  - Shared knowledge has one history and one canonical location.
  - Humans and agents can rely on consistent document patterns.
  - Reduced template drift.
- Negative / trade-offs:
  - Requires submodule update discipline (kb pointer bumps in each repo).
  - Requires occasional “shim” docs when migrating existing local content.
- Follow-ups:
  - Add ADR 0002 describing conflict handling and compatibility expectations.

## Alternatives Considered
- Keep all specs/docs local per repo — rejected due to ongoing drift.
- Monorepo — rejected due to reduced concurrency and repo coupling.
- Duplicate templates in every folder — rejected due to inevitable drift.

## References
- Templates: `../templates/README.md`
- ADR template: `../templates/adr_template.md`
