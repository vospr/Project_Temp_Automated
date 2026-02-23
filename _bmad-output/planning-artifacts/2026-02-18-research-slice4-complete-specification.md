# Research: Slice 4 (Scale & Extend) — Complete Specification

**Date:** 2026-02-18
**Question:** What does Slice 4 require for implementation? Compile all references, deliverables, capabilities, and acceptance criteria.
**Sources Used:** Local files only (architecture.md, epics.md, spec-protocol.md, agent definitions, README.md)

---

## Executive Summary

Slice 4 is the **production-grade scale and extensibility layer** that transforms SDD from a single-session framework (Slices 1-3) into a reusable, permanent agent capability. It has **four major capabilities**: (1) permanent agent spec expertise built into planner/reviewer/tester definitions, (2) agent-specific spec views that minimize context, (3) optional reusable spec templates for common patterns, and (4) metrics dashboard and advanced governance.

Slice 4 is **independent** in that its activation does not require Slices 2 or 3 to be complete, though it benefits from their infrastructure.

---

## 1. Slice 4 Definition & Goals

### From Architecture Document (Section on Vertical Slices)

**Slice 4 (Scale & Extend):**
- **Goal:** Production-grade SDD with full hybrid spec model + agent extensions + spec templates + metrics dashboard
- **Trigger:** After Slice 3 proves governance; when project is mature enough to invest in permanent agent capability
- **Value:** Agents gain permanent spec expertise, spec templates accelerate authoring, advanced governance and metrics enable large-scale projects

### Key Philosophy

From architecture.md, page 70:

> "Slice 4 (Scale & Extend): Full hybrid spec model + agent extensions (planner/reviewer/tester modes) + agent-specific spec views + metrics dashboard + advanced governance. Goal: production-grade SDD."

This slice is about **scaling from a single project's temporary agents to a reusable framework where agent expertise is permanent**.

---

## 2. Deliverables & New/Modified Files

### From Architecture Document — Slice Delivery Map (Section on Project Structure)

| Slice | New Files | Modified Files | New Capabilities |
|-------|-----------|----------------|------------------|
| **4** | spec-templates/ (opt) | planner.md, reviewer.md, tester.md | Agent extensions, spec views, metrics |

### Explicit Deliverables

#### 2.1 Modified Agent Definitions

**planner.md** — Permanent Spec Authoring
- Location: `.claude/agents/planner.md`
- Current state: Contains basic spec authoring reference in "SDD Spec Authoring" section (lines 64-120)
- Slice 4 change: **Upgrade to native, permanent responsibility** — spec authoring is no longer a skill reference but built-in planner expertise
- Key additions:
  - Native gap detection algorithm (from spec-protocol.md Section "Gap Detection")
  - Just-in-time decomposition rules (3-5 tasks per batch per spec-protocol.md Section 5)
  - Constitution phase -1 gate checking (from spec-protocol.md Section 16)
  - Failure pattern library consumption (check knowledge-base/failure-patterns.md before speccing per spec-protocol.md Section 16)
  - Feature tracker entry creation per Section 12 (JSON schema)
  - Spec overview creation per Section 9 format rules

**reviewer.md** — Spec Review Mode (Dual Mode)
- Location: `.claude/agents/reviewer.md`
- Current state: Contains spec review mode section (lines 54-92)
- Slice 4 change: **Permanent dual-mode review** — code review AND spec review are both standard reviewer responsibilities
- Key additions from spec-protocol.md Section 4 (Spec Review Checklist):
  - Evidence accuracy validation (file:line references point to actual code)
  - Controlled vocabulary verification (MUST/MUST NOT/SHOULD/MAY present)
  - Observable specificity check (no banned vague terms per Section 4)
  - File scope compliance verification (no out-of-scope modifications per Section 1)
  - Assertion completeness audit (every assertion ID has a result per Section 11)
  - FAIL evidence validation (expected vs actual documented per Section 11)
- Expanded lifecycle integration per spec-protocol.md Section 15:
  - LINT_PASS → RATIFIED gate: reviewer approves spec quality before execution
  - EXECUTING → VERIFIED gate: reviewer validates evidence against code post-implementation
  - Maps to graduated escalation: NEEDS_CHANGES → Orange; BLOCKED → Red

