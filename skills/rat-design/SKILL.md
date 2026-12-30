---
name: rat-design
description: "Use to design behavior and architecture, review a design independently, or prepare verification cases and expected results before coding. Can resume from an agreed design."
---

# Design for verification

Read the relevant agreements and [design guide](references/design.md). Derive invariants from the user's goal before choosing rules. Reuse what still holds. Resolve the uncertainty most likely to change the design first.

Investigate facts. Decide what follows naturally from existing agreements. When rules conflict or a new rule is needed, show the smallest case where outcomes differ, recommend a choice, and ask one question. Reopen settled decisions only with new evidence.

As each important decision settles, record its invariant, owner, and a case that exposes a plausible violation. Check interacting rules together. Keep cases with the agreement or link them. Get one independent review of the design and cases before declaring readiness.

Respect narrower requests. For design alone, stop after the design review. For verification planning alone, start from the agreed design. Report what is ready, where to find it, the first task, and any gaps or pending review. When called by `rat-implement`, return the result to the implementing agent. When invoked directly, stop before implementation.
