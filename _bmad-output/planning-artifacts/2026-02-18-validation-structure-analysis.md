# Validation Structure Analysis: Existing Tests vs. Scenario D

**Date:** 2026-02-18
**Purpose:** Understand what structural validation already exists, and identify what behavioral/integration testing Scenario D will add.

---

## Overview: 4 Test Suites + 1 Master Runner

The project has a well-organized test structure with four independent validation suites orchestrated by a master runner:

1. **validate-template.sh** — Basic structural/file presence checks
2. **validate-agents.sh** — Agent YAML frontmatter and config validation
3. **validate-bmad-workflows.sh** — BMAD engine and workflow config validation
4. **validate-sdd.sh** — SDD protocol compliance and architecture validation
5. **run-all-tests.sh** — Master runner (orchestrates 1-4 in sequence)

Total: **~54 test assertions** across all suites

---

## Test Suite 1: `validate-template.sh` (49 lines)

**Scope:** Basic template structural integrity
**Test Count:** ~23 assertions
**Validation Type:** File presence, directory structure, basic content checks

### Tests Performed

| Category | Test | Type |
|----------|------|------|
| **Core Files** | CLAUDE.md exists | Presence |
| | CLAUDE.md ≤ 200 lines | Size bound |
| **CLAUDE.md Content** | Contains "Core Operating Principles" | Content |
| | Contains "Dispatch Loop" | Content |
| | Contains "Communication Patterns" | Content |
| | Contains "Token Budget" | Content |
| | Contains "Git Workflow" | Content |
| **Agents Dir** | `.claude/agents/` exists | Presence |
| | researcher.md exists | Presence |
| | planner.md exists | Presence |
| | architect.md exists | Presence |
| | implementer.md exists | Presence |
| | reviewer.md exists | Presence |
| | tester.md exists | Presence |
| | CLAUDE.md (index) exists | Presence |
| | _agent-template.md exists | Presence |
| **Agent Structure** | researcher.md has 'name:' | YAML field |
| | researcher.md has 'model:' | YAML field |
| | researcher.md has 'description:' | YAML field |
| | researcher.md has 'tools:' | YAML field |
| **Skills Dir** | `.claude/skills/` exists | Presence |
| | git-workflow.md exists | Presence |
| | coding-standards.md exists | Presence |
| | review-checklist.md exists | Presence |
| | testing-strategy.md exists | Presence |
| | architecture-principles.md exists | Presence |
| | CLAUDE.md (index) exists | Presence |
| | No [PLACEHOLDER] markers | Content |
| **Security** | .gitignore exists | Presence |
| | .gitignore blocks .env | Content |
| | .gitignore blocks secrets/ | Content |
| | settings.json exists | Presence |
| **Git Repo** | .git/ exists | Presence |
| | Has commits | Git state |
| | Main/master branch exists | Git state |
| **Directories** | .claude/ exists | Presence |
| | planning-artifacts/ exists | Presence |

**Key Constraint:** Tests file/directory presence and size bounds. Does NOT test:
- Agent behavior or routing logic
- Dispatch loop actual execution
- Token counting
- Task state management

---

## Test Suite 2: `validate-agents.sh` (99 lines)

**Scope:** Agent definition file compliance
**Test Count:** ~25 assertions
**Validation Type:** YAML schema, field presence, model validity

### Tests Performed

**Per-Agent Tests** (applied to all agents except CLAUDE.md and _agent-template.md):

| Test | Type |
|------|------|
| Has 'name:' field | YAML presence |
| Has 'model:' field | YAML presence |
| Has 'description:' field | YAML presence |
| Has 'tools:' list | YAML presence |
| Model is valid (haiku/sonnet/opus) | Enum validation |
| Description is meaningful (>20 chars) | Content length |
| Has tools defined (count > 0) | YAML cardinality |

**Agent Index Tests** (CLAUDE.md in .claude/agents/):

| Test | Type |
|------|------|
| Index mentions researcher | Cross-reference |
| Index mentions planner | Cross-reference |
| Index mentions architect | Cross-reference |
| Index mentions implementer | Cross-reference |
| Index mentions reviewer | Cross-reference |
| Index mentions tester | Cross-reference |

**Key Constraint:** Tests static agent config (YAML frontmatter). Does NOT test:
- Agent actual execution
- Tool invocation logic
- Agent model loading in Claude API
- Skills referenced in agent config
- disallowedTools constraints (except in SDD suite)