**tester.md** — Two New Modes (Triple Mode)
- Location: `.claude/agents/tester.md`
- Current state: Contains assertion execution mode (lines 58-82) and integration verification mode (lines 84-100)
- Slice 4 change: **Permanent assertion and integration testing** — tester gains two permanent modes beyond standard test execution
- Mode 1: Assertion Execution (from spec-protocol.md Section "SDD Assertion Execution Mode")
  - Read spec packet from task description (between delimiters)
  - Read implementer's evidence report (Section 11 format)
  - For each assertion: navigate to claimed file:line, verify observable matches assertion's positive/negative
  - Compare tester finding against implementer claim
  - Output: `implementation-artifacts/YYYY-MM-DD-assertion-{task-id}.md`
  - Per-assertion table: Assertion ID | Implementer Claim | Tester Finding | Status (CONFIRMED or NEEDS_INVESTIGATION)
  - Maps to EXECUTING → VERIFIED transition (Section 15)
- Mode 2: Integration Verification (from spec-protocol.md Section "SDD Integration Verification Mode")
  - Read spec overview at `planning-artifacts/spec-F-{NNN}-{name}-overview.md`
  - Read feature tracker entry for task list
  - For each task pair with shared file_scope: verify no conflicting modifications
  - Check feature-level acceptance criteria from spec overview
  - Output: `implementation-artifacts/YYYY-MM-DD-integration-F-{NNN}.md`
  - Cross-task interaction table: Task A | Task B | Shared File | Status (COMPATIBLE or CONFLICT)
  - Feature acceptance checklist from overview criteria
  - CONFLICT findings escalate to dispatch loop

#### 2.2 Optional Spec Templates Directory

**Location:** `.claude/spec-templates/`
**Slice applicability:** Slice 4 (optional)
**From spec-protocol.md Section 17: Spec Templates Protocol**

**Template Structure:**
Each template is a YAML file with pre-filled spec fields and placeholders.

```yaml
pattern_name: "REST CRUD Endpoint"
description: "Standard create/read/update/delete operations for a resource"
typical_tier: MODERATE
intent_template: "Implement CRUD operations for {entity} resource"
assertions:
  - id: A1
    positive: "{entity} endpoint MUST return 201 on successful creation"
    negative: "{entity} endpoint MUST NOT accept creation without required fields"
  # ... more assertions
constraints:
  - "MUST implement all 4 CRUD operations"
  - "MUST validate input before processing"
file_scope_patterns:
  - "src/{entity}/*.ts"
  - "src/{entity}/*.test.ts"
```

**Placeholder Conventions** (from Section 17):
| Placeholder | Meaning | Example |
|-------------|---------|---------|
| {entity} | The domain object name | user, product, order |
| {endpoint} | The API endpoint path | /api/users, /api/products |
| {file} | A specific file path | src/auth/login.ts |
| {id} | A resource identifier | userId, productId |

**Example Templates Mentioned:**
- `rest-crud-endpoint.yaml` (MODERATE tier, 4 assertions for create/read/update/delete)
- `auth-flow.yaml` (COMPLEX tier, 5 assertions for login/logout/token/refresh/unauthorized)
- `data-pipeline.yaml` (MODERATE tier, 3 assertions for ingest/transform/output)

**Planner Consumption Workflow** (Section 17):
1. Check templates for matching pattern
2. If match found: load template as starting point
3. Adapt: fill placeholders, add/remove assertions for specific feature, adjust file_scope to project paths
4. No match: author spec from scratch
5. **Anti-blind-copy rule:** MUST NOT copy templates without adaptation; every assertion must be relevant

**Governance Position** (Section 17):
- Templates sit below spec-protocol.md in the governance cascade: constitution > spec-protocol > **templates** > skills > agent freedom
- Versioning: templates evolve with the project; additive changes preferred
- Creation: humans or architects create templates based on recurring patterns
- Evolution: failure patterns inform template updates (if pattern recurs, create/update template to prevent it)

---

## 3. Agent Extension Specifications

### 3.1 Planner Agent Extensions

**File:** `.claude/agents/planner.md`

**Current SDD Spec Authoring Section (Lines 64-120):**

Describes:
- Spec authoring workflow (classify tier → gap detection → write spec packets → embed in TaskCreate → create overview → update tracker)
- Tier behavior (TRIVIAL, SIMPLE, MODERATE, COMPLEX)
- Gap detection rules (blocking vs advisory)
- Just-in-time decomposition (spec 3-5 tasks at a time)
- Pre-spec checks (constitution Phase -1 gates, failure pattern library checks)

**Slice 4 Required Enhancements:**

