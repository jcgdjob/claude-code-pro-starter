# Development Principles
Last updated: YYYY-MM-DD

These are not generic best practices. They are derived from real decisions, pushbacks,
and design choices made during development on this project. Review and update them as
the codebase and team evolve.

---

## 1. Roles see different things. Don't mix them.
Before building any UI or API, ask: *who is the actor here, and what is their scope?*
Exposing data at the wrong level of abstraction causes bugs that are conceptually 
wrong before any code is written.

## 2. The backend owns business rules. The frontend triggers them.
Status transitions, validation, promotion logic — these belong in the backend. The
frontend says "this happened"; the backend decides "what that means."

## 3. Ask "who owns this?" before writing a single line.
Getting ownership right means the code ends up in the right place the first time.
Before implementing: decide which layer (entity / service / controller / frontend) is
responsible for this behaviour.

## 4. The trigger point matters as much as the action.
A correct action at the wrong moment is still a bug. "Set status = X" is incomplete.
*When*, by *whom*, and in response to *what event* is the real question.

## 5. Let helpers be unconditional. Don't pre-check what the helper already checks.
If a helper function has its own guard, always call it — don't add an outer check that
duplicates the inner one. Duplication creates a maintenance gap.

## 6. One place for each piece of truth.
Duplication looks harmless until a bug only gets fixed in one copy. Tracking number,
status, business rules — each should have one canonical home.

## 7. Verify the guard cases, even when they feel unlikely.
The "unlikely" case is exactly where production incidents come from. Before shipping:
enumerate the states that *shouldn't* be reachable and confirm they're actually blocked.

## 8. Understand before accepting a proposal.
Every proposal has assumptions. Surfacing them before coding prevents building the
right thing on a wrong premise. "Tell me more first" is discipline, not skepticism.

## 9. Test each fix before stacking the next one.
Verify each layer closes before opening the next. Stacked fixes make root causes
invisible.

## 10. The KB is an investment, not overhead.
Documenting gotchas, decision rationale, and failure modes in the KB means the next
session doesn't rediscover what this session learned. The cost is 10 minutes. The
saving is an hour of debugging.

## 11. Think from the real user first, implementation second.
Design the experience first, then figure out which data model or status field backs it.
The user doesn't know what your internal entities are called.

## 12. A working fix that's architecturally wrong is still wrong.
A workaround and a correct fix can both "work." Only one is correct. When you have
time to do it right, don't ship the workaround and tell yourself you'll clean it up.

## 13. Anchor on the symptom before tracing the code.
Identify the concrete action implied by the symptom (a delete, a write, a missing
read) and grep for that action first. Speculative data-flow tracing before anchoring
on the concrete action wastes time and burns context.
Symptom → implied action → grep that action.

## 14. When a flag is removed, audit every caller for missing guards.
Removing a boolean flag makes every branch that depended on it either always-true or
always-false. The distinction the flag expressed must be re-expressed somewhere.
Use `git log -S 'old_flag_name' -- src/` to find all call sites and verify each one.
Missing guards are silent; they only surface in production edge cases.

## 15. Never silently skip data that affects accuracy.
A `continue` or early return that bypasses is not a safe default — it is a hidden bug. 
Silent skips mean the system appears to succeed while the underlying data drifts.
If skipping a row would leave the database in a state that is incorrect from a
business perspective, throw — never skip.

**Corollary — block at the write boundary, not just at read time.**
Catching a data gap at read time is a last resort. The right fix is to make it
impossible to write incomplete data in the first place. Belt and braces: one guard
at write (reject invalid input early), one at read (throw if invariant is violated).

## 16. Instrument before the third fix attempt.
If attempt 1 fails, re-read the execution path and check the assumption.
If attempt 2 also fails, **stop — add instrumentation first**:
- Backend: add `_debug` fields to the JSON response, or write to logs
- Frontend: dump live state directly in render — faster than console
- DB: query the affected rows directly to confirm what was actually written

Attempt 3 is only made after seeing real runtime values. Reasoning about code without
live data after two misses compounds incorrect assumptions.

## 17. Symptom → implied action → grep that action.
When something moved, was deleted, or changed unexpectedly, grep for the function that
would cause that — `remove(`, `delete(`, `setStatus(` — before tracing data flow.
There will be few results. The bug is usually right there.
