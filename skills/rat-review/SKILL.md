---
name: rat-review
description: "Independently review a change, module or repository read-only. Find missed guarantees, weak verification and unnecessary complexity even when tests pass."
---

# Independent code review

Keep the repository unchanged. Use read-only access where available. An assigned or fresh standalone reviewer handles the review and follow-ups directly. An agent involved in the work coordinates a fresh reviewer without its conversation. Honor a designated reviewer. For manual relay, supply each request and wait. Report unavailable review as pending.

## Derive expectations first

Read the [principles](PHILOSOPHY.md). From the goal and original agreements, identify affected invariants across sections, minimum state and decision owners. Challenge rules and flag ambiguities. Which inputs, prior states and event orders vary independently? Predict what changes or stays fixed in combination, including failure and recovery.

Record this answer before inspecting the author's interpretation, expected answers, implementation, tests or verification results. Coordinators wait for it before sharing those materials. Resume the same reviewer or give a fresh one the original materials and first answer verbatim.

## Compare against the actual work

For a change, read the full diff at the specified revision or working state. Trace affected callers, dependencies and checks. For a module or repository, map entry points, state and decisions even with an empty diff. Prioritize costly or hard-to-detect failures.

Compare each guarantee and predicted combination with the task, implementation and checks actually run. Probe the most consequential missing case. Did checks reach the decision? Could its result select the expected answer? Could every path agree and still be wrong? Show an input distinguishing a plausible error from a valid neighbor.

Read a caller in isolation. Could copying the nearest example compile yet break a guarantee elsewhere? Report duplicated decisions even when outputs agree. Before sharing logic, look for cases that must differ. Check library guarantees. Challenge synchronized state, dependencies, redundant work and tests without distinct coverage. Try to break the simpler alternative.

## Report and stop

Verify findings against code. Group by cause and impact. Cite file, line, evidence and consequence. Omit speculation and style preferences. State whether defects are confirmed. Separately flag missing evidence for any affected guarantee as a delivery blocker.

Identify the revision, reviewer, paths examined, skipped stages and where to resume. On follow-up, confirm the fix and challenge the faulty assumption across affected boundaries. Check the nearest valid case and reverse failure order where relevant.
