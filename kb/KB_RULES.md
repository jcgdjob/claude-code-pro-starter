# KB Rules

## File structure

- `CLAUDE.md` — CEO: keyword → dept routing only, no implementation details
- `kb/{dept}/README.md` — Dept head: keyword table → team/staff file paths
- `kb/{dept}/{team}/README.md` — Team lead: brief keyword table for its staff files
- `kb/{dept}/{team}/{feature}.md` — Staff: full domain knowledge for one feature

## Staff file format

Every staff file must contain:

```markdown
# [Feature Name]
Last updated: YYYY-MM-DD
Keywords: comma, separated, trigger, words
Related: path/to/other-staff.md, path/to/another.md

## Overview
One paragraph max.

## Entities
| Entity | File | Notes |
|--------|------|-------|
| TableName | src/Entity/Foo.php | key fields / gotchas |

## Controllers
| Action | File | Method / Line | Notes |
|--------|------|---------------|-------|
| List | src/Controller/FooController.php | index() ~L122 | |

## Services
| Service | File | Purpose |
|---------|------|---------|

## Frontend
| Component | Path | Notes |
|-----------|------|-------|

## Gotchas
- Non-obvious behavior, constraints, known bugs
```

## Update rules

- After **any dev task**: update `Last updated` on all touched staff files
- New keyword discovered → add to `Keywords`
- New code relation found → add to Entities / Controllers / Services
- New gotcha found → add to Gotchas
- If a staff file exceeds **~80 lines** → split into sub-team files
- Dept/team README keyword tables must stay in sync with staff files

## Navigation rules (for Claude)

1. Read `CLAUDE.md` → identify dept from keyword table
2. Read dept `README.md` → match keyword → staff file path
3. Read staff file → also load files listed under `Related:`
4. Do the work
5. Update all touched staff files with new timestamp, keywords, code refs
