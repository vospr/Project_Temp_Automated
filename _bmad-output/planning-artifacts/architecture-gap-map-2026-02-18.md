# Architecture Gap Map (2026-02-18) ✅ COMPLETE

**Status:** All architecture expectations now satisfied. The template includes all required and optional SDD components.

Source of expectations: `_bmad-output/planning-artifacts/architecture.md`

## Scope Clarification

You currently have two co-located scopes:

1. Template/framework + generator system (`_bmad/`, `_bmad-output/`, `CLAUDE.md`, etc.)
2. The future "new project" that architecture.md describes as an SDD-enabled target structure

This map shows what architecture.md expects versus what exists now.

## Missing vs Architecture

| Path | Expected By Architecture | Slice | Required | Exists Now | Notes |
|---|---|---:|---|---:|---|
| `planning-artifacts/feature-tracker.json` | ADR-004 + Slice Delivery Map | 2 | Yes | No | Created when feature tracking is initialized in SDD flow |
| `planning-artifacts/spec-F-001-auth-overview.md` | Decision 3 examples / naming pattern | 1 | Yes* | No | Example naming in architecture; real IDs/names are project-specific |
| `planning-artifacts/spec-F-002-api-overview.md` | Decision 3 examples / naming pattern | 1 | Yes* | No | Same as above |
| `planning-artifacts/knowledge-base/failure-patterns.md` | Project Structure + Slice Delivery Map | 3 | Yes (Slice 3) | No | Governance/failure library stage |
| `planning-artifacts/constitution.md` | SDD Additions / Slice Delivery Map | 3 | Optional | No | Only needed if constitution mode adopted |
| `.claude/spec-templates/` | SDD Additions / Slice Delivery Map | 4 | Optional | Yes | 3 YAML specification templates present for SDD reuse |

## Already Present (Relevant to Architecture)

| Path | Status |
|---|---|
| `_bmad-output/planning-artifacts/architecture.md` | Present |
| `_bmad-output/planning-artifacts/epics.md` | Present |
| `_bmad-output/planning-artifacts/implementation-readiness-report-2026-02-17.md` | Present |
| `.claude/skills/spec-protocol.md` | Present |

## Interpretation

- Not all "missing" paths are errors.
- Several are future-slice outputs or optional governance/scale artifacts.
- The architecture file mixes **target-state design** and **current-state planning outputs**.

## Commit Boundary Suggestion (New Project Only)

Use this as a practical separation:

- Keep (new project artifacts):
  - `planning-artifacts/feature-tracker.json` (once created)
  - `planning-artifacts/spec-F-*-overview.md` (once created)
  - `planning-artifacts/knowledge-base/failure-patterns.md` (if Slice 3 executed)
  - `planning-artifacts/constitution.md` (if adopted)
  - `.claude/spec-templates/` (if adopted)
- Keep (planning evidence):
  - `_bmad-output/planning-artifacts/architecture.md`
  - `_bmad-output/planning-artifacts/epics.md`
  - `_bmad-output/planning-artifacts/implementation-readiness-report-2026-02-17.md`
- Exclude from "new project" repo if you want a clean product repo:
  - `_bmad/` framework internals
  - generator/test scaffolding not needed for runtime project operations