From epic 5.1 (Story 5.1: Planner Agent Spec Authoring Extension):

```
As a planner agent,
I want permanent spec authoring capability built into my agent definition,
So that I author specs natively without consuming the spec-protocol.md skill each time.

Acceptance Criteria:

Given planner.md is extended with spec authoring responsibility
When the planner is dispatched to create a feature
Then it natively authors spec packets following Pattern 1 format
  AND it creates spec overview documents following Pattern 3 naming
  AND it creates feature tracker entries following Pattern 4 format
  AND it performs gap detection — identifying missing requirements or ambiguous criteria before speccing
  AND the planner only specs the next 3-5 tasks (just-in-time decomposition), not the entire DAG
```

**Specific Extensions Needed:**

1. **Permanent responsibility marker** — planner.md description should state spec authoring is now a permanent responsibility, not a skill-dependent reference
2. **Gap detection algorithm** — native ability to identify:
   - Missing acceptance criteria (blocking)
   - Ambiguous scope/unclear boundaries (blocking)
   - Circular dependencies between tasks (blocking)
   - Missing file_scope entries (advisory)
   - Untestable assertions (advisory)
3. **Just-in-time decomposition logic** — always spec next 3-5 tasks only:
   - Respect 7x7 constraint (max 7 tasks/feature total)
   - Create full spec overview upfront listing all planned tasks
   - Author per-task spec packets only for the next batch (3-5)
   - Spec the next batch when: current batch reaches VERIFIED or <2 unspecced tasks remain
4. **Pre-spec checks** — before writing any spec packet:
   - IF `planning-artifacts/constitution.md` exists → verify spec satisfies Phase -1 gates (Section 16)
   - IF `planning-artifacts/knowledge-base/failure-patterns.md` exists → check for known patterns in feature's domain
5. **Feature tracker creation** — planner creates entries with fields in exact order (Section 12):
   - id, title, phase (DRAFT), spec_overview, tasks[], verified (false)
6. **Spec overview creation** — planner creates per Section 9:
   - Naming: `planning-artifacts/spec-F-{NNN}-{kebab-name}-overview.md`
   - Content: Feature title, goal summary, task list with IDs, acceptance criteria summary
   - Feature IDs: F-001, F-002 (zero-padded 3 digits)
   - Task IDs: T-001, T-002 (globally unique, never reset)

---

### 3.2 Reviewer Agent Extensions

**File:** `.claude/agents/reviewer.md`

**Current SDD Spec Review Section (Lines 54-92):**

Describes:
- Spec review checklist (evidence accuracy, controlled vocabulary, observable specificity, file scope compliance, assertion completeness, FAIL evidence)
- Spec-specific severities
- Lifecycle integration (LINT_PASS → RATIFIED, EXECUTING → VERIFIED gates)

**Slice 4 Required Enhancements:**

From epic 5.2 (Story 5.2: Reviewer Spec Review Mode):

```
As a reviewer agent,
I want a spec review mode that validates spec quality alongside code quality,
So that I catch spec-level issues (vague assertions, missing observables, scope violations) during review.

Acceptance Criteria:

Given reviewer.md is extended with spec review mode
When the reviewer is dispatched in spec review mode
Then it validates assertion evidence matches actual code changes (file:line references are accurate)
  AND it checks that all assertions use controlled vocabulary and name specific observables
  AND it verifies file_scope was respected — no modifications outside listed files
  AND it provides structured feedback per the existing reviewer protocol (STATUS: APPROVED | NEEDS_CHANGES | BLOCKED)
```

**Specific Extensions Needed:**

1. **Dual-mode capability** — reviewer now has two permanent modes:
   - Standard code review (existing)
   - Spec review mode (new)
2. **Spec review checklist** — from spec-protocol.md Section 4, verify:
   - **Evidence accuracy:** file:line references point to actual code changes (CRITICAL if fabricated)
   - **Controlled vocabulary:** Assertions use MUST/MUST NOT/SHOULD/MAY (MAJOR if missing)
   - **Observable specificity:** Assertions name specific observables, no banned vague terms (MAJOR if violated)
   - **File scope compliance:** No files modified outside spec packet's file_scope (MAJOR if violated)
   - **Assertion completeness:** Every assertion ID has a PASS/FAIL result (MAJOR if missing)
   - **FAIL evidence:** FAIL results include expected vs actual (MAJOR if missing)
