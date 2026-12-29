---
name: rat-review
description: "Use for independent, read-only code review of a change, a module, or an entire codebase. Find correctness and structural problems even when tests pass."
---

# Independent code review

Keep the repository unchanged. Use read-only access where available. If assigned or starting a fresh standalone review, handle it and follow-ups yourself. Otherwise coordinate with a fresh reviewer who has no prior conversation or implementation context. Honor a user-designated reviewer.

For manual handoff, give the user the next request and wait. If independent review is unavailable, report it as pending.

## 1. Derive expectations

Start with only the scope and original agreements, issues, or public contracts. Before seeing code or results, identify the minimum state and decisions, their owners, and what must survive failure and recovery. Flag gaps. Leave out the implementer's interpretation.

## 2. Trace the code

Record the first answer before opening code, tests, or verification evidence. Coordinators wait for that answer before sharing the exact revision or working changes and evidence. Resume the same reviewer when possible. Otherwise give a fresh reviewer the original materials and first answer verbatim.

- **Change.** Read the full diff and trace affected callers, dependencies, and checks. Stay in scope.
- **Module or repository.** Review current code even with an empty diff. Map entry points, state, and dependencies. Trace costly or hard-to-detect failures across boundaries first.

Read one caller in isolation. Could copying the nearest example compile yet break a guarantee elsewhere? Trace reachable failures. Show expected and actual outcomes and why checks miss the difference.

What must change together? Report duplicated decisions even when outputs agree. Before recommending shared logic, look for a case where similar operations must differ. Keep test expectations independent.

What do existing code and libraries already guarantee? Challenge redundant work, synchronized state, and dependencies. Show what can be removed and try to break the simpler alternative.

## Report and stop

Verify findings against code. Group by cause, highest impact first. Cite file and line, evidence, and consequence. Drop speculation and style preferences. Say when no issue is substantiated.

Identify the version, reviewer, paths examined, skipped stages, gaps, and where to resume. Return findings without applying fixes.
