---
name: rat-implement
description: "Prepare an implementation issue, resume agreed work, fix or simplify code, or verify locally. Coordinate checks, independent review and authorized delivery."
---

# Carry an agreement through delivery

Own the transitions the user requested, including combined design and implementation. Honor narrower requests. Verification alone uses [local checks](references/verify.md) without edits or tracker updates. A purely mechanical edit preserving behavior, logic and ownership needs only targeted checks and a report.

## Prepare or resume

Read the [principles](PHILOSOPHY.md) and any project guide. Reconcile the current agreement, cases and dependency order with the actual working tree, base, issue and PR where available. Reuse existing work. When asked for the next task, choose the first unblocked observable outcome. If a prerequisite PR is open, resolve it before starting dependent work.

Trace callers, decisions and effects across boundaries. Scan the authoritative invariants across sections. Check each affected guarantee against the task and its cases. If the agreement changed, revisit affected tasks, checks and prior approvals. Before coding, call `rat-design` for new or unsettled guarantees and changed guarantees awaiting review. Resume after agreement and independent design review or explicit waiver.

**In each issue body**, quote each affected invariant, cite its section and pair it with a distinguishing input and expected effect. Give a joint case for interacting guarantees, especially across prior state, partial failure and recovery. Include scope, exclusions, primary risk and checks. Distinguish the agreement revision from the integration base. Check recipient access and flag missing inputs or unresolved rules. Stop after a draft-only request. Small local fixes need no new tracker.

## Implement and verify

Plan [local checks](references/verify.md) before coding. Reproduce the defect when possible. Follow one real path through its public effects. Give each decision one owner. Make the nearest example safe to copy. Prefer existing guarantees and proven libraries. Remove misleading paths, restrict access and check as you go. Withhold affected results on invariant failure.

Before review, challenge added state, branches, dependencies, repeated work and tests. Try removing doubtful complexity in isolation against the guarantee at risk. Keep only what earns its cost. Raise unexpected complexity early with evidence and a simpler alternative.

## Review and finish

Run the affected checks. For changes to behavior, logic or ownership, invoke `rat-review` automatically. Give a fresh reviewer the goal and authoritative agreements first. Wait for independent expectations before sharing the draft's answers, diff and evidence. Fix confirmed causes, rerun affected checks and return changed boundaries or decisions for recheck.

The original agent resumes after each handoff. If direct invocation is unavailable, follow the installed skill. Self-review never counts. Missing required independent review pauses affected work unless the user explicitly waives it. Mark waived stages **not independently reviewed**.

Match each affected invariant and interaction to the final implementation and observed evidence. Verify the change, PR head and target against the reviewed and tested state. If any moved, inspect the difference, rerun affected checks and resubmit changes in behavior, logic or ownership for independent review. Withhold delivery for missing evidence, decisions or required review.

Report the revision or working changes, commands, results, fixes, gaps and next dependency in the existing handoff. Keep issue and PR status current within authorization. When authorized, publish and merge, confirm integration on the target branch and resume from that base. Continue through authorized transitions without asking again.
