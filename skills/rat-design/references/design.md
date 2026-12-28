# Make one behavior ready to implement

Update the project's existing design, issue, or acceptance cases. On a new project, start with a short design and its cases. Keep each decision in one place and link to it. Use the following questions in any order.

**What must happen?** Trace a real request from starting state to visible outcome. Establish what may change and what must survive rejection, interruption, retry, or concurrent work. Investigate external constraints that could overturn the design. Separate facts from assumptions.

**Who decides?** Locate the source of each fact and the one place allowed to make each decision. Show how the boundaries prevent invalid actions and contain failures. Justify extra state or machinery with a case that breaks the simpler design or a measured cost. Leave reversible implementation choices open.

**How would we know it was wrong?** Start with costly errors and convincing wrong answers. Save the inputs and event order. Derive expected results independently of product code, citing the rule or evidence. Where outcomes vary, specify allowed states, ranges, or observable criteria. Pair a plausible violation with a nearby allowed case. Vary one relevant condition at a time when possible.

Name the public observation that distinguishes the outcomes, including any forbidden side effects. For core logic, identify a fault the check should catch. Say what needs a real environment. Build tools as needed during implementation.

## One independent review

Use a fresh reviewer without the conversation. If assigned to review, answer the current request yourself and stop.

1. Share only the authoritative design and raw inputs. Extract inputs from combined tables. Withhold code, the author's summary, plan, and expected answers. Ask the reviewer to derive outcomes, cite the rules, identify necessary state and decision owners, and show any ambiguity or recovery failure with a concrete case. Wait for the answer. Stop this review here for design alone.
2. Compare answers, then reveal the expected results and proposed checks. Ask the same reviewer which wrong implementation could pass every check and which valid case could be rejected. Request a distinguishing input and observation. If the session cannot resume, pass the first reply verbatim to a fresh reviewer with the same materials.

Resolve discrepancies at their source. Update and recheck only affected decisions and cases. Keep missing independent review or unresolved disagreements visible as gaps in readiness.

## Hand off the first task

Scope one end-to-end behavior. Link its agreed guarantees and cases, identify exclusions and the first risk to check, and leave later work at goals and dependency order. Use the existing task or supply a draft. A fresh session should be able to start from these materials.
