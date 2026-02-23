# Commit Whitelist (Strict to architecture.md Project Structure)

Date: 2026-02-18
Source: `_bmad-output/planning-artifacts/architecture.md` -> "Complete Project Directory Structure"

Use this whitelist if you want the commit to contain only the target project structure from the architecture document.

## Allowed Paths (only these)

### Root
1. `CLAUDE.md`
2. `README.md`
3. `.gitignore`

### `_bmad/`
4. `_bmad/core/config.yaml`

### `.claude/`
5. `.claude/agents/researcher.md`
5. `.claude/agents/planner.md`
6. `.claude/agents/architect.md`
7. `.claude/agents/implementer.md`
8. `.claude/agents/reviewer.md`
9. `.claude/agents/tester.md`
10. `.claude/skills/spec-protocol.md`
11. `.claude/skills/coding-standards.md`
12. `.claude/skills/testing-strategy.md`
13. `.claude/settings.local.json` (autonomous execution permissions)
14. `.claude/spec-templates/rest-crud-endpoint.yaml` (optional Slice 4)
14. `.claude/spec-templates/auth-flow.yaml` (optional Slice 4)
15. `.claude/spec-templates/data-pipeline.yaml` (optional Slice 4)

### `planning-artifacts/`
16. `planning-artifacts/feature-tracker.json`
17. `planning-artifacts/constitution.md` (optional Slice 3)
18. `planning-artifacts/spec-F-001-*-overview.md`
19. `planning-artifacts/spec-F-002-*-overview.md`
20. `planning-artifacts/decisions.md`
21. `planning-artifacts/project-status.md`
22. `planning-artifacts/session-context.md`
23. `planning-artifacts/knowledge-base/README.md`
24. `planning-artifacts/knowledge-base/failure-patterns.md`

### `implementation-artifacts/`
25. `implementation-artifacts/**` (runtime outputs created by implementer/reviewer/tester)

### `docs/`
26. `docs/**` (if applicable)

## Implementation-Derived Files (from story execution artifacts)

These are the concrete non-artifact files that implementation stories explicitly created/modified (derived from `Target file:` entries in `_bmad-output/implementation-artifacts/*.md`).

Commit these when present, even though story markdown files themselves are excluded.

1. `.claude/skills/spec-protocol.md`
   - Created in story `1-1`
   - Modified through stories `1-2`, `1-3`, `2-2`, `2-3`, `2-4`, `2-5`, `3-1`, `3-2`, `4-1`, `4-2`, `4-3`, `5-4`
2. `CLAUDE.md`
   - Modified in story `2-1` (SDD dispatch loop integration)
3. `.claude/agents/planner.md`
   - Modified in story `5-1`
4. `.claude/agents/reviewer.md`
   - Modified in story `5-2`
5. `.claude/agents/tester.md`
   - Modified in story `5-3`

Notes:

- Do **not** commit `_bmad-output/implementation-artifacts/*.md` as implementation deliverables for the template runtime itself.
- Optional runtime-created paths (for example `planning-artifacts/feature-tracker.json`, `planning-artifacts/constitution.md`, `planning-artifacts/knowledge-base/failure-patterns.md`, `.claude/spec-templates/*.yaml`) remain allowed by the whitelist when they exist.

## Explicitly Excluded (not in architecture project structure)

1. `_bmad/**` (except `_bmad/core/config.yaml`)
2. `_bmad-output/**`
3. `.claude/commands/**`
4. `.claude/settings.json`
6. `tests/**`
7. `comparison.md`
8. `further_sdd.md`
9. `SCENARIO*.md`
10. `START-HERE.md`
11. `VERIFICATION-CHECKLIST.md`
12. `test-runner.sh`
13. Any other path not listed in "Allowed Paths"

## Strict Staging Commands (PowerShell)

```powershell
# reset staging
git restore --staged .

# add root
git add CLAUDE.md README.md .gitignore

# add bmad config
git add _bmad/core/config.yaml

# add claude agent/skills runtime files
git add .claude/agents/researcher.md
git add .claude/agents/planner.md
git add .claude/agents/architect.md
git add .claude/agents/implementer.md
git add .claude/agents/reviewer.md
git add .claude/agents/tester.md
git add .claude/skills/spec-protocol.md
git add .claude/skills/coding-standards.md
git add .claude/skills/testing-strategy.md
git add .claude/settings.local.json

# optional slice artifacts
git add .claude/spec-templates/rest-crud-endpoint.yaml
git add .claude/spec-templates/auth-flow.yaml
git add .claude/spec-templates/data-pipeline.yaml

git add planning-artifacts/feature-tracker.json
git add planning-artifacts/constitution.md
git add planning-artifacts/spec-F-001-*-overview.md
git add planning-artifacts/spec-F-002-*-overview.md
git add planning-artifacts/decisions.md
git add planning-artifacts/project-status.md
git add planning-artifacts/session-context.md
git add planning-artifacts/knowledge-base/README.md
git add planning-artifacts/knowledge-base/failure-patterns.md

# runtime/docs (if present)
git add implementation-artifacts
git add docs

# verify staged files are strictly within whitelist
git diff --cached --name-only
```
