# 🧠 LLM Workflow Reference

A compact, end-to-end framework for managing projects with coding agents.  
Optimized for minimal context, clarity, and live plan evolution.

---

## ⚙️ 1. Plan Generation (from Spec)
**Input:** Per-feature `FEATURE_spec.md` — defines intent, requirements, and constraints for a single feature or slice.  

**Task:** Create a matching per-feature `FEATURE_plan.md` — the single evolving source of truth for that feature through implementation. Use a clear, consistent `FEATURE` prefix (e.g., `auth-login_plan.md`).

**Plan structure:**
- **Overview:** purpose, goals, and scope.  
- **Architecture & Design:** main components, data flow, and interfaces.  
- **Implementation Steps:** ordered, actionable milestones (each independently completable).  
- **Test Plan:** initial testing strategy (functional coverage, edge cases, validation).  
- **Done Criteria:** explicit checklist for completion (including docs/ADRs when relevant).  
- **Inline Delta Markers:** use ✅ or `[done]` for progress tracking.

**Guidelines:**
Keep it concise, declarative, and implementation-oriented.  
No meta commentary or verbosity — the plan should read like a live roadmap.

---

**Invariant:**  
At any point in time, an agent or engineer should be able to continue work using
*only* the current `FEATURE_plan.md` as the source of truth for that feature.

---

## 🔄 2. Plan Update (during Implementation)
**Input:** Current per-feature `FEATURE_plan.md` and recent changes for that feature.

**Task:** Revise the plan so it accurately reflects current reality.

**Guidelines:**
- Update completion markers beside finished tasks.  
- Adjust architecture or steps to match actual implementation.  
- Remove obsolete ideas or branches.  
- Keep entries brief but clear enough for another engineer or LLM to continue seamlessly.  
- Update test plan for new behaviors or edge cases.  

The plan must always represent the *current truth*, not a log or discussion.

---

## 📘 3. Documentation Conversion (after Completion)
**Input:** Finalized per-feature `FEATURE_plan.md`.  

**Task:** Produce concise, clean developer documentation (`FEATURE_docs.md`) for that feature, suitable for README or internal wiki.

**Include:**
- Purpose and scope.  
- Architecture overview.  
- Implementation summary.  
- Testing and validation approach.  
- Completion status and future improvements.  

Keep technical tone and Markdown formatting.  
Exclude process chatter or outdated deltas unless they explain design rationale.

---

## 🧩 Micro-Format Templates

All artifacts are maintained on a per-feature basis using a consistent prefix, e.g.:
- `auth-login_spec.md`
- `auth-login_plan.md`
- `auth-login_docs.md`

Use kebab-case for `FEATURE` names unless your repo has a different convention.

### `FEATURE_spec.md` (per-feature)
Defines what and why for a single feature — stable once approved. Keep one spec per feature.

Canonical template: `../templates/feature-spec_template.md`

---

### `FEATURE_plan.md` (per-feature)

The living document for a single feature — evolves throughout development.

Canonical template: `../templates/feature-plan_template.md`
For large plans, use `../templates/master-plan_template.md` and reference scoped sub-plans (see `../templates/sub-plan_template.md`).

---

### `FEATURE_docs.md` (per-feature)

Final deliverable for a single feature — polished developer documentation.

Canonical template: `../templates/feature-docs_template.md`

---

## 🗂️ Usage Notes

### Anti-drift rules

To prevent shared knowledge from silently diverging across repos:

- **Canonicalize shared docs:** if a document impacts >1 repo, move/create it under `kb/` (typically `specs/`, `interfaces/`, or `constraints/`).
- **Use shims instead of copies:** replace duplicated repo-local copies with a short shim that links to the canonical kb doc (and keep repo-specific notes separated).
- **No silent forks:** if behavior must diverge, capture it explicitly in the spec and/or via an ADR.
- **Update plans as you go:** `_plan.md` must reflect current reality; keep progress markers up to date.

### Repo-local docs (non-shared)

In a multi-repo setup, not all documentation belongs in `kb/`. Each code repo may keep repo-specific docs (build/run/deploy notes, local architecture, implementation details).

**Rule:** prefer canonical `kb/` docs for anything that affects multiple repos; use repo-local docs only for repo-specific details, and link to canonical kb docs when overlap exists.

Common repo-local sources to consult (outside `kb/`):
- repo root `README.md`
- repo-local `specs/` and `docs/`
- service/module READMEs within a monorepo


### Done criteria checklist

If a feature changes shared contracts, canonical doc locations, or templates, use the checklist in `../specs/kb-system_plan.md` to avoid missing required meta-updates.


- Keep this file (`llm_workflow_reference.md`) in the repo root or `/docs/`.
- Reference it once in each agent guide (`AGENTS.md`, `agents.md`, etc.):
  
  > See `llm_workflow_reference.md` for the standard LLM planning and documentation process.

- Never embed the full text into agent configs — link only.
- Reference this workflow by name or file path in prompts.
- Avoid inlining or rephrasing the workflow contents inside prompts.

This document acts as a **stable external contract** for agents and humans alike;
it should be assumed, not re-taught, during handoffs.

- Maintain per-feature artifacts:
  - One `FEATURE_spec.md` per feature (what/why).
  - One `FEATURE_plan.md` per feature — the single evolving source of truth for that feature; all other artifacts derive from it.
  - One `FEATURE_docs.md` per feature when completed.
- Use a consistent `FEATURE` prefix (kebab-case recommended), e.g.: `auth-login_spec.md`, `auth-login_plan.md`, `auth-login_docs.md`.
- spec and plan documents should be located in the `specs/` folder and the docs in the `docs/` folder.