3. **Spec-specific severities** (augment standard severities):
   - **CRITICAL:** Evidence references non-existent code (file:line mismatch), assertion results fabricated, PASS claimed but observable contradicts
   - **MAJOR:** file_scope violated, missing controlled vocabulary, vague assertions without observables, missing assertion results
   - **MINOR:** SHOULD violations logged as warnings, evidence format inconsistencies, advisory scope warnings
4. **Lifecycle integration** — spec review gates two transitions:
   - **LINT_PASS → RATIFIED:** Reviewer approves spec quality before implementation begins (per Section 15)
   - **EXECUTING → VERIFIED:** Reviewer validates evidence against actual code post-implementation (per Section 15)
5. **Graduated escalation mapping** — reviewer findings feed escalation (Section 15):
   - NEEDS_CHANGES maps to Orange
   - BLOCKED maps to Red
6. **Structured feedback** — maintain existing STATUS/ISSUES/SEVERITY format but extend to spec context

---

### 3.3 Tester Agent Extensions

**File:** `.claude/agents/tester.md`

**Current SDD Modes (Lines 58-100):**

Describes:
- Assertion Execution Mode (workflow, output format)
- Integration Verification Mode (workflow, output format)

**Slice 4 Required Enhancements:**

From epic 5.3 (Story 5.3: Tester Assertion Execution & Integration Modes):

```
As a tester agent,
I want assertion execution mode and integration verification mode,
So that I can independently verify implementer claims and check feature-level integration.

Acceptance Criteria:

Given tester.md is extended with two new modes
When dispatched in assertion execution mode
Then the tester independently re-executes each assertion from the spec packet against the actual codebase
  AND results are compared against implementer-reported evidence
  AND discrepancies are flagged as NEEDS_INVESTIGATION
When dispatched in integration verification mode
Then the tester checks feature-level assertions from the spec overview
  AND verifies cross-task interactions work correctly
  AND reports integration results per feature ID
```

**Specific Extensions Needed:**

**Mode 1: Assertion Execution** (from spec-protocol.md Section 15)

Permanent capability for independent assertion verification:

1. **Workflow:**
   - Read spec packet from task description (between `# --- SPEC ---` delimiters)
   - Read implementer's evidence report (Section 11 format)
   - For each assertion: navigate to claimed file:line, verify observable matches assertion's positive/negative
   - Compare tester finding against implementer claim
2. **Output file:** `implementation-artifacts/YYYY-MM-DD-assertion-{task-id}.md`
3. **Output format:** Per-assertion table with columns:
   - Assertion ID
   - Implementer Claim
   - Tester Finding
   - Status (CONFIRMED or NEEDS_INVESTIGATION)
4. **Result states:**
   - **CONFIRMED:** Tester finding matches implementer claim
   - **NEEDS_INVESTIGATION:** Tester finding contradicts claim — escalate to dispatch loop
5. **Lifecycle mapping:** Maps to EXECUTING → VERIFIED transition (Section 15)
6. **Purpose:** Closes Vulnerability 3 (self-graded assertions) from architecture.md

**Mode 2: Integration Verification** (from spec-protocol.md Section 15)

Permanent capability for feature-level cross-task interaction verification:

1. **Workflow:**
   - Read spec overview at `planning-artifacts/spec-F-{NNN}-{name}-overview.md` (Section 9)
   - Read feature tracker entry for task list (Section 12)
   - For each task pair with shared file_scope: verify no conflicting modifications
   - Check feature-level acceptance criteria from spec overview
2. **Output file:** `implementation-artifacts/YYYY-MM-DD-integration-F-{NNN}.md`
3. **Output format:** Two sections:
   - Cross-task interaction table: Task A | Task B | Shared File | Status (COMPATIBLE or CONFLICT)
   - Feature acceptance checklist from overview criteria
4. **Result states:**
   - **COMPATIBLE:** No conflicts detected between tasks
   - **CONFLICT:** Conflicting modifications detected in shared files — escalate to dispatch loop
5. **Scope:** Per feature ID (F-NNN)
6. **Lifecycle mapping:** Feature-level verification, runs after all tasks in feature reach VERIFIED

---

## 4. Agent-Specific Spec Views

From architecture.md, cross-cutting concern #4:

> "Agent context minimization — each agent sees only its relevant spec fields; dispatch loop strips unnecessary context before passing"

**Slice 4 Implementation:**

Agents should receive role-specific views of spec packets:

| Agent | Receives | Excludes | Purpose |
|-------|----------|----------|---------|
| Planner | version, intent, title, parent_feature | assertions, evidence | Authoring only; doesn't need assertion details |
| Implementer | Full spec packet (version through file_scope) | None (implementer needs everything) | Execution against all assertions |
| Reviewer | version, intent, assertions, file_scope, evidence | freedom, assumptions, escape_clause, checksum | Review spec quality and evidence |
| Tester (assertion-execution) | version, assertions, evidence, file_scope | intent, constraints (not needed for verification) | Independent assertion verification |
| Tester (integration-verification) | Feature-level acceptance criteria from overview | Task-level spec packets | Feature-level integration checks |

**Implementation approach:**

From spec-protocol.md Section "Inline Spec Delivery Protocol" (Section 8):

- Spec packets remain embedded in task descriptions (one copy, single source of truth)
- Dispatch loop extracts role-specific views before dispatching
- Implementer receives full packet; other agents receive filtered views
- No duplication; dispatch loop does extraction at dispatch time

---

## 5. Metrics Dashboard & Advanced Governance

### 5.1 Metrics Dashboard

From architecture.md, Non-Functional Requirements:

> "Token discipline: SDD operations must fit within existing <128k budget; minimum viable spec = ~60 tokens; token budgets per feature by tier (TRIVIAL=500, SIMPLE=2000, MODERATE=8000, COMPLEX=25000)"

From vulnerability register, entry 6:

> "Token overhead underestimated | LOW | Graduated router (weighted avg ~80 tokens/task); token overhead monitoring triggers at 15% budget threshold (Slice 4)"

**Slice 4 Metrics:** (from architecture.md and vulnerabilities)

1. **Token tracking per feature:**
   - feature-tracker.json Slice 3+ fields include `token_budget` and `token_spent` (Section 12)
   - Monitor at 15% budget threshold (e.g., if budget is 8000, alert at 6800 tokens spent)
   - Track weighted average: ~80 tokens/task baseline

2. **Assertion metrics:**
   - feature-tracker.json tracks `assertions_total` and `assertions_passing` (Section 12)
   - Dashboard: display pass rate per feature and trend

3. **Entropy score:**
   - feature-tracker.json tracks `entropy_score` (Section 12)
   - Measures specification stability (changes to specs while in progress)
   - Lower entropy = more stable specs

4. **Spec quality metrics:**
   - Vague assertion detection rate (assertions failing quality gate per Section 4)
   - Evidence quality rate (missing file:line references, expected vs actual completeness)
   - Spec lint pass rate on first attempt

5. **Failure pattern metrics:**
   - Failure patterns by category (spec-quality, assertion-gaps, scope-violations, decomposition-failures, governance-gaps per Section 16)
   - Pattern resolution rate (% of patterns mitigated or resolved)

### 5.2 Advanced Governance

**Already defined in Slice 3** (from architecture.md, "Slice 3: Govern & Verify"):
- Constitution with Phase -1 gates (Section 16)
- Two-layer verification pipeline (Section 14)
- Graduated escalation (Section 15)
- Failure pattern library (Section 16)
- Spec-level circuit breaker (Section 15)

**Slice 4 additions** (from epic 5):

1. **Permanent governance in agent definitions:**
   - Planner checks Phase -1 gates natively (no external skill needed)
   - Reviewer performs graduated escalation natively (no external skill needed)
   - Tester provides independent verification natively (no external skill needed)

2. **Governance cascade at scale:**
   - constitution.md > spec-protocol.md > spec-templates/ > skills > agent freedom
   - Templates inform agent decisions without requiring constitutional changes

3. **Metrics-driven governance improvements:**
   - Use failure pattern library and metrics to refine templates
   - Use entropy score to detect unstable specs early
   - Use token overhead trends to adjust tier classifications

---

## 6. Acceptance Criteria from Epic 5

### Story 5.1: Planner Agent Spec Authoring Extension

```
Given planner.md is extended with spec authoring responsibility
When the planner is dispatched to create a feature
Then it natively authors spec packets following Pattern 1 format
  AND it creates spec overview documents following Pattern 3 naming
  AND it creates feature tracker entries following Pattern 4 format
  AND it performs gap detection — identifying missing requirements or ambiguous criteria before speccing
  AND the planner only specs the next 3-5 tasks (just-in-time decomposition), not the entire DAG
```

