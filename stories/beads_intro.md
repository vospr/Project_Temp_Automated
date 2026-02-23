# Beads Core Technology Architecture

Here's how **Dolt**, **Git**, and **Hash-based IDs** work together:

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                     BEADS ARCHITECTURE                              │
└─────────────────────────────────────────────────────────────────────┘

                          USER/AGENT COMMAND
                                  │
                    ┌─────────────▼─────────────┐
                    │    Beads CLI (bd)         │
                    │   - create, update        │
                    │   - dep, claim, close     │
                    └──────────────┬────────────┘
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
        ▼                          ▼                          ▼
    ┌────────────┐         ┌──────────────┐        ┌─────────────┐
    │  DOLT DB   │         │ HASH GENERATOR│        │ GIT HOOKS   │
    │ (SQL)      │         │               │        │             │
    │            │         │ bd-a1b2       │        │ pre-commit  │
    │ - Tables   │         │ bd-c3d4       │        │ post-merge  │
    │ - Rows     │         │ (Deterministic│        │             │
    │ - Audit    │         │  from content)│        └──────┬──────┘
    └──────┬─────┘         └──────┬────────┘               │
           │                      │                        │
           └──────────────┬───────┴────────────────────────┘
                          │
                          ▼
                ┌─────────────────────┐
                │  .beads/issues.jsonl│
                │  (Git Portable)     │
                │                     │
                │ {                   │
                │  "id": "bd-a1b2",   │
                │  "title": "...",    │
                │  "status": "open",  │
                │  "deps": [...]      │
                │ }                   │
                └──────────┬──────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  GIT COMMIT │
                    │   & PUSH    │
                    └─────────────┘
```

---

## How They Work Together

### 1. DOLT - The Source of Truth

```
┌─────────────────────────────────────────┐
│         DOLT SQL DATABASE               │
├─────────────────────────────────────────┤
│                                         │
│  issues TABLE:                          │
│  ┌──────────────────────────────┐       │
│  │ id   │ title   │ status │    │       │
│  ├──────────────────────────────┤       │
│  │ a1b2 │ Fix bug │ in_progress │       │
│  │ c3d4 │ Add test│ open    │   │       │
│  └──────────────────────────────┘       │
│                                         │
│  FEATURES:                              │
│  ✓ Cell-level 3-way merge              │
│  ✓ Version history (audit trail)       │
│  ✓ Native branching                    │
│  ✓ Automatic commits on each write     │
│  ✓ SQL query capabilities              │
│                                         │
└─────────────────────────────────────────┘
```

### 2. Hash-Based IDs - Collision Prevention

```
DETERMINISTIC HASH GENERATION
─────────────────────────────────

Input: {
  title: "Fix authentication",
  type: "task",
  created_at: "2026-02-23T09:00:00Z"
}
  │
  ├─► SHA256 Hash
  │
  └─► First 4 chars of hash
      │
      └─► "a1b2"  (HASH-based ID)
          │
          └─► "bd-a1b2" (Final Issue ID)

ADVANTAGE:
─────────
• Two agents in different branches creating tasks
  with identical content = SAME ID (no collision!)

• Alice creates "Fix bug" → bd-a1b2
• Bob creates "Fix bug" → bd-a1b2  ✓ (same hash, auto-deduplicated)

• If content differs slightly → different hash → different ID
• Prevents duplicate IDs in multi-branch, multi-agent workflows
```

### 3. Git Integration - Portability Layer

```
WORKFLOW: Write → Dolt → Export → Git → Push
═════════════════════════════════════════════

1. Agent runs: bd create "Fix bug" -p 1
   │
   ├─► Dolt writes to SQL database
   │   └─► Auto-commits to Dolt history
   │
   ├─► pre-commit HOOK triggers
   │   └─► Exports Dolt tables to .beads/issues.jsonl
   │
   ├─► git add .beads/issues.jsonl
   │
   └─► git commit -m "Fix bug (bd-a1b2)"
       │
       └─► git push


WORKFLOW: Pull → Import → Dolt
═══════════════════════════════

1. git pull --rebase
   │
   └─► post-merge HOOK triggers
       │
       ├─► Reads .beads/issues.jsonl
       │
       └─► bd import (updates Dolt from JSONL)
           │
           └─► Dolt merges using cell-level 3-way merge
               └─► Resolves conflicts at cell level (rare!)
