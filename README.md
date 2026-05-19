# KB + Claude Code — Developer Guide

A lightweight knowledge base system that lets Claude Code work effectively on your
codebase across sessions, without re-reading source files from scratch every time.

The idea came from the organization structure. CEO has the direction (route to the 
departments) and each department head manage (route to the features) their teams 
(sub folder) and staffs (features).

---

## The problem it solves

Claude Code has a context window. On a large codebase, re-reading source files to
reconstruct "what is this system and how does it work" eats that window before any
real work starts. It also means every session rediscovers the same gotchas, the same
non-obvious behaviour, the same bugs that were already fixed.

This KB is a curated, human-maintained index of what Claude needs to know — not
architecture diagrams or auto-generated docs, but the things that are easy to miss:
entity relationships, non-obvious field semantics, known edge cases, past bugs and
their fixes.

---

## How it works

Three layers:

```
CLAUDE.md            ← entry point: keyword → dept routing, debugging discipline
PRINCIPLES.md        ← team's engineering instincts (grows over time)
kb/
  KB_RULES.md        ← rules for how the KB is structured and maintained
  KNOWN-ISSUES.md    ← cross-project bug tracker (open + done)
  {dept}/
    README.md        ← keyword → staff file routing for this dept
    {team}/
      README.md      ← keyword → staff file routing for this team (optional layer)
      {feature}.md   ← the actual knowledge: entities, controllers, services, gotchas
```

When you give Claude a task, it reads `CLAUDE.md` first, finds the right dept from
the keyword table, reads the staff file, and starts working with full context — no
source file archaeology.

---

## What goes in a staff file

Each staff file covers one feature domain (e.g. `shipment.md`, `sales-order.md`).
It contains:

- **Entities** — DB table name, file path, key fields and constraints
- **Controllers** — which endpoint does what, approximate line numbers
- **Services** — what each service does, when it's called
- **Frontend** — relevant components and where they live
- **Gotchas** — the non-obvious stuff: hidden invariants, known bugs, surprising
  behaviour, past incidents

The gotchas section is the most valuable part. It encodes institutional knowledge
that isn't derivable from reading the code — the "why" behind unusual patterns, the
edge cases that burned you before, the things that look safe but aren't.

---

## What does NOT go in the KB

- Code that can be read directly (logic, algorithms, implementations)
- Git history — `git log` is authoritative
- Things already obvious from naming or framework conventions
- Auto-generated content

If removing a KB entry wouldn't make Claude worse at the task, it doesn't belong.

---

## Setting it up for a new project

1. **Copy this folder** into your project root
2. **Fill in `CLAUDE.md`**: project name, stack, keyword→dept table, dev commands,
   common symptoms
3. **Rename `example-dept/`** to match your first domain area (e.g. `orders/`,
   `inventory/`, `auth/`)
4. **Write your first staff files** — one per feature domain. Start with the areas
   you touch most often or that have the most hidden complexity
5. **Add to `PRINCIPLES.md`** as real decisions get made (see below)
6. **Delete this README** once you're set up — or keep it for onboarding new devs

The initial staff file pass takes a few hours. After that, Claude maintains them
incrementally as you work.

---

## PRINCIPLES.md — how to use it

`PRINCIPLES.md` starts with 17 generic principles derived from real project decisions.
Over time, add your own at the bottom — each one should describe a real decision made
on your project, with the concrete incident or reasoning behind it.

Example:
```
## 18. Never auto-create records during a read path.
The `/api/orders` list endpoint used to create a draft shipment on every load
if none existed — caused phantom shipments for CS staff browsing orders.
Read endpoints must never write.
```

Principles that have a story behind them stick. Generic best-practice statements
don't. The goal is a document that reads like team memory, not a style guide.

---

## Keeping the KB current

The KB degrades if it's not maintained. The rules:

- **After any dev task**: update `Last updated` on every staff file you touched
- **New gotcha found**: add it immediately — the next session will benefit
- **Bug fixed**: move it from `KNOWN-ISSUES.md` open → done (keep the history)
- **Staff file exceeds ~80 lines**: split it into sub-files by team or sub-feature
- **Source file changed since `Last updated`**: re-read the relevant section before
  trusting the KB entry

Claude is instructed to do all of this automatically. You just need to make sure it
isn't skipped under time pressure.

---

## The `.claude/settings.json` file

The included settings file has a `deny` list that blocks Claude from reading
sensitive files (`.env`, private keys, credentials, SSH config). Keep this — it's a
safety net for when you're working fast.

The `allow` list is intentionally empty. It fills up automatically as you approve
specific Bash commands during your sessions. These accumulated approvals reduce
permission prompts over time without pre-granting broad access.

---

## Daily workflow

A typical session looks like:

1. You describe a task
2. Claude reads `CLAUDE.md` → finds the relevant dept → reads the staff file
3. Claude checks `git log` on the relevant source files since the staff file's
   `Last updated` date — if the code changed, it updates the staff file first
4. Claude does the work
5. At the end, Claude updates the touched staff files with new findings,
   bumps `Last updated`, and adds any new gotchas

You don't need to tell Claude to do steps 2–5 — they're encoded in `CLAUDE.md` and
`KB_RULES.md`. As long as those files are in place, the system runs itself.

---

## Tips from practice

**Start small.** One staff file for the area you work in most is more valuable than
ten thin files covering everything. Depth beats breadth.

**Write gotchas immediately.** The moment after you fix a bug is the only moment
you fully understand why it happened. Add the gotcha then, not later.

**The KB is for Claude, not for humans.** Human-readable docs are great, but they
serve a different purpose. KB staff files are optimised for Claude's navigation
pattern: keyword match → targeted read → start working. Prose introductions and
architectural overviews slow this down. Tables and bullet points are faster.

**Trust the git log for history.** The KB doesn't need to say "this was changed in
PR #123 by Alice on March 5th." That's what `git log` is for. The KB only needs the
*implication* — the gotcha, the constraint, the thing to watch out for.

**PRINCIPLES.md compounds.** Each principle added is a decision that never needs to
be re-litigated. After six months, it becomes the clearest description of how your
team thinks about the codebase — more useful for onboarding than any architecture doc.
