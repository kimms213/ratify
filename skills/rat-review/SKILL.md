---
name: rat-review
description: "Use for independent, read-only code review of a change, a module, or an entire codebase. Find correctness and structural problems even when tests pass."
---

# Independent code review

Keep the repository unchanged. Use one fresh reviewer without prior conversation. If the user names a reviewer, route both requests to that reviewer. If you are the assigned reviewer, answer only the current request yourself.

For a manual handoff, give the user only the next request to relay and wait for the reply. Keep review pending until the findings return.

## 1. Establish expectations

Share only the scope and relevant design or documented guarantees.

> Before reading code, briefly outline the minimum state and decisions needed, who should own them, and what must hold through failure and recovery. Flag unknowns where documentation is missing.

## 2. Trace the implementation

Wait for the reply. Give the same reviewer the scoped code, tests, and verification evidence. Include the applicable scope instruction.

- **Change.** Read the full change and trace effects through callers, dependencies, and checks. Keep findings relevant to the change.
- **Module or whole repository.** Review the current code even with an empty diff. Map entry points, state owners, and dependencies. Follow each behavior across boundaries, starting with costly or hard-to-detect failures. Track coverage.

> Reconsider your initial model as you read. Distinguish established guarantees from assumptions.
>
> **Correctness.** Find reachable inputs or event sequences that break a guarantee. Show expected and actual outcomes and why checks miss the difference.
>
> **Structure.** If one policy changes, which places must change together? Look for repeated product decisions, state kept in sync, redundant paths, and avoidable dependencies. Preserve independent test calculations. Show what could be removed and which cost would disappear. Try to break the simpler alternative before recommending it.
>
> Cite file and line for each finding. Identify unexamined paths.

## Report and stop

Verify findings against the code. Group by cause, highest impact first. Include evidence and consequences. Report duplicate policy decisions even when outputs agree. Drop unsupported claims, style preferences, and speculative requirements.

Say if you found no substantiated issue. Name the paths examined, coverage gaps, and where to resume. Disclose any skipped stage. Never count self-review as independent. Return findings to the caller without applying fixes.
