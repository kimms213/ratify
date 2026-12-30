---
name: rat-review
description: "Use for independent, read-only code review of a change, a module, or an entire codebase. Find correctness and structural problems even when tests pass."
---

# Independent code review

Keep the repository unchanged. Use read-only access where available. If assigned or starting a fresh standalone review, handle it and follow-ups yourself. Otherwise coordinate with a fresh reviewer who has no prior conversation or implementation context. Honor a user-designated reviewer.

For manual handoff, give the user the next request and wait. If independent review is unavailable, report it as pending.

## 1. Derive expectations

From the user's goal and original agreements alone, derive invariants, minimum state, and decision owners. Challenge the rules themselves. Predict what must change or stay fixed across combinations of inputs, prior states, and event orders, including failure and recovery. Flag gaps.

## 2. Trace the code

Record the first answer before opening code, tests, or verification evidence. Coordinators wait for that answer before sharing the exact revision or working changes and evidence. Resume the same reviewer when possible. Otherwise give a fresh reviewer the original materials and first answer verbatim.

- **Change.** Read the full diff and trace affected callers, dependencies, and checks. Stay in scope.
- **Module or repository.** Review current code even with an empty diff. Map entry points, state, and dependencies. Trace costly or hard-to-detect failures across boundaries first.

Where conditions interact, trace a risky combination the checks might miss. Could every path agree yet violate an invariant? Show expected and actual effects. Read one caller in isolation. Could copying its example compile yet break a guarantee elsewhere?

Report duplicated decisions even when outputs agree. Before sharing logic, look for cases that must differ. Keep expectations independent. Flag retained cases or fixtures that add no distinct coverage.

Check existing code and library guarantees. Challenge redundant work, synchronized state, and dependencies. Try to break the simpler alternative.

## Report and stop

Verify findings against code. Group by cause, highest impact first. Cite file and line, evidence, and consequence. Drop speculation and style preferences. Say when no issue is substantiated.

Identify the version, reviewer, paths examined, skipped stages, gaps, and where to resume. Return findings without applying fixes.
