# <PROJECT> Knowledge Base (kb)

This repository is the canonical, shared knowledge base for the <PROJECT> multi-repo system.

It is designed to reduce cross-repo drift for specs and contracts by keeping shared knowledge in one Git history, and embedding it into each code repo as a top-level `kb/` directory via `git submodule`.

## Directory Layout

- `constraints/` — invariants and global rules (IDs, time semantics, privacy/ownership, compatibility policy)
- `interfaces/` — living contracts (API schemas, endpoints, payloads, protocol/wire formats)
- `specs/` — canonical cross-repo specs and their active plans
- `docs/` — curated, human-facing docs for completed or stabilized topics
- `decisions/` — ADRs (append-only; supersede with new ADRs)
- `templates/` — canonical templates (ADR/spec index/plan patterns)

## Workflow

- Process contract: `docs/llm_workflow_reference.md`
  - When this repo is embedded into code repos as `kb/`, the path becomes `kb/docs/llm_workflow_reference.md`.
- Keep agent context minimal by linking to workflow/docs/templates rather than duplicating them.

## Canonicality Rules

- If something affects more than one repo, its canonical home is in this `kb`.
- Repo-local `specs/` and `docs/` remain valid for implementation details, but they should link to canonical `kb/` documents when overlap exists.
- Avoid silent forks: if behavior must diverge, record it explicitly in the spec or an ADR.

## Organizing Growth (Suggestions)

### When a spec “balloons”
If a single `*_spec.md` becomes too big to comfortably scan, convert it into a folder with an index:

- `specs/<topic>/index.md` (overview + links)
- `specs/<topic>/<subtopic>.md`

Keep one obvious entry point (`index.md`).

### When plans get unwieldy
If a single `*_plan.md` becomes hard for humans to follow, split into:

- a thin master plan as the entry point (overview + status + links)
- scoped sub-plans under a folder

Example:
- `specs/<topic>_plan.md`
- `specs/<topic>/plan-interfaces.md`
- `specs/<topic>/plan-migrations.md`

## ADRs

- ADRs live in `decisions/`.
- Never edit old ADRs; supersede with a new ADR.
- Use ADRs when:
  - resolving meaningful merge conflicts in `kb`
  - changing a contract/constraint with cross-repo impact
  - choosing between viable architectural options

Template: `templates/adr_template.md`.

## Using This Repo From Code Repos (git submodule)

Add once (inside a code repo):

- `git submodule add -b main <kb-remote> kb`
- `git commit -m "Add kb submodule"`

After clone (or when initializing):

- `git submodule update --init --recursive`

Update kb to latest on the tracked branch:

- `git submodule update --remote --merge kb`
- `git commit -m "Update kb submodule"`

Publish kb changes (when you edit inside `kb/`):

- `cd kb && git checkout main && git pull && <edit> && git commit && git push`
- `cd .. && git add kb && git commit -m "Bump kb submodule"`

Recommended Git conflict context:

- `git config --global merge.conflictStyle diff3`

## Templates

Canonical templates live in `templates/`. Prefer linking to these rather than duplicating template text across folders.


## KB Maintenance

Evergreen maintenance plan: `specs/kb-system_plan.md`.


## Agents


## Planning Prompt Template

Use this when you want an agent to do the prep work (find the right kb + repo-local docs) and then produce a spec + plan.