**Testable acceptance:**
1. Planner output contains YAML spec packets with exact field order from spec-protocol.md Section 1
2. Spec overview files created at `planning-artifacts/spec-F-{NNN}-{kebab-name}-overview.md` with section headers: Goal, Task List, Acceptance Criteria Summary, Notes
3. Feature tracker entry created in `planning-artifacts/feature-tracker.json` with fields: id, title, phase, spec_overview, tasks[], verified (in exact order)
4. Gap detection report generated for blocking gaps; advisory gaps logged in spec overview
5. First batch of tasks specced is <= 5 tasks; subsequent batches follow just-in-time rule

### Story 5.2: Reviewer Spec Review Mode

```
Given reviewer.md is extended with spec review mode
When the reviewer is dispatched in spec review mode
Then it validates assertion evidence matches actual code changes (file:line references are accurate)
  AND it checks that all assertions use controlled vocabulary and name specific observables
  AND it verifies file_scope was respected — no modifications outside listed files
  AND it provides structured feedback per the existing reviewer protocol (STATUS: APPROVED | NEEDS_CHANGES | BLOCKED)
```

**Testable acceptance:**
1. Reviewer output uses mandatory format: STATUS | ISSUES (numbered, with severity) | SUMMARY
2. Evidence accuracy check: all file:line references point to actual lines in modified files
3. Vocabulary check: every assertion contains MUST, MUST NOT, SHOULD, or MAY
4. Observable specificity check: no assertions contain banned terms ("works", "correct", "proper", "appropriate") without specific observable
5. File scope check: no modified files appear outside spec packet's file_scope list
6. Assertion completeness check: every assertion ID from spec has a PASS or FAIL result with evidence

### Story 5.3: Tester Assertion Execution & Integration Modes

```
Given tester.md is extended with two new modes
When dispatched in assertion execution mode
Then the tester independently re-executes each assertion from the spec packet against the actual codebase
  AND results are compared against implementer-reported evidence
  AND discrepancies are flagged as NEEDS_INVESTIGATION
When dispatched in integration verification mode
Then the tester checks feature-level assertions from the spec overview
  AND verifies cross-task interactions work correctly
  AND reports integration results per feature ID
```

**Testable acceptance (Assertion Execution):**
1. Tester reads spec packet from task description (between delimiters)
2. Tester reads implementer's evidence report
3. For each assertion, tester navigates to claimed file:line and verifies observable
4. Output file created at `implementation-artifacts/YYYY-MM-DD-assertion-{task-id}.md`
5. Per-assertion table with: Assertion ID | Implementer Claim | Tester Finding | Status
6. Status is CONFIRMED or NEEDS_INVESTIGATION
7. NEEDS_INVESTIGATION findings are escalated to dispatch loop

**Testable acceptance (Integration Verification):**
1. Tester reads spec overview at correct path
2. Tester reads feature tracker entry for task list
3. For each task pair with shared file_scope, tester verifies no conflicting modifications
4. Output file created at `implementation-artifacts/YYYY-MM-DD-integration-F-{NNN}.md`
5. Cross-task interaction table populated: Task A | Task B | Shared File | Status
6. Feature acceptance criteria checklist from overview included
7. CONFLICT findings escalated to dispatch loop

### Story 5.4: Reusable Spec Templates (Optional)

```
Given `.claude/spec-templates/` directory exists
When a planner is speccing a feature matching a known pattern
Then it can reference a template as a starting point (e.g., `rest-crud-endpoint.yaml`)
  AND templates contain pre-filled assertions, file_scope patterns, and constraints for the pattern
  AND templates are optional — SDD functions fully without them
  AND the planner adapts templates to the specific feature, never copies blindly
```

**Testable acceptance:**
1. `.claude/spec-templates/` directory exists with YAML files
2. Each template contains: pattern_name, description, typical_tier, intent_template, assertions, constraints, file_scope_patterns
3. Templates have placeholders ({entity}, {endpoint}, {file}, {id}) documented in planner.md or spec-protocol.md
4. Planner workflow includes "check templates for matching pattern" step
5. Planner adapts placeholders and may add/remove assertions before embedding spec packet
6. System functions identically if `.claude/spec-templates/` is absent (optional)

---

## 7. Dependencies & Integration Points

### 7.1 Slice 4 Depends On

**Required from earlier slices:**

1. **Slice 1 (MVP Pipeline):**
   - Spec format (Section 1 of spec-protocol.md)
   - Controlled vocabulary (Section 3)
   - Assertion quality gate (Section 4)
   - Graduated tier definitions (Section 6)
   - Dispatch routing (Section 7)
   - Inline spec delivery (Section 8)

