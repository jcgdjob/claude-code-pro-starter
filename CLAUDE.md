# CLAUDE.md — Project CEO

## Developer principles
Read `PRINCIPLES.md` before starting any non-trivial task.

## What is this system?

**[project-name]** is a [brief one-liner: stack + domain].

**Stack:** [e.g. PHP 8.2, Symfony 6, Doctrine ORM, MariaDB, React]

---

## How to navigate the KB

1. Match your task to a keyword below → follow the path to the dept README
2. Dept README has a keyword table → points to the staff file
3. Staff file has entity paths, controller methods, gotchas
4. **Before dev starts** → check `git log` / `git diff` on related source files since the staff file's `Last updated` date; if anything changed, update the staff file first
5. After any change → update `Last updated` + keywords **only in the staff files you actually touched** (do not update unrelated KB files)

**Rules file:** `kb/KB_RULES.md`

---

## Keyword → Dept routing

| Keywords | Dept | Path |
|----------|------|------|
| [keyword, keyword] | [Dept Name] | `kb/[dept]/README.md` |
| [keyword, keyword] | [Dept Name] | `kb/[dept]/README.md` |

---

## Debugging discipline

### Before touching any code
1. `git log --oneline -10 <file>` — check what changed recently; most regressions are in the last 1-2 commits
2. Read the **full function**, not just the target line — adjacent code often invalidates the assumption
3. For multi-layer bugs (backend + frontend + DB): trace the full data path on paper first — trigger → API → DB → response → render
4. State the hypothesis and the evidence for it before writing a single line

### The instrumentation rule
- Attempt 1 fails → re-read the execution path, check if the assumption holds
- Attempt 2 fails → **stop guessing, add instrumentation first**:
  - Backend: add `_debug` fields to the JSON response, or write to logs
  - Frontend: dump state directly in render — faster than console, shows live state
  - DB: query the affected rows directly to confirm what was actually written
- Attempt 3 is only made after seeing real runtime values, never based on reasoning alone

### Verify at the layer you changed
- Changed a DB query? Check the query output, not the end-user UI
- Changed backend logic? Check the API response JSON before looking at the frontend
- Changed frontend state? Confirm state values before checking rendered output
- Skipping layers causes fixes that look right but break a different layer

### Common symptoms → where to look first

| Symptom | Check first |
|---------|-------------|
| [symptom] | [file / method / field] |

### Log locations
- App: `var/log/dev.log` (dev env)

---

## Dev commands

```bash
# Backend
[your install / cache / migration commands]

# Frontend
[your build commands]
```