---

## Test Suite 3: `validate-bmad-workflows.sh` (103 lines)

**Scope:** BMAD workflow engine and configuration
**Test Count:** ~15 assertions
**Validation Type:** File presence, BMAD config schema

### Tests Performed

| Category | Test | Type |
|----------|------|------|
| **BMAD Core** | _bmad/ directory exists | Presence |
| | _bmad/core/ exists | Presence |
| | _bmad/bmm/ exists | Presence |
| **Workflow Engine** | workflow.xml exists | Presence |
| | workflow.xml has <flow> section | XML structure |
| | workflow.xml has protocols | XML structure |
| | Has discover_inputs protocol | XML content |
| **BMM Config** | config.yaml exists | Presence |
| | Has project_name | YAML field |
| | Has output_folder | YAML field |
| | Has user_name | YAML field |
| **QA Automate** | QA automate workflow dir exists | Presence |
| | workflow.yaml exists | Presence |
| | instructions.md exists | Presence |
| | Has config_source | YAML field |
| | Has instructions path | YAML field |
| | References config.yaml | Content |
| **Output** | _bmad-output/ exists | Presence |
| | planning-artifacts/ exists | Presence |
| | implementation-artifacts/ exists | Presence |

**Key Constraint:** Tests BMAD directory and file presence, minimal schema. Does NOT test:
- BMAD workflow execution
- Spec packet generation
- Task decomposition
- Artifact generation quality

---

## Test Suite 4: `validate-sdd.sh` (259 lines — largest suite)

**Scope:** SDD protocol compliance and architecture validation
**Test Count:** **~45 assertions** (most comprehensive)
**Validation Type:** Content presence, cross-file consistency, schema compliance

### Tests Performed

**A. spec-protocol.md Content Validation** (~13 tests)

| Test | Type |
|------|------|
| spec-protocol.md exists | Presence |
| spec-protocol.md >500 lines | Size bound |
| Section 1: Spec Packet Format | Content |
| YAML delimiters: --- SPEC --- | Content |
| YAML delimiters: --- END SPEC --- | Content |
| Tier definitions (TRIVIAL/SIMPLE/MODERATE/COMPLEX) | Content |
| Controlled vocabulary (MUST/MUST NOT/SHOULD/MAY) | Content |
| Assertion quality gate (bans vague terms) | Content |
| 7x7 rule present | Content |
| Governance principles present | Content |
| Tier classification decision table | Content |
| Section 7: SDD Dispatch Routing | Content |
| Section 8-12: All major sections present | Content |
| Section 17: Spec Templates Protocol | Content |
| Token budgets (500/2000/8000/25000) | Content |

**B. CLAUDE.md SDD Integration** (~6 tests)

| Test | Type |
|------|------|
| References spec-protocol.md | Cross-file |
| Contains spec_tier classification | Content |
| Contains NEEDS_RESPEC handling | Content |
| CLAUDE.md ≤ 200 lines | Size bound |
| Preserves Dispatch Loop steps | Content |

**C. Agent SDD Extensions** (~9 tests)

Per planner/reviewer/tester:

| Test | Type |
|------|------|
| Has spec-protocol in skills | Field presence |
| Has spec authoring workflow | Content |
| Has just-in-time decomposition | Content |
| reviewer: spec review mode section | Content |
| reviewer: spec-specific severities | Content |
| tester: assertion execution mode | Content |
| tester: integration verification mode | Content |
| tester: CONFIRMED/NEEDS_INVESTIGATION statuses | Content |
| Line count reasonable (>50) | Size bound |

**D. Architecture Compliance** (~8 tests)

| Test | Type |
|------|------|
| architecture.md exists | Presence |
| Contains 6 Irreducible Truths | Content |
| Contains ADR-001 through ADR-005 | Content |
| Contains vulnerability register | Content |
| Contains vertical slices description | Content |
| epics.md exists | Presence |
| Epics contains Epic 1-5 | Content |
| All 14 implementation artifacts exist | File count |

**E. Cross-Cutting SDD Invariants** (~9 tests)

| Test | Type |
|------|------|
| No non-reviewer agent blocks both Write and TaskCreate | Invariant |
| All spec-protocol agents have Read tool | Tool consistency |
| Governance cascade documented | Content |
| Token budget per tier documented | Content |
| Schema versioning (version: 1) | Content |
| Backward compatibility documented | Content |
| Feature tracker schema fields documented | Content |
| Evidence format documented | Content |

