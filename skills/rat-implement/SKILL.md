---
name: rat-implement
description: "Use to implement agreed features, change behavior, fix regressions, simplify code, or verify locally. Take substantial changes through independent review and report the evidence."
---

# Implement

For minor edits, run only relevant checks. For verification alone, [check locally](references/verify.md) without changing the repository. For substantial changes, use the design, plan, acceptance criteria, and prepared cases to identify **one independently verifiable behavior** and its exclusions.

## During implementation

- The main agent owns scope and integration. When delegating, keep coupled code with one implementer. Build the real user path in small increments and repeat [local checks](references/verify.md) without waiting for approval at each step.
- Give each fact and decision one owner. Remove invalid paths or block them with types and access controls. Justify new state or abstractions with measurements or a case that breaks the simpler design.
- The main agent assesses recurrence risk whenever implementation, verification, review, or user feedback reveals a problem. Apply [corrective action](references/correct.md) even on the first occurrence for structural flaws, likely repeats, and costly or hard-to-detect errors.
- Within scope, make changes of any size when you can verify the agreed guarantees still hold. Remove superseded paths.
- Reopen agreements only with new evidence. For conflicting policies or missing rules, show where outcomes diverge and recommend a choice. Flag unexpected complexity early with alternatives and their effects on guarantees. Get agreement before weakening a guarantee.

## When the behavior works

For substantial changes, the main agent checks the actual results and automatically invokes `rat-review` on the change and affected paths. If the host cannot invoke another skill, follow [its instructions](../rat-review/SKILL.md) directly. Disclose any skipped review.

Fix substantiated findings in scope, including duplicate policy decisions even when outputs agree. Rerun affected checks.

Briefly report behavior, evidence, who owns each decision, review findings, and remaining risks. Stop at the agreed scope. For handoff, include the verified revision, reproduction commands, unverified areas, and next case.
