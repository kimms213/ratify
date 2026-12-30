# Make one behavior ready to implement

Use the existing design, issue, or cases. Start small with an inline example. As the work grows, link current decisions, verification cases and inputs, and supporting research from one entry point. Give each decision one home. Keep scratch work out.

**What must hold?** Trace a real request to its visible effects. State when each guarantee applies, what evidence can change the outcome, and what must stay fixed. Check each rule against these invariants. Could varying it change an unrelated decision? Check external constraints and separate facts from assumptions.

**Who decides?** Locate the source of each fact and the one place allowed to make each decision. Show how the boundaries prevent invalid actions and contain failures. Justify extra state or machinery with a case that breaks the simpler design or a measured cost. Leave reversible implementation choices open.

**How could it break?** Combine key inputs and boundary values with prior states and event orders. Consider concurrent requests, interruption, recovery, and corrections where relevant. Which outcomes must match across runs? Which must differ? Pin the starting state, inputs and event order or a reproducible recipe. Derive expected public effects, including forbidden changes, independently of product code. Cite the guarantee or evidence. Specify observable limits for variable outcomes and what needs a real environment.

For core logic, pair a plausible wrong result with a nearby valid case. If the checks could accept both, vary one condition or strengthen the observation. Keep the smallest cases that distinguish them.

## One independent review

Use a fresh reviewer without the conversation. If assigned to review, answer the current request yourself and stop.

1. Share only the user's goal, authoritative design, and raw inputs. Extract inputs from combined tables. Ask the reviewer to derive invariants and outcomes, cite the rules, identify necessary state and owners, and try to break the guarantees by combining conditions. Wait for the answer. Stop here for design alone.
2. Compare answers, then reveal the expected results and proposed checks. Ask the same reviewer which wrong implementation could pass every check and which valid case could be rejected. Request a distinguishing input and observation. If the session cannot resume, pass the first reply verbatim to a fresh reviewer with the same materials.

Resolve discrepancies at their source. Update and recheck only affected decisions and cases. Keep missing independent review or unresolved disagreements visible as gaps in readiness.

## Hand off the first task

Scope one observable behavior end to end. Link its guarantees and cases, name exclusions and the first risk, and plan the checks alongside implementation. Leave later work at goals and dependency order. Use the existing task or supply a draft.

Follow the links using only the handoff. Confirm the rules, inputs, and expected results are accessible or reproducible. Flag missing dependencies before declaring readiness.
