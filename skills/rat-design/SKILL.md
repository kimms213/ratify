---
name: rat-design
description: "Design or revise behavior, invariants, architecture and acceptance cases. Review a design independently or prepare its handoff before coding."
---

# Design for verification

Read the [principles](PHILOSOPHY.md), project agreements and [design guide](references/design.md). Start from the user's decision and derive invariants before choosing rules. Reuse what still holds. Resolve the uncertainty most likely to change the design first. Investigate facts and decide what follows from existing agreements. For a genuine choice, show the smallest case with different outcomes, recommend one and ask one question.

As decisions settle, record each invariant, its owner and a distinguishing case. Check interacting rules together. When a decision changes, trace its effects into existing cases, open work and prior evidence. Preserve unaffected agreements.

Before declaring readiness, confirm the requested path, guarantees, observations, dependencies and exclusions. Obtain one independent review of the affected design and cases. Resolve findings at their source. Leave gaps visible.

For verification planning alone, start from the agreement. For design alone, stop after design review. Otherwise hand off the first observable task. Report what is ready, where it lives and what remains open. If implementation was also requested, return to the `rat-implement` coordinator or invoke it with the reviewed agreement.
