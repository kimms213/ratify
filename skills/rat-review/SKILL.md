---
name: rat-review
description: "Independently review a change, module or repository read-only. Find missed guarantees, weak verification and unnecessary complexity even when tests pass."
---

# Independent code review

Keep the repository unchanged. Use read-only access where available. An assigned or fresh standalone reviewer handles the review and follow-ups directly. An agent involved in the work coordinates a fresh reviewer without its conversation. Honor a designated reviewer. For manual relay, supply each request and wait. Report unavailable review as pending.

## Derive expectations first

Read the [principles](PHILOSOPHY.md). From the user's goal and original agreements, identify affected invariants across sections, minimum state and decision owners. Challenge the rules. Predict what should change or stay fixed across relevant inputs, prior states, failures and recovery. Flag ambiguities.

Record this answer before inspecting the author's interpretation, expected answers, implementation, tests or verification results. Coordinators wait for it before sharing those materials. Resume the same reviewer or give a fresh one the original materials and first answer verbatim.

## Compare against the actual work

For a change, read the full diff at the specified revision or working state. Trace affected callers, dependencies and checks. For a module or repository, map entry points, state and decisions even with an empty diff. Prioritize costly or hard-to-detect failures.

Compare your independently identified guarantees with the task, implementation and evidence. Look for missing or stale coverage. Trace a risky combination. Could the result itself select the expected answer? Could every path agree and still be wrong? Show an input that distinguishes a plausible error from a valid neighbor. Check whether the reported evidence actually exercises that path.

Read a caller in isolation. Could copying the nearest example compile yet break a guarantee elsewhere? Report duplicated decisions even when outputs agree. Before sharing logic, look for cases that must differ. Check library guarantees. Challenge synchronized state, dependencies, redundant work and tests without distinct coverage. Try to break the simpler alternative.

## Report and stop

Verify findings against the code. Group by cause and impact. Cite file, line, evidence and consequence. Separate substantiated defects from gaps or unverified behavior. Omit speculation and style preferences. Say when no issue is substantiated.

Identify the revision, reviewer, paths examined, skipped stages and where to resume. Return findings without applying fixes. On follow-up, confirm the fix and recheck affected decisions and boundaries.
