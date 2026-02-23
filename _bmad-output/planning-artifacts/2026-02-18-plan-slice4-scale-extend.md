# Plan: Slice 4 — Scale & Extend
**Date:** 2026-02-18
**Goal:** Complete SDD Slice 4 (Scale & Extend) — deliver permanent agent spec expertise, agent-specific spec views, reusable spec templates, and a metrics dashboard protocol. Transform SDD from a single-session framework into a production-grade, permanent agent capability.
**Branch:** phase2-slice4

---

## Context: What's Already Done

The following Slice 4 work was completed in prior implementation passes:

| File | Status | Content |
|------|--------|---------|
| `.claude/agents/planner.md` | DONE (skeleton) | SDD Spec Authoring section (lines 64-120): tier classification, gap detection, JIT decomposition, pre-spec checks, tracker creation |
| `.claude/agents/reviewer.md` | DONE (skeleton) | SDD Spec Review Mode (lines 54-92): checklist, spec-specific severities, lifecycle integration |
| `.claude/agents/tester.md` | DONE (skeleton) | SDD Assertion Execution Mode (lines 58-82) + Integration Verification Mode (lines 84-100) |
| `.claude/skills/spec-protocol.md` | DONE (skeleton) | Section 17 (Spec Templates): concept, placeholder conventions, template lifecycle, template sketches |

**Key finding:** Agent definitions already contain their SDD extension sections. The remaining work is: (1) auditing those sections against Epic 5 acceptance criteria, (2) filling any gaps, (3) creating actual YAML template files, (4) adding spec views to CLAUDE.md, and (5) adding the metrics section to spec-protocol.md.

---

## What Remains (Tasks Created)

| Task | Subject | Agent | Priority |
|------|---------|-------|----------|
| T-6 | Audit agent definitions against Epic 5 acceptance criteria | reviewer | HIGH |
| T-7 | Patch agent definitions with any gaps found in audit | implementer | HIGH |
| T-8 | Create spec template YAML files in .claude/spec-templates/ | implementer | HIGH |
| T-9 | Add agent-specific spec views to CLAUDE.md dispatch Step 5 | implementer | HIGH |
| T-10 | Add metrics dashboard section and Slice 4 tracker fields to spec-protocol.md | implementer | HIGH |
| T-11 | Update planner.md to reference spec-templates in spec authoring workflow | implementer | MEDIUM |
| T-12 | Write Slice 4 plan summary to planning-artifacts and update README Slice 4 status | implementer | LOW |

---

## Task DAG

```
T-6 (audit) ─────────────────────────────────────┐
                                                   │
T-6 → T-7 (patch gaps) ──────────────────────────┤
                                                   │
T-8 (create templates) ──────────────────────────┤──→ T-11 (planner template ref) ──→ T-12 (summary)
                                                   │
T-9 (CLAUDE.md spec views) ──────────────────────┤──→ T-12 (summary)
                                                   │
T-10 (spec-protocol metrics) ────────────────────┘──→ T-12 (summary)
```

Detailed dependency chain:
- T-6 blocks T-7 (patch requires audit results)
- T-7 + T-8 block T-11 (planner.md update requires patch complete + templates exist)
- T-7 + T-8 + T-9 + T-10 + T-11 all block T-12 (summary requires all work complete)

---

## Parallel Execution Groups

### Group 1 (can run simultaneously — no shared files)
- **T-6**: Audit agent definitions (reviewer agent, read-only)
- **T-8**: Create spec templates (implementer, new files only in .claude/spec-templates/)
- **T-9**: Update CLAUDE.md dispatch Step 5 (implementer, touches only CLAUDE.md)
- **T-10**: Add metrics to spec-protocol.md (implementer, touches only spec-protocol.md)

### Group 2 (after T-6 completes)
- **T-7**: Patch agent definitions (requires audit output, touches agent .md files)

### Group 3 (after T-7 and T-8 complete)
- **T-11**: Update planner.md template reference (touches planner.md — must not conflict with T-7)

### Group 4 (after all above complete)
- **T-12**: Write summary and update README.md

---

## Files Modified / Created in Slice 4

