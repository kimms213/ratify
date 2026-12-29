# Make one behavior ready to implement

Use the project's existing design, issue, or cases. On a new project, start with a short design and an inline example. As the work grows, use one entry point to distinguish current decisions, verification cases with their inputs, and supporting research. Link to each from there. Give each decision one home. Keep scratch work outside the deliverable.

**What must happen?** Trace a real request from starting state to visible outcome. Establish what may change and what must survive rejection, interruption, retry, or concurrent work. Investigate external constraints that could overturn the design. Separate facts from assumptions.

**Who decides?** Locate the source of each fact and the one place allowed to make each decision. Show how the boundaries prevent invalid actions and contain failures. Justify extra state or machinery with a case that breaks the simpler design or a measured cost. Leave reversible implementation choices open.

**How would we know it was wrong?** Start with costly errors and convincing wrong answers. Pin the starting state, exact inputs or a reproducible recipe, event order, and expected public results, including forbidden side effects. Derive results independently of product code and cite the rule or evidence. Where outcomes vary, specify observable limits. Identify what needs a real environment.

For core logic, record a plausible wrong result on those inputs and the observation that would reject it. If it could pass, vary one condition or strengthen the observation. Pair it with a nearby allowed case. Reuse inputs across cases where possible.

## One independent review

Use a fresh reviewer without the conversation. If assigned to review, answer the current request yourself and stop.

1. Share only the authoritative design and raw inputs. Extract inputs from combined tables. Withhold code, the author's summary, plan, and expected answers. Ask the reviewer to derive outcomes, cite the rules, identify necessary state and decision owners, and show any ambiguity or recovery failure with a concrete case. Wait for the answer. Stop this review here for design alone.
2. Compare answers, then reveal the expected results and proposed checks. Ask the same reviewer which wrong implementation could pass every check and which valid case could be rejected. Request a distinguishing input and observation. If the session cannot resume, pass the first reply verbatim to a fresh reviewer with the same materials.

Resolve discrepancies at their source. Update and recheck only affected decisions and cases. Keep missing independent review or unresolved disagreements visible as gaps in readiness.

## Hand off the first task

Scope one observable behavior end to end. Link its guarantees and cases, name exclusions and the first risk, and leave later work at goals and dependency order. Plan to build the necessary checks alongside that behavior during implementation. Use the existing task or supply a draft.

Follow the links using only what the next person receives. Confirm the agreed rules, inputs, and expected results for the requested scope are accessible or reproducible there. Flag missing dependencies before declaring readiness.
