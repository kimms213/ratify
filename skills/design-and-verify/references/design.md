# Design

## Resolve the most consequential uncertainty first

Choose the open question most likely to change the implementation. Resolve it through research, a small experiment, a draft, or discussion with the user. Update the authoritative design as evidence comes in. Use the seven conditions below to decide when to stop. They can be satisfied in any order without separate approvals.

Check facts yourself. Decide what follows logically from prior agreements or has one clearly natural interpretation. Ask only when agreements conflict or a new rule is needed. Show the smallest case where outcomes differ, recommend a choice, and ask one question at a time. Revisit a decision only with new evidence.

Settle product behavior, major policies, component responsibilities, external contracts, and costly commitments early. Establish why the processing flow and resource strategy are feasible. Let actual usage and measurements guide reversible choices about internal types, functions, shared code, and further optimization.

## Completion criteria

| Area | Evidence |
| --- | --- |
| 1. Purpose and scope | It is clear who uses the product, what they need, where its responsibility ends, and which needs take priority when they conflict. |
| 2. Domain constraints | External behavior, edge cases, and scale that could overturn the design have been investigated. Facts, assumptions, and the consequences of remaining uncertainty are distinguishable. |
| 3. Correct behavior | Input and output meanings, invariants, and normal, exceptional, and boundary cases agree. Independent implementers can derive the same answers for key cases. |
| 4. Ownership | Each major behavior can be traced end to end. State has a clear source, lifetime, and authority to change it. Components have explicit contracts. Added complexity has a concrete justification. |
| 5. Operation and failure | For relevant interruptions, retries, partial failures, and races, the design specifies what becomes visible, what stays isolated, and how to recover. Critical technical and cost assumptions have measurable or verifiable support. |
| 6. Verification | The most dangerous wrong answers, independent sources of expected results, and observable effects are known. For core logic, a plausible fault is identified to test the checks. |
| 7. First task | Someone without the conversation can start from the design and first task. The first risk to test, scope, exclusions, acceptance criteria, and order of later work are clear. |

## Maintain two artifacts

- **Authoritative design.** Update the existing source of truth or start with `docs/Architecture.md`. Capture product behavior, invariants, architecture, failure and recovery, verification criteria, and the reasons and limits behind major decisions. Keep implementation logs and copies of shared principles out.
- **Implementation plan.** Prefer the existing issue tracker. Specify the first task's goal, scope, exclusions, input and output examples, forbidden side effects, verification method, and link to the design. Give later tasks only goals and dependency order. Supply a draft when creating an external issue is outside the request.

Keep research notes, separate specifications, and experiment code only when they have reuse value.

## Review the settled design independently

Give a fresh agent with no prior conversation **only the current design** as product context. Withhold the author's summary, chat, implementation plan, code, and answer key. Use this prompt.

> Derive the expected results for key cases and cite the rules that support them. If two answers fit, show both for the same input. Look for event sequences that break invariants, unnecessary state, unsupported assumptions, and wrong answers the proposed checks would miss. Support each finding with a specific case and a design passage. Separate decisions needed before coding from choices an implementer can make. Say if you find no substantiated issue.

Compare the reviewer's answers with the agreed cases. Clarify ambiguous text in the design. Investigate technical doubts with research or experiments. Return to the user only for unresolved policy choices. If independent review is unavailable, report it as skipped. Self-review cannot satisfy this condition.

Finish when all seven conditions hold and the independent review has no unresolved blockers. For design alone, report the design, first task, changes prompted by review, and remaining risks. Otherwise proceed directly to verification planning.
