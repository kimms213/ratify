---
name: rat-implement
description: "Use to implement agreed behavior, fix regressions, simplify code, or verify locally. Coordinate independent review of logic and structure and report evidence for the final change."
---

# Implement

For verification alone, [check locally](references/verify.md) and leave the repository unchanged. For mechanical edits that preserve behavior, logic, and ownership, run the relevant checks and stop after reporting.

The agent handling the original request owns the scope and resumes after each skill returns. If the host cannot invoke a skill, follow its installed `SKILL.md` directly.

If independent design or code review is unavailable, explain the risk. Unless the user has explicitly agreed to skip that review, pause affected work and ask whether to proceed. Report any skipped stage as **not independently reviewed**. Self-review never counts.

## Before changing logic

Trace one behavior through its callers, decisions, and effects. Identify what changes and what must stay true. Reuse valid cases and review evidence. For new, changed, or unsettled guarantees, use `rat-design` to close only the gaps. Resume affected work once the answers are settled and independent design review is complete or explicitly waived.

## Build the real path

Give each decision one owner. Change as much as needed within scope, remove superseded paths, and check results as you go. If an invariant breaks, withhold affected results. Continue only work you can isolate.

Raise unexpected complexity early. Show which requirement causes it, what the simpler option would cost, and your recommendation. Decide within existing agreements. Ask about conflicting or genuinely new rules and get consent before weakening a guarantee.

## Finish against the final code

- **Behavior.** Run the [local checks](references/verify.md) on the real user path. For core logic, demonstrate that the checks catch a plausible wrong result.
- **Structure.** When behavior, logic, or ownership changes, automatically invoke `rat-review` on the change and affected paths. Fix confirmed causes in scope, including repeated policy decisions even when outputs agree.

Rerun checks affected by each fix. Return changed decisions or boundaries to the reviewer. Reuse unaffected evidence. Leave affected work open if required checks or decisions are missing.

Report the behavior, decision owners, commands and results, review findings and fixes, and any remaining gaps. For handoff, identify the exact revision or working changes and where to resume.
