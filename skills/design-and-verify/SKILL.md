---
name: design-and-verify
description: "Use for product design, independent design review, and preparing verification plans, inputs, and expected results before coding. Can resume from an approved design."
---

# Design and prepare verification

Stay within the requested scope. When resuming, use existing artifacts and review evidence to find the first unmet condition.

## Resolve design questions

Identify the decision users rely on and the most dangerous wrong result. Check prior agreements and investigate facts. Decide what follows naturally from those agreements. Reopen settled decisions only with new evidence.

If policies conflict or a new rule is needed, show the smallest input where outcomes diverge, recommend one, and ask the single most important question. Once resolved, move on.

Give each fact and decision one owner. Justify added complexity with measurements or a case that breaks the simpler design.

## Stop before implementation

- Read the [design guide](references/design.md) when drafting the authoritative design and first task or assessing readiness. Have a fresh agent review the design alone. Stop here for a design-only request.
- Once the design is complete, proceed directly to [verification planning](references/setup-verification.md). Start here for a planning-only request with an approved design. Report the plan and prepared cases, then stop before writing product code.

When the user separately requests implementation, use the `implement` skill with the design and prepared cases.