2. **Slice 2 (Feature Tracker & Continuity):**
   - Feature tracker JSON schema and API (Section 12)
   - Feature tracker state transitions (Section 13)
   - Zero-handoff continuity model

3. **Slice 3 (Governance & Verification):**
   - Two-layer verification pipeline (Section 14)
   - Expanded 6-state lifecycle (Section 15)
   - Constitution and failure pattern library (Section 16)
   - Graduated escalation protocol

### 7.2 Slice 4 Enhances

1. **Planner agent:**
   - No breaking changes; spec authoring moves from skill reference to native responsibility
   - Skills field may be removed or changed to optional

2. **Reviewer agent:**
   - No breaking changes; spec review mode is additive to code review
   - New mandatory skill reference: spec-protocol

3. **Tester agent:**
   - No breaking changes; assertion/integration modes are additive to test execution
   - New mandatory skill reference: spec-protocol

### 7.3 Optional Integrations

1. **Spec templates:**
   - Entirely optional; system works identically without `.claude/spec-templates/`
   - Integration point: planner workflow includes template check (not required)

2. **Metrics dashboard:**
   - Uses data already in feature tracker (token_budget, token_spent, entropy_score, assertions_total, assertions_passing)
   - No new file format required; just visualization/reporting layer

3. **Advanced governance:**
   - Builds on Slice 3 infrastructure; no new mechanisms required
   - Metrics provide input for governance decisions (e.g., template refinement)

---

## 8. Risks & Mitigations

### 8.1 Agent Expertise Permanence

**Risk:** Making spec authoring "permanent" in planner.md increases agent complexity and might reduce flexibility.

**Mitigation:**
- Spec authoring remains optional via skill-first approach (spec-protocol.md is a skill)
- Agent definitions document when spec authoring is primary vs fallback capability
- Planner can continue to reference spec-protocol.md skill without duplication

### 8.2 Template Staleness

**Risk:** Spec templates become outdated as project evolves; agents blindly copy old templates.

**Mitigation:**
- Anti-blind-copy rule explicitly documented in planner.md (Section 17)
- Failure pattern library informs template updates (if pattern recurs, update template)
- Templates are git-tracked and versioned; humans can update them
- Templates are optional; absence doesn't block spec authoring

### 8.3 Reviewer Overload

**Risk:** Dual-mode review (code + spec) increases reviewer workload.

**Mitigation:**
- Spec review gates (LINT_PASS → RATIFIED, EXECUTING → VERIFIED) only apply to MODERATE+ tiers
- Two-layer automated verification (Section 14) reduces reviewer scope before spec review
- Graduated escalation (Section 15) prevents reviewer from being overwhelmed by trivial issues

### 8.4 Tester Independence

**Risk:** Tester assertion execution is time-consuming and might duplicate implementer work.

**Mitigation:**
- Assertion execution only runs for tasks with embedded specs (not TRIVIAL)
- Tester dispatch is optional per spec (can be skipped for simple tasks)
- Integration verification is feature-level only (runs once per feature, not per task)
- Tester findings feed escalation (NEEDS_INVESTIGATION escalates, not just logged)

---

## 9. Implementation Roadmap

### Phase 1: Agent Definition Extensions
1. Update planner.md with permanent spec authoring section (copy from current "SDD Spec Authoring" but mark as permanent)
2. Update reviewer.md with expanded spec review checklist (from spec-protocol.md Section 4)
3. Update tester.md with assertion execution and integration verification sections (already present; just mark as permanent Slice 4 features)

### Phase 2: Optional Spec Templates
1. Create `.claude/spec-templates/` directory
2. Create 3 example templates: rest-crud-endpoint.yaml, auth-flow.yaml, data-pipeline.yaml
3. Update planner.md workflow to include template-check step

### Phase 3: Context Minimization (Agent-Specific Spec Views)
1. Update dispatch logic in planner workflow to strip irrelevant spec fields before passing to each agent
2. Update implementer workflow to consume full spec packet (no change)
3. Document in spec-protocol.md Section 8 that dispatch loop provides filtered views per agent role

### Phase 4: Metrics & Monitoring
1. Update feature-tracker.json schema to include token_budget, token_spent, entropy_score, assertions_total, assertions_passing
2. Add monitoring logic to detect when token_spent exceeds 85% of token_budget (alert, not block)
3. Dashboard reporting (visualization; can be simple console output or markdown report)