```

---

## Multi-Agent Merge Example

```
SCENARIO: Two agents working simultaneously
═════════════════════════════════════════════

AGENT A (main branch)          AGENT B (feature branch)
├─ Creates bd-x1y2             ├─ Creates bd-x1y2
│  (same content hash!)        │  (same content hash!)
│                              │
└─ Commits to Dolt             └─ Commits to Dolt
   │                               │
   └─ Exports to JSONL             └─ Exports to JSONL
      │                               │
      └─ git push (origin/main)       └─ git push (origin/feature)
         ✓ Success                       ✓ Success


MERGE HAPPENS:
──────────────

1. Both have bd-x1y2 with IDENTICAL HASH
   → Git recognizes it as the SAME logical issue
   → No merge conflict on the ID itself!

2. If content differs (e.g., Agent A updates status):
   → Dolt cell-level merge detects the difference
   → Merges at cell granularity (not whole-file)
   → 3-way merge resolves automatically
   → Conflict only if BOTH agents edit same cell differently

RESULT:
───────
✓ No file-level conflicts
✓ No ID collisions
✓ Smart cell-level merging
✓ Full audit trail in Dolt
```

---

## Data Flow Diagram

```
┌─────────────────┐
│  Beads CLI      │
│  (bd command)   │
└────────┬────────┘
         │
    ┌────▼─────────────────────────┐
    │  Hash ID Generation           │
    │  (deterministic content hash) │
    └────┬─────────────────────────┘
         │
    ┌────▼─────────────────────────┐
    │  Dolt Database                │
    │  (SQL tables)                 │
    │  - Auto-commits to Dolt       │
    │  - Version control            │
    │  - Audit trail                │
    └────┬─────────────────────────┘
         │
    ┌────▼──────────────────────────┐
    │  Git Hooks (pre-commit)        │
    │  Export Dolt → .beads/issues.jsonl
    └────┬─────────────────────────┘
         │
    ┌────▼──────────────────────────┐
    │  Git Commit & Push             │
    │  - JSONL is portable format    │
    │  - Works offline with git      │
    │  - Can merge/rebase normally   │
    └────┬─────────────────────────┘
         │
    ┌────▼──────────────────────────┐
    │  Remote Repository             │
    │  (GitHub, GitLab, etc.)        │
    └────┬─────────────────────────┘
         │
    ┌────▼──────────────────────────┐
    │  Pull (git pull --rebase)      │
    └────┬─────────────────────────┘
         │
    ┌────▼──────────────────────────┐
    │  Git Hooks (post-merge)        │
    │  Import .beads/issues.jsonl    │
    │  → Dolt (smart merge)          │
    └────┬─────────────────────────┘
         │
    ┌────▼──────────────────────────┐
    │  Dolt Updated Locally          │
    │  Ready for next operations     │
    └────────────────────────────────┘
```

---

## Key Benefits

| Component | Role | Benefit |
|-----------|------|---------|
| **Dolt** | Primary database | Version control, cell-level merge, audit trail, native branching |
| **Hash-based IDs** | Identifier scheme | Zero collision probability, content-addressed, auto-deduplication |
| **Git + JSONL** | Portability layer | Works offline, standard git workflows, human-readable fallback |
| **Git Hooks** | Sync mechanism | Auto-export on commit, auto-import on merge, transparent to user |

**Result:** Agents can work in parallel on different branches, merge safely, and never lose data or get merge conflicts on task IDs. 🚀

---

## Quick Reference: How Components Interact

### During a Write Operation
1. **User/Agent** runs `bd create "Task"` or `bd update <id>`
2. **Beads CLI** generates deterministic hash-based ID
3. **Dolt** writes to SQL database and auto-commits
4. **Git hook (pre-commit)** exports Dolt tables to `.beads/issues.jsonl`
5. **Git** commits and pushes the JSONL file

### During a Merge/Pull
1. **Git** pulls changes and updated `.beads/issues.jsonl`
2. **Git hook (post-merge)** triggers
3. **Beads** imports JSONL back into Dolt
4. **Dolt** performs cell-level 3-way merge
5. **Local Dolt** is updated with merged data
6. **Next bd command** works with merged state

### Why This Works
- **Dolt** = structured, queryable, mergeable database
- **Hash IDs** = deterministic, collision-free identifiers
- **Git + JSONL** = standard git workflows + human-readable format
- **Hooks** = automatic sync, transparent to users
- **Result** = distributed task tracking without conflicts ✨