```text
You are working in a multi-repo <PROJECT> system with a shared knowledge base at `kb/`.

Task: plan feature **[FEATURE]** with goals **[GOALS]** and constraints **[CONSTRAINTS]**.

Process contract:
- Follow `kb/docs/llm_workflow_reference.md`.
- Treat `kb/README.md` as canonical navigation + rules.

Step 1 (prep, minimal context set):
- Propose a “Context Pack” list of files needed for this feature (aim 6–12 files max), by:
  - starting from `kb/README.md` pointers
  - searching `kb/` for: `[FEATURE]`, related domain terms, and the repos involved
  - including relevant `kb/constraints/*`, `kb/interfaces/*`, and `kb/decisions/*`
  - also scanning repo-local docs outside `kb/` (repo root `README.md`, repo-local `specs/` + `docs/`, module READMEs)
- Output the context pack as a short list of paths + 1-line rationale per file.

Step 2 (authoring):
- Split work into **cross-repo** vs **repo-local**:
  - Cross-repo truth (contracts/invariants/shared behavior) is canonical in `kb/`.
  - Repo-specific implementation detail stays in the repo’s local `specs/`/`docs/`.
- Create/update canonical docs under `kb/` for cross-repo aspects:
  - `kb/specs/[feature]_spec.md`
  - `kb/specs/[feature]_plan.md`
- Create/update repo-local docs for repo-specific aspects (and link to canonical kb docs where relevant).
- Keep the plan usable for humans:
  - include Done Criteria
  - keep progress markers up to date
- Anti-drift rule:
  - if a repo-local doc duplicates **cross-repo** truth, make `kb/` canonical and convert the local file into a shim linking to the canonical kb doc.
- If you discover an implicit cross-repo decision, propose an ADR in `kb/decisions/` (don’t write it unless needed).

Non-goals:
- Don’t write implementation code yet.
- Don’t include unrelated kb docs “just in case”.

Inputs:
- Repos touched: **[REPOS]**
- Starting hints/keywords: **[KEYWORDS]**
```

Request patterns: `docs/agent-request-patterns.md`.

## Implementation Handoff Prompt Template

Use this when handing a feature off to an implementation agent.

### Variant A: Single-repo implementation

```text
Implement feature **[FEATURE]** in repo **[REPO]**.

Source of truth (read these first, then follow them):
- `kb/specs/[feature]_spec.md`
- `kb/specs/[feature]_plan.md`
- Relevant kb constraints/interfaces/ADRs (only what applies):
  - `kb/constraints/[...].md`
  - `kb/interfaces/[...].md`
  - `kb/decisions/[...].md`
- Repo-local supplements (repo-specific only; do not duplicate cross-repo truth):
  - `[repo]/specs/[...].md`
  - `[repo]/docs/[...].md`

Process:
- Follow `kb/docs/llm_workflow_reference.md`.
- Treat `kb/README.md` as canonical rules/navigation.
- Keep `_plan.md` as current truth; update progress markers as you go.
- Anti-drift: if you discover duplicated cross-repo docs, make `kb/` canonical and convert locals to shims (or flag it).
- If you hit a real cross-repo decision/trade-off, propose an ADR in `kb/decisions/` (write it only if needed).

Architecture bias:
Treat the existing system as the primary source of truth and building material. Default to reusing or extending established concepts, data structures, and workflows where they already model the problem space well. Introduce new components only when existing ones cannot be reasonably adapted without increasing complexity, coupling, or semantic distortion. When new functionality is proposed, explicitly justify why reuse or refactor is insufficient, and prefer changes that preserve conceptual coherence over short-term convenience.

Deliverables:
- Code implemented + minimal refactors
- Tests added/updated per plan (or explicitly N/A with rationale)
- `kb/specs/[feature]_plan.md` updated with progress markers and any step changes
- Notes on rollout/compatibility (if applicable)

Non-goals:
- No unrelated refactors
- No speculative components
```

### Variant B: Cross-repo implementation (with kb submodule)

```text
Implement feature **[FEATURE]** across repos: **[REPOS]**.

Source of truth (read these first, then follow them):
- `kb/specs/[feature]_spec.md`
- `kb/specs/[feature]_plan.md`
- Relevant kb constraints/interfaces/ADRs:
  - `kb/constraints/[...].md`
  - `kb/interfaces/[...].md`
  - `kb/decisions/[...].md`
- Repo-local supplements (repo-specific only):
  - `[repo]/specs/[...].md`
  - `[repo]/docs/[...].md`

Process:
- Follow `kb/docs/llm_workflow_reference.md`.
- Treat `kb/README.md` as canonical rules/navigation.
- Keep `_plan.md` as current truth; update progress markers as you go.
- Anti-drift: if you discover duplicated cross-repo docs, make `kb/` canonical and convert locals to shims (or flag it).
- If you hit a real cross-repo decision/trade-off, propose an ADR in `kb/decisions/` (write it only if needed).

kb submodule workflow:
- If you change shared knowledge under `kb/`:
  - commit/push inside the kb repo (the `kb/` submodule)
  - then bump the kb pointer in each affected code repo in a separate commit

Architecture bias:
Treat the existing system as the primary source of truth and building material. Default to reusing or extending established concepts, data structures, and workflows where they already model the problem space well. Introduce new components only when existing ones cannot be reasonably adapted without increasing complexity, coupling, or semantic distortion. When new functionality is proposed, explicitly justify why reuse or refactor is insufficient, and prefer changes that preserve conceptual coherence over short-term convenience.

Deliverables:
- Code implemented across repos + minimal refactors
- Tests added/updated per plan (or explicitly N/A with rationale)
- `kb/specs/[feature]_plan.md` updated with progress markers and any step changes
- If kb changed: kb commit pushed + each repo’s kb pointer bumped
- Notes on rollout/compatibility/migrations (if applicable)

Non-goals:
- No unrelated refactors
- No speculative components
```
