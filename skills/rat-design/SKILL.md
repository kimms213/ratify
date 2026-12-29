---
name: rat-design
description: "Use to design behavior and architecture, review a design independently, or prepare verification cases and expected results before coding. Can resume from an agreed design."
---

# Design for verification

Start with the decision the user relies on and the wrong result they might accept. Read the relevant agreements and [design guide](references/design.md). Reuse what still holds. Resolve the uncertainty most likely to change the design first.

Investigate facts. Decide what follows naturally from existing agreements. When rules conflict or a new rule is needed, show the smallest case where outcomes differ, recommend a choice, and ask one question. Reopen settled decisions only with new evidence.

**Can someone without the conversation tell what must happen, who owns each decision, and how to expose a plausible mistake?** As you settle each important behavior, record a case that exposes the mistake. Keep it with the agreement or link to it. Get one independent review of the design and cases before declaring the behavior ready.

Respect narrower requests. For design alone, stop after the design review. For verification planning alone, start from the agreed design. Report what is ready, where to find it, the first task, and any gaps or pending review. When called by `rat-implement`, return the result to the implementing agent. When invoked directly, stop before implementation.
