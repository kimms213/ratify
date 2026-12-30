---
name: rat-implement
description: "Use to implement agreed behavior, fix regressions, simplify code, or verify locally. Coordinate independent review of logic and structure and report evidence for the final change."
---

# Implement

For verification alone, [check locally](references/verify.md) without edits. For mechanical edits that preserve behavior, logic, and ownership, run relevant checks, report, and stop.

The original agent resumes after each handoff. If direct invocation is unavailable, follow the installed `SKILL.md`. If independent design or code review is unavailable, explain the risk and pause affected work unless the user explicitly waives that review. Mark skipped stages **not independently reviewed**. Self-review never counts.

## Before changing logic

Trace callers, decisions, and effects against agreed invariants. Plan [local checks](references/verify.md) for interacting conditions before coding. Use `rat-design` only for new, changed, or unsettled guarantees. Resume after agreement and independent design review or explicit review waiver.

## Build the real path

Assume the next agent opens one file and copies the nearest example. Structure the code so the shortest path that compiles also satisfies the project's guarantees. Remove invalid paths and misleading examples first. Use types or access boundaries next, then executable checks. Document judgment calls last.

Check existing code and library guarantees before writing custom logic. Prefer proven APIs and reuse valid results. Give each decision one owner. Share logic only when the same rule governs both cases.

Justify added state, branches, dependencies, or abstractions with a counterexample, measured bottleneck, or greater cost avoided. Flag unexpected complexity early with its cause, tradeoffs, and recommendation. Decide within scope. Ask about new or conflicting rules. Get consent before weakening guarantees.

Check as you go. If an invariant breaks, withhold affected results. Continue only isolated work.

## Finish against the final code

Remove obsolete paths and redundant work. When unsure, test the removal in isolation against the boundary at risk.

- **Behavior.** Run the checks through the real user path. For core logic, show they catch a plausible error.
- **Structure.** For behavior, logic, or ownership changes, automatically invoke `rat-review` on the change and affected paths. Fix confirmed causes in scope.

Rerun affected checks and return changed decisions or boundaries to the reviewer. Leave work open for missing checks or decisions. Report behavior, owners, commands, results, findings, fixes, gaps, the exact revision or working changes, and where to resume.
