---
name: rat-review
description: "Use for independent, read-only code review of a change, a module, or an entire codebase. Find correctness and structural problems even when tests pass."
---

# Independent code review

Keep the repository unchanged. Use read-only access where available. If assigned to review, answer the current request yourself, including focused follow-ups. A fresh standalone session can review directly. Otherwise coordinate with a fresh reviewer who has no prior conversation or implementation context. Honor a user-designated reviewer.

For a manual handoff, give the user the next request and wait. If independent review is unavailable, report it as pending.

## 1. Derive expectations

Start with only the scope and original agreements, issues, or public contracts. Before reading code or test results, identify the minimum state and decisions needed, their owners, and what must survive failure and recovery. Flag gaps in the documentation. Leave the implementer's interpretation out.

## 2. Trace the code

Record the first answer before opening the code, tests, and verification evidence. When coordinating, wait for that answer before sharing the exact revision or working changes and evidence. Resume the same reviewer if possible. Otherwise send a fresh reviewer the original materials and the first answer verbatim.

- **Change.** Read the full diff and trace affected paths through callers, dependencies, and checks. Keep findings in scope.
- **Module or repository.** Review current code even with an empty diff. Map entry points, state, and dependencies. Trace behaviors across boundaries, starting with costly or hard-to-detect errors.

Reconsider assumptions as you read. Find reachable inputs or event sequences that break guarantees. Show expected and actual outcomes and why the checks miss the difference.

If a policy changed, which places would have to change together? Report repeated product decisions even when outputs agree. Preserve independent test calculations. Challenge synchronized state, redundant paths, and dependencies. Show what a simpler alternative removes and try to break it before recommending it.

## Report and stop

Verify findings against the code. Group by cause, highest impact first. Cite file and line, evidence, and consequence. Drop speculation and style preferences. Say when no issue is substantiated.

Identify the reviewed version, who reviewed it, paths examined, skipped stages, and remaining gaps. Indicate where to resume. Return findings without applying fixes.