---

## Test Suite 5: `run-all-tests.sh` (81 lines)

**Scope:** Master orchestrator
**Purpose:** Sequentially runs all 4 suites and aggregates pass/fail results

**Behavior:**
- Runs tests in order: template → agents → bmad → sdd
- Continues on failure (set +e)
- Makes test scripts executable (chmod +x)
- Outputs color-coded results (RED/GREEN/BLUE)
- Exits 0 if all suites pass, 1 otherwise

**Does NOT:**
- Provide parallel execution
- Implement retry logic
- Capture stderr/stdout separately
- Report granular pass/fail per suite

---

## Summary: Coverage Map

| Category | Coverage | Gaps |
|----------|----------|------|
| **File/Directory Presence** | ~40 assertions | None — comprehensive |
| **YAML Schema/Frontmatter** | ~20 assertions | YAML nesting/list structure not deeply validated |
| **Static Content Checks** | ~25 assertions | Grep-based; regex limitations |
| **Git State** | ~3 assertions | Very basic (commit presence only) |
| **Configuration** | ~8 assertions | Config file presence only; no parsing |
| **Agent Behavior** | 0 assertions | **MAJOR GAP** |
| **Dispatch Logic** | 0 assertions | **MAJOR GAP** |
| **Task State Machine** | 0 assertions | **MAJOR GAP** |
| **Token Counting** | 0 assertions | **MAJOR GAP** |
| **SDD Workflow** | 0 assertions | **MAJOR GAP** |
| **Spec Generation** | 0 assertions | **MAJOR GAP** |
| **Integration Tests** | 0 assertions | **MAJOR GAP** |

---

## What Scenario D Will Add (Behavioral Testing)

Scenario D must add behavioral and integration validation **on top of** the existing structural tests:

### 1. Agent Dispatch Logic
- [ ] Task routing to correct agent based on type
- [ ] Agent receives correct context/artifacts
- [ ] Agent return values parsed and processed
- [ ] BLOCKED/NEEDS_RESPEC flags handled correctly

### 2. Dispatch Loop Execution
- [ ] State reading from files works
- [ ] Task selection (lowest unblocked ID) works
- [ ] Task status transitions (pending → in_progress → completed/blocked)
- [ ] Dependency blocking logic
- [ ] Token budget enforcement

### 3. SDD Workflow (Spec Generation)
- [ ] Planner generates valid YAML spec packets
- [ ] Spec packets have required sections
- [ ] Spec tier classification correct
- [ ] Inline spec delivery via TaskList works
- [ ] Feature tracker JSON schema matches

### 4. Spec Lifecycle
- [ ] State transitions (DRAFT → ACTIVE → DONE)
- [ ] Evidence collection and reporting
- [ ] Respec triggers correctly
- [ ] Backward compatibility (SDD disabled by default)

### 5. Integration Tests
- [ ] Full dispatch cycle (read → select → dispatch → process)
- [ ] Artifact generation validation (not just presence)
- [ ] Cross-artifact consistency checks
- [ ] Error handling and recovery
- [ ] Compaction/session management

### 6. Regression Tests
- [ ] All existing structural tests still pass (baseline)
- [ ] No breaking changes to agent interfaces
- [ ] Git workflow still functional

---

## Existing Test Limitations

1. **All grep-based** — brittle for complex validation (e.g., YAML nesting)
2. **No exit codes captured** — can't validate agent execution failures
3. **No artifact content validation** — only presence checks
4. **No state machine validation** — can't test task transitions
5. **No integration tests** — can't test full dispatch cycle
6. **No performance metrics** — can't measure token usage, latency
7. **No error injection** — can't test error handling paths
8. **No parallel test isolation** — can't test concurrent operations

---

## Recommendation for Scenario D

Scenario D should:

1. **Preserve all existing tests** as regression baseline
2. **Add integration test suite** (validate-integration.sh) for:
   - Full dispatch loop simulation
   - Agent interaction testing
   - Artifact generation and consistency
3. **Add behavioral test suite** (validate-behavior.sh) for:
   - Spec packet generation
   - State machine transitions
   - Token budget enforcement
4. **Add diagnostic tools** for:
   - Agent execution tracing
   - Task state dumping
   - Artifact diff reporting

See planning-artifacts/2026-02-18-scenario-d-test-strategy.md for detailed design.