| File | Change Type | Task |
|------|-------------|------|
| `.claude/agents/planner.md` | Modified (gap patches + template workflow) | T-7, T-11 |
| `.claude/agents/reviewer.md` | Modified (gap patches only if needed) | T-7 |
| `.claude/agents/tester.md` | Modified (gap patches only if needed) | T-7 |
| `.claude/spec-templates/rest-crud-endpoint.yaml` | Created (NEW) | T-8 |
| `.claude/spec-templates/auth-flow.yaml` | Created (NEW) | T-8 |
| `.claude/spec-templates/data-pipeline.yaml` | Created (NEW) | T-8 |
| `CLAUDE.md` | Modified (Step 5 agent spec views) | T-9 |
| `.claude/skills/spec-protocol.md` | Modified (Section 12 Slice 4 fields + Section 18 metrics) | T-10 |
| `README.md` | Modified (Slice 4 status description) | T-12 |
| `planning-artifacts/2026-02-18-plan-slice4-scale-extend.md` | Created (this file) | Planner |
| `planning-artifacts/2026-02-18-review-slice4-agent-audit.md` | Created (audit output) | T-6 |

---

## Slice 4 Capabilities Being Delivered

| Capability | Status | Delivered By |
|-----------|--------|-------------|
| Permanent Spec Authoring (planner.md) | SKELETON EXISTS — audit + patch | T-6, T-7 |
| Dual-Mode Review (reviewer.md) | SKELETON EXISTS — audit + patch | T-6, T-7 |
| Assertion Execution Mode (tester.md) | SKELETON EXISTS — audit + patch | T-6, T-7 |
| Integration Verification Mode (tester.md) | SKELETON EXISTS — audit + patch | T-6, T-7 |
| Reusable Spec Templates (.yaml files) | NOT YET CREATED | T-8 |
| Template Workflow in planner.md | NOT YET ADDED | T-11 |
| Agent-Specific Spec Views (CLAUDE.md) | NOT YET ADDED | T-9 |
| Metrics Dashboard (spec-protocol.md §18) | NOT YET ADDED | T-10 |
| Slice 4 tracker fields (spec-protocol.md §12) | NOT YET ADDED | T-10 |

---

## Risk Notes

### Risk 1: Agent Audit Finds Many Gaps
If T-6 finds that the existing agent sections are substantially incomplete against Epic 5 acceptance criteria, T-7 will need to make larger edits than expected. The task is designed to handle this — but if gaps require architectural changes (e.g., agent tools change), escalate to the dispatch loop before proceeding.

### Risk 2: CLAUDE.md 200-Line Limit
CLAUDE.md currently has complex dispatch loop content. Adding agent-specific spec views to Step 5 must stay within the 200-line limit. T-9 is designed with this constraint: the update should be additive and concise (reference to spec-protocol.md rather than duplicating the full table).

### Risk 3: spec-protocol.md Modification Ordering
T-10 modifies spec-protocol.md (Section 12 and new Section 18). No other task modifies spec-protocol.md. No race condition risk — T-10 can run in parallel with T-6, T-8, T-9.

### Risk 4: planner.md Modified by Two Tasks
Both T-7 (gap patch) and T-11 (template workflow) modify planner.md. T-11 is blocked by T-7 to prevent concurrent edits. T-11 must read the post-T-7 version of planner.md before making its addition.

### Risk 5: Template Quality
Spec templates must use controlled vocabulary and specific observables to be useful. T-8 must produce YAML files that pass the same assertion quality gate as live specs. The implementer should treat template authoring with the same rigor as spec packet authoring.

---

## Acceptance: Slice 4 Complete When

1. Audit report (T-6) confirms all Epic 5 criteria are met (or gaps are patched by T-7)
2. Three YAML files exist in `.claude/spec-templates/` with all required fields
3. CLAUDE.md Step 5 documents role-filtered spec views for planner/implementer/reviewer/tester
4. spec-protocol.md Section 12 includes Slice 4 fields (tier, token_budget, token_spent, entropy_score, assertions_total, assertions_passing)
5. spec-protocol.md Section 18 defines the metrics dashboard protocol
6. planner.md Spec Authoring Workflow includes the template consumption step
7. README.md Slice 4 description reflects completed deliverables
