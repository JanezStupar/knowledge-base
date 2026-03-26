# Plan: KB System Maintenance (Meta)

## Overview
This plan governs changes to the <PROJECT> knowledge base itself (structure, conventions, templates, canonicality rules).

Goal: prevent drift between “policy” (README/ADRs), “process” (plans), and “practice” (where files actually live).

**Status:** active (evergreen)

## Invariants
- `kb/` is embedded at repo root in every code repo (via `git submodule`).
- Cross-repo knowledge is canonical in `kb/`.
- Templates are canonical in `kb/templates/`.
- ADRs are append-only and never edited after acceptance.

## Operating Rules
- Any structural or convention change must be recorded in either:
  - `README.md` (policy), and/or
  - a new ADR (preferred when the change has trade-offs)
- Plans are living documents; when reality changes, update the relevant `*_plan.md`.

## Done Criteria (Anti-Footgun Checklist)
Use this checklist for any change that affects conventions, templates, or canonical locations.

- [ ] Policy updated: `kb/README.md` and/or a new ADR documents the change
- [ ] Plan updated: the governing `*_plan.md` reflects the change
- [ ] Templates updated (if applicable): `kb/templates/` is the canonical source
- [ ] Pointers updated: folder `README.md` files link to canonical templates/docs
- [ ] Cross-links checked: moved/renamed docs still have an obvious entry point (`index.md` or shim)

## Notes
- This plan is intentionally small and stable; put feature work into `specs/<topic>/...`.