### Phase 5: Advanced Governance Integration
1. Planner natively checks Phase -1 gates (constitution.md) before speccing (no external logic needed)
2. Reviewer uses graduated escalation (already defined in Section 15; integrate into reviewer workflow)
3. Tester reports NEEDS_INVESTIGATION findings with escalation context

---

## 10. Complete File Checklist

**New or modified files for Slice 4:**

| File | Change | Priority | Notes |
|------|--------|----------|-------|
| `.claude/agents/planner.md` | Extend "SDD Spec Authoring" section; mark as permanent Slice 4 responsibility | HIGH | Already has skeleton; just enhance |
| `.claude/agents/reviewer.md` | Extend "SDD Spec Review Mode" section; add expanded checklist | HIGH | Already has skeleton; just enhance |
| `.claude/agents/tester.md` | Mark "SDD Assertion Execution Mode" and "Integration Verification Mode" as permanent Slice 4 features | HIGH | Already present; just document permanence |
| `.claude/spec-templates/rest-crud-endpoint.yaml` | Create example template | MEDIUM | Optional; helps projects get started |
| `.claude/spec-templates/auth-flow.yaml` | Create example template | MEDIUM | Optional |
| `.claude/spec-templates/data-pipeline.yaml` | Create example template | MEDIUM | Optional |
| `planning-artifacts/feature-tracker.json` | Update schema to add token fields (Slice 3 change, but used in Slice 4) | MEDIUM | Slice 3 responsibility |
| `planning-artifacts/knowledge-base/failure-patterns.md` | Reference in planner pre-spec checks | MEDIUM | Already defined in Slice 3 |
| `planning-artifacts/constitution.md` | Reference in planner Phase -1 gate checks | MEDIUM | Already defined in Slice 3 |

---

## 11. Summary Table: Slice 4 Capabilities

| Capability | Agent | Scope | Input | Output | Trigger |
|-----------|-------|-------|-------|--------|---------|
| **Permanent Spec Authoring** | Planner | Per-feature | Goal + requirements | Spec packets + overviews + tracker entries | When spec-protocol.md exists |
| **Dual-Mode Review** | Reviewer | Per-task | Code + spec packet + evidence | Structured feedback with spec checks | When task has embedded spec |
| **Assertion Execution** | Tester | Per-task | Spec packet + evidence + codebase | Assertion table (CONFIRMED or NEEDS_INVESTIGATION) | Dispatched with mode=assertion-execution |
| **Integration Verification** | Tester | Per-feature | Spec overview + feature tracker + codebase | Interaction table (COMPATIBLE or CONFLICT) | Dispatched with mode=integration-verification |
| **Spec Templates** | Planner | Per-pattern | Template YAML + feature requirements | Adapted spec packet | When template matches pattern |
| **Agent-Specific Spec Views** | All | Per-dispatch | Full spec packet | Role-specific filtered view | Dispatch loop extraction |
| **Metrics Dashboard** | System | Per-feature | Feature tracker + artifact logs | Token/assertion/entropy reports | Optional monitoring layer |

---

## Sources

- [Local: `_bmad-output/planning-artifacts/architecture.md`] — Project context analysis, requirements overview, architectural decisions, ADRs, implementation patterns, project structure, slice delivery map (sections 1-11)
- [Local: `_bmad-output/planning-artifacts/epics.md`] — Epic breakdown including Epic 5 (Agent Specialization & Scale) with stories 5.1-5.4
- [Local: `.claude/skills/spec-protocol.md`] — Sections 6, 8, 9, 11-17 covering tier definitions, dispatch routing, spec overview documents, evidence reporting, feature tracker, two-layer verification, expanded lifecycle, constitution, and spec templates protocols
- [Local: `.claude/agents/planner.md`] — "SDD Spec Authoring" section (lines 64-120) with current spec authoring workflow and acceptance criteria
- [Local: `.claude/agents/reviewer.md`] — "SDD Spec Review Mode" section (lines 54-92) with spec review checklist and lifecycle integration
- [Local: `.claude/agents/tester.md`] — "SDD Assertion Execution Mode" (lines 58-82) and "SDD Integration Verification Mode" (lines 84-100) sections
- [Local: `README.md`] — Architecture and delivery model sections documenting the 4-slice vertical delivery plan and Slice 4 capabilities
